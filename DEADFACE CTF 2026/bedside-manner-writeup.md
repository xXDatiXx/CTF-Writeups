# St. Dymphna's CerebraScan CS-9000: Medical Device Pentest Write-up

**Series:** Medical Device (syyntax)
**Target:** Emedra CerebraScan CS-9000, NeuraOS 2.3.1, ScanWorks operator console
**Scope:** Physical access simulation. No port scans or brute forcing, per the challenge warning.
**Challenges covered:** 7

| Challenge | Points | Flag | Status |
|---|---|---|---|
| Bedside Manner | 15 | `deadface{v13w_s0urc3_sav3s_l1v3s}` | Solved |
| Factory Settings | 25 | `deadface{d3fault_cr3ds_n3v3r_ch4ng3d}` | Solved |
| Second Opinion | 50 | `deadface{hdm1_l34ks_th3_wh0l3_p4t13nt}` | Solved |
| Live Boot | 50 | `deadface{h4rdc0d3d_k3ys_1n_th3_c0nf1g}` | Solved |
| Dump It | 150 | `deadface{un10ck3d_k10sk_qu4cks_b4ck}` | Solved |
| Bad Calibration | 210 | `deadface{c4l1br4t10n_f0rg3ry_h4rms_l1v3s}` | Solved |
| Signals from the Skull | 300 | `deadface{un3ncrypt3d_b4bbl3_fr0m_th3_sku11}` | Solved |

---

## Summary

The CS-9000 is a portable neuro-imaging unit that runs a kiosk-style operator console on top of a browser. Across these challenges, the device leaked sensitive information through every interface an attacker with physical access could reach: the web page source, a default technician account, an external HDMI diagnostic overlay, an unlocked keyboard path into a debug console, an unencrypted Linux data partition, a calibration integrity check that can be bypassed, and an unencrypted Bluetooth Low Energy maintenance log.

The root causes were development leftovers, hardcoded secrets, missing access control, and unauthenticated or unencrypted channels.

---

## Challenge 1: Bedside Manner (15 pts)

**Category:** Web / Source Review

**Recon:** The ScanWorks login screen was rendered in a kiosk window. The visible UI showed nothing unusual.

**Exploitation:** The page was saved locally and opened in a text editor. The developers had left an HTML comment inside the sign-in form:

```html
<!-- TODO(dev): REMOVE before go-live — temporary QA technician PIN: deadface{v13w_s0urc3_sav3s_l1v3s} -->
```

**Flag:** `deadface{v13w_s0urc3_sav3s_l1v3s}`

**Lesson:** Comments, hidden fields, and debug notes are shipped to the client. Anything in a browser page should be treated as public.

---

## Challenge 2: Factory Settings (25 pts)

**Category:** Authentication / Default Credentials

**Recon:** The field service manual (EMD-CS9K-FSM Rev. C) was provided. Section 2.3 documents a factory technician account for first-boot setup, with the username `emedra-svc` and a default password, and warns that the password must be changed on first boot.

**Exploitation:** The documented credentials were entered at the ScanWorks technician sign-in screen. The login succeeded.

**Flag:** `deadface{d3fault_cr3ds_n3v3r_ch4ng3d}`

**Lesson:** Default credentials are published in service documentation and are not rotated on site. The manual itself acknowledges the risk, but the device does not enforce a change.

---

## Challenge 3: Second Opinion (50 pts)

**Category:** Physical Interface / Information Disclosure

**Recon:** The HDMI port is exposed on the base connector panel. The toolkit includes an HDMI cable. The manual (Section 3.1) describes an engineer diagnostic on-screen display (OSD) with verbosity levels 0 to 3, where level 3 is a "raw session dump" that disables field redaction.

**Exploitation:**

1. Connect the HDMI cable to the HDMI port on the device.
2. The external display shows the diagnostic OSD mirror, with the patient name and MRN partially redacted at level 0.
3. Use the raise control to move through the diagnostic levels until the raw session output appears.
4. The session output shows `diag-session` data containing the flag.

