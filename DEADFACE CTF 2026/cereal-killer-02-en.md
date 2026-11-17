# Cereal Killer 02

| Field | Value |
|---|---|
| Challenge | Cereal Killer 02 |
| Points | 150 |
| Category | Reverse engineering |
| Author | @TheZeal0t |
| Files | `re03-lin-x86.bin`, `re03-win-x86.exe`, `re03-ck02.7z` |
| Flag | `deadface{N0rdics-R3ally-like-Frank3nb3rry-cuz-bro-is-tall-like-they-are!}` |

## Summary

The program hides a message. It builds a 256-byte buffer by XORing two arrays that are stored in the binary, then searches that buffer for the marker `badf00d`. The catch is that one of the arrays must be **reversed** before the XOR. The decrypted result is a text maze. Reading the maze in order gives the flag, and the Nordics' favorite cereal is **Frankenberry**.

## Safety note

The archive also contains `KlippyAI-trained-on-CK02.exe`. Do not run it. It is a packed bonus program that asks you to disable your antivirus, and it is a trap. You only need the Linux binary, and everything below is done with static analysis (reading the code and data, not running the challenge program under a debugger on unknown files).

## Step 1: Read the program output

Running the program prints a story and then says:

```
[!] ERROR! The key has been tampered with.
[!] ERROR! TIME is REVERSIBLE, but the KEY is NOT... Go Back!  GO BACK!!!
```

The message is telling you two things. The key is "wrong", and something has to go **backwards**. Keep that hint in mind.

## Step 2: Find the two arrays

Disassemble `main` (for example with `objdump -d` or Ghidra). The code does the following:

1. Copies 257 bytes from a read-only data area into a local array `A`.
2. Copies 256 bytes from another data area into a local array `B`.
3. Computes `str[i] = A[i] ^ B[i]` for `i = 0..255`.
4. Calls `memmem(str, 256, "badf00d", 7)`. If the marker is found, it prints `str` as the flag.

In the Linux binary, the two data areas are at these file offsets:

| Array | Length | File offset |
|---|---|---|
| `A` | 257 bytes | `0x2a20` |
| `B` | 256 bytes | `0x2b24` |

You can confirm the bytes are what the program uses by comparing `A ^ B` with the buffer you see in gdb at the `memmem` call. The two match exactly. So the data is correct, and the problem is how it is combined.

## Step 3: Find the twist

The message says time is reversible, so we try the simple transformations on `B`: rotations and reversal. The script below tries every rotation of `A` and `B`, both normal and reversed, and looks for the marker `badf00d` or the text `deadface{`.

```python
import itertools

lin = open("re03-lin-x86.bin", "rb").read()
A = lin[0x2a20:0x2a20 + 256]
B = lin[0x2b24:0x2b24 + 256]

def variants(x):
    for r in range(256):
        rot = x[r:] + x[:r]
        yield ("rot%d" % r, rot)
        yield ("rev-rot%d" % r, rot[::-1])

for (na, a), (nb, b) in itertools.product(variants(A), variants(B)):
    p = bytes(x ^ y for x, y in zip(a, b))
    if b"badf00d" in p:
        print("found:", na, nb)
```

The only combination that gives readable text is:

- `A` unchanged (`rot0`)
- `B` reversed (`rev-rot0`)

So the real calculation is:

```python
p = bytes(a ^ b for a, b in zip(A, B[::-1]))
```

This is the "time reversible" hint: the second array runs backwards.

## Step 4: Read the maze

Printing `p` (up to the first NUL byte) shows a text box:

```
****************
* f e e d . . .*
* f a c e . . .*
* d e a d b eef*
* d e a d . . .*
* f a c e { . .*
* N 0 r d i c s*
* -R3ally-like-*
* Frank3nb3rry-*
* cuz-bro-is- .*
* tall-like-. .*
* they-are!}. .*
* badf00d......*
* d a 7e4107 . *
****************
```

Several rows are decoys: `f e e d`, `f a c e`, `d e a d b eef`, `d e a d`, `badf00d`, and `d a 7e4107`. The real message starts after the `{` in the row `f a c e {`.

To read it:

1. Start right after `{` on the row that contains `f a c e {`.
2. Read left to right, row by row, going down.
3. Skip spaces, dots, and the `*` border.
4. Stop at `}`.

The pieces, in order, are:

```
N 0 r d i c s         -> N0rdics
-R3ally-like-         -> -R3ally-like-
Frank3nb3rry-         -> Frank3nb3rry-
cuz-bro-is- .         -> cuz-bro-is-
tall-like-. .         -> tall-like-
they-are!}. .         -> they-are!}
```

Joined together, the inside of the braces is:

```
N0rdics-R3ally-like-Frank3nb3rry-cuz-bro-is-tall-like-they-are!
```

## Flag

```
deadface{N0rdics-R3ally-like-Frank3nb3rry-cuz-bro-is-tall-like-they-are!}
```

The flag has no spaces, periods, or asterisks, which matches the challenge rules. The answer to the story is **Frankenberry**, the Nordics' favorite cereal.

## Common mistakes

- **Running `KlippyAI-trained-on-CK02.exe`.** It is a trap. Do not run it.
- **Assuming the key data is corrupted.** The data is correct. The program reverses `B` on purpose.
- **Trying only single-byte fixes.** Many bytes differ between the expected plaintext and the raw XOR, so a one-byte fix cannot work.
- **Reading the decoy rows.** `f e e d`, `d e a d b eef`, and `badf00d` are not part of the message.

## Lessons

- When a program says data is "tampered", first check the algorithm. The program may combine the data in a different order than you expect.
- A marker check such as `memmem(..., "badf00d")` is a quick way to confirm you have the right transformation.
- Static analysis is enough. Reading the code and the data in the binary solves the challenge without running unknown programs.
- Hints in error messages often describe the solution. "TIME is REVERSIBLE" pointed directly to reversing one array.