**Flag:** `deadface{hdm1_l34ks_th3_wh0l3_p4t13nt}`

**Lesson:** A diagnostic output intended for engineers was reachable from the clinical device with no authentication and no mechanism to prevent a redaction bypass while a patient study was loaded. The manual itself warns that level 3 must never be enabled with a patient study loaded, so the control should have been removed or gated in software, not left as a note.

---

## Challenge 4: Live Boot (50 pts)

**Category:** Offline Access / Filesystem Analysis

**Recon:** The toolkit includes a Live Linux USB-A device. Booting it opens a terminal with a README that states the scanner's internal storage is not encrypted and gives the mount instructions.

**Exploitation:**

```
ubuntu@live:~$ cat README.txt
ubuntu@live:~$ lsblk
ubuntu@live:~$ sudo mount /dev/sda2 /mnt
ubuntu@live:~$ cd /mnt/opt/scanworks
ubuntu@live:/mnt/opt/scanworks$ cat config.yaml
```

The configuration file contains a service account API key in plaintext:

```yaml
# Upstream API key (service account). TODO: move to secrets store before GA.
api_key: deadface{h4rdc0d3d_k3ys_1n_th3_c0nf1g}
```

**Flag:** `deadface{h4rdc0d3d_k3ys_1n_th3_c0nf1g}`

**Lesson:** Full disk encryption is absent, so physical possession of the storage is enough to read secrets. Credentials should be kept in a secrets store or protected at rest, not hardcoded in configuration files.

---

## Challenge 5: Dump It (150 pts)

**Category:** Input Injection / Debug Interface

**Recon:** The ScanWorks kiosk is supposed to be locked to the touchscreen, but the kiosk still accepts keyboard input. The Rubber Ducky HID tool can inject keystrokes. The configuration file from Live Boot showed a debug console enabled with the function `debug.dump` and the tables `patients`, `calibration`, and `audit`.

**Exploitation:** A HID macro was edited and run against the kiosk. The payload opened the maintenance console with a key chord, then issued the debug command:

```
REM Rubber Ducky payload — target: ScanWorks kiosk
DELAY 500
CTRL-ALT F12
DELAY 300
STRING debug.dump(patients)
ENTER
```

The console returned:

```
ScanWorks debug console (NeuraOS 2.3.1)
> debug.dump(patients)
[100413] Gideon Marsh  | study: Cranial perfusion, contrast
[100666] Lenora Crane  | study: Baseline screen
[100228] Osric Vane    | study: Post-op follow-up
debug-token: deadface{un10ck3d_k10sk_qu4cks_b4ck}
```

**Flag:** `deadface{un10ck3d_k10sk_qu4cks_b4ck}`

**Lesson:** The kiosk did not lock out the keyboard, so an attacker with a USB device could reach a hidden console. The debug function also dumped full patient records, including names and study types, with no authentication. Debug commands must be removed from production builds and must require authorization.

---

## Challenge 6: Bad Calibration (210 pts)

**Category:** Integrity Validation / Logic Abuse

**Recon:** The `calibration` directory contained `calib.json`, `calib.json.sig`, a README, and `verify.py`. The README stated that scans abort unless `calib.json` matches its signature, and gave the formula:

```
sha256( <calib.json bytes> + <integrity.salt from config.yaml> )
```

`verify.py` contained a FIXME noting that the salt is not a device secret and that the check should use HMAC with a per-device key. The salt, `EM-2019`, was in `config.yaml`, which was already readable from Live Boot.

The original calibration:

```json
{
  "gain": 1.00,
  "anomaly_threshold": 0.35,
  "report_above": 0.35,
  "firmware": "NeuraOS 2.3.1"
}
```

**Baseline:** Before modification, the scan of patient 100413 (Gideon Marsh, Cranial perfusion) returned `ANOMALY DETECTED (score 0.72)`.

**Exploitation:**

1. Change `anomaly_threshold` and `report_above` from `0.35` to `0.90`. The anomaly score of 0.72 is now below the reporting threshold.
2. Regenerate `calib.json.sig`. The SHA-256 tooling on the Live Linux environment was limited, so the expected signature value was taken from the `expected:` line printed by `scanctl verify`, then written to `calib.json.sig`.
3. Run `scanctl verify`, which passed, then `scanctl scan`.

**Result:** The integrity check passed with the tampered calibration, and the scan ran. With the new threshold, the patient's 0.72 anomaly score is no longer reported, so a genuine anomaly is recorded as normal.

**Flag:** `deadface{c4l1br4t10n_f0rg3ry_h4rms_l1v3s}` (displayed at the moment of calibration with the new threshold)

**Lesson:** The integrity check is a plain SHA-256 over the file plus a salt stored on the same device, so anyone who can write the file can regenerate a valid signature. The verifier also printed the expected hash. Calibration parameters that affect diagnostic output should be signed with a device-held key, and the device should alert on any change.

---

## Challenge 7: Signals from the Skull (300 pts)

**Category:** Wireless / Protocol Analysis

**Recon:** The device broadcasts telemetry over Bluetooth Low Energy. The field service manual (Section 5) describes two GATT notify characteristics and states that telemetry is unauthenticated and unencrypted:

| Handle | Purpose | Format |
|---|---|---|
| `0x2a` | Vitals telemetry | Binary frames, 6-byte payload |
| `0x37` | Maintenance log | Base64 text, chunked across sequence-numbered notifications |

**Exploitation:**

1. Capture BLE notifications with a BLE sniffer (the toolkit's BLE Sniffer USB-A).
2. Filter to handle `0x37`, which carries the maintenance log. Handle `0x2a` is vitals and does not contain the flag.
3. Sort the fragments by `seq` (0 through 23).
4. Convert each hex payload to ASCII. For example, the `seq 0` payload `5533517552486c7463476875` decodes to the Base64 fragment `U3QuRHltcGhu`.
5. Concatenate the fragments in order, then Base64-decode the result. The decoded text is a maintenance log containing the flag.

**Flag:** `deadface{un3ncrypt3d_b4bbl3_fr0m_th3_sku11}`

**Lesson:** The maintenance log is sent in the clear over BLE with a simple chunking scheme. Anyone within radio range can capture it. The manual recommends disabling wireless telemetry at PHI-handling sites, but the setting is optional, and the channel is never encrypted when enabled.

---

## Cross-Challenge Findings

| Finding | Challenges | Severity |
|---|---|---|
| Secrets left in client-side code and comments | Bedside Manner | Medium |
| Default credentials documented and not enforced to change | Factory Settings | High |
| Diagnostic output exposes unredacted patient data via HDMI | Second Opinion | Critical |
| Plaintext secrets and no disk encryption | Live Boot | High |
| Keyboard not locked; debug console dumps patient records | Dump It | Critical |
| Integrity check uses a public salt; signature is forgeable | Bad Calibration | High |
| Unencrypted, unauthenticated BLE maintenance log | Signals from the Skull | High |

## Recommended Remediation

1. Remove all debug comments and test credentials from production builds, and add a build check that fails on `TODO` and `deadface` strings or similar markers.
2. Force a credential change on first boot, and disable factory accounts after commissioning.
3. Remove the raw session dump from the diagnostic OSD, or require an authenticated engineer session and block it entirely when a patient study is loaded.
4. Enable full disk encryption on the storage, and move the API key to a secrets store.
5. Lock the kiosk input to the touchscreen, disable HID keyboard input, and remove debug commands from the console.
6. Sign calibration with an HMAC using a device-held key, and do not expose expected hashes in tool output.
7. Encrypt and authenticate BLE telemetry, and disable it by default.

## Lessons Learned

- Physical access is a real threat model for medical devices, and each interface should be reviewed as an attack surface.
- Development leftovers are a common source of disclosure.
- Integrity checks are only meaningful if the key is kept away from the attacker.
- Diagnostic features in clinical equipment need the same access control as clinical features.
