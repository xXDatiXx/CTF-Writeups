# Write-up — Clonado de tarjeta MIFARE Classic 1K (test2)

**Fecha:** 2026-12-02
**Herramienta:** Proxmark3 (cliente Iceman/master)
**Objetivo:** Leer una tarjeta origen de 13.56 MHz y producir copias funcionales en tarjetas regrabables ("magic").

---

## 1. Validación del entorno

Antes de operar se verificó que el equipo estuviera en orden:

| Chequeo | Resultado |
|---|---|
| USB | Proxmark-3 detectado (`9ac4:4b8f`) |
| Puerto serial | `/dev/ttyACM0`, usuario en grupo `dialout` (permisos OK) |
| Cliente | Compilado y conectando por USB-CDC (~970 KB/s) |
| Firmware ↔ cliente | Coinciden (`5ccf3ae`, build del día) — sin desajuste |
| Antena LF | 24.43 V @ 125 kHz → ok |
| Antena HF | 6.44 V @ 13.56 MHz → ok |

> Nota: el primer intento de conexión devolvió `-8 PM3_EIO`; fue solo el dispositivo asentándose tras conectarse. Los reintentos conectaron sin problema.

---

## 2. Identificación de la tarjeta origen (test2)

Escaneo con `hf search` / `lf search`:

- **Tecnología:** ISO14443-A (13.56 MHz); sin señal LF.
- **UID:** `82 E8 15 9B`
- **ATQA:** `00 04` · **SAK:** `08`
- **Tipo:** MIFARE Classic **1K** (16 sectores, 1024 bytes)
- **PRNG:** `weak`
- No es una tarjeta "magic" (es un origen legítimo).

---

## 3. Recuperación de llaves y volcado

Comando: `hf mf autopwn` (solo lectura, **no modifica** la tarjeta origen).

- Las **16 llaves de sector** resultaron ser la de fábrica `FFFFFFFFFFFF` (recuperadas por diccionario).
- Volcado completo: **1024 bytes** (64 bloques).
- Tiempo de ejecución: ~0.7 s.

**Archivos generados** (en `/home/dati/Documents/ProxmarkTest2/`):

- `hf-mf-82E8159B-dump.bin` — volcado binario (1024 bytes)
- `hf-mf-82E8159B-dump.json` — volcado + metadatos
- `hf-mf-82E8159B-key.bin` — tabla de llaves

---

## 4. Contenido del volcado — qué identifica a la tarjeta

Casi toda la tarjeta está vacía. La "identidad" vive en dos lugares:

**UID (bloque 0):** `82 E8 15 9B`

**Sector 0, bloques 1–2** (único contenido real, ASCII):

```
bloque 1: 31 30 31 3E 30 30 31 39 30 30 38 34 32 36 30 30  → "101>001900842600"
bloque 2: 31 34 32 36 34 30 31 30 31 00 ...                → "142640101"
```

Cadena combinada: **`101>001900842600142640101`** (probable número de credencial; `>` actúa como separador de campos).

Los sectores 1–15 están en ceros, con llaves de fábrica y bits de acceso por defecto
(`FF FF FF FF FF FF FF 07 80 69 FF FF FF FF FF FF`). La tarjeta **no está protegida** con llaves personalizadas.

### Cómo identifica un lector a la tarjeta

1. **Solo por UID** — leído en la anticolisión, antes de autenticar. Común en control de acceso simple.
2. **UID + datos autenticados** — el lector se autentica con Crypto1 y lee los datos del sector 0.
3. **Validación en backend** — el ID leído se valida contra un servidor.

En este caso, lo que hace a test2 reconocible es su **UID** y/o la **cadena del sector 0**.

---

## 5. Escritura de los clones

Tarjetas destino: dos tarjetas regrabables MIFARE Classic **1K** (compatibles, mismo tamaño que el origen).

| Clon | UID original | Tipo magic |
|---|---|---|
| #1 | `1A 3F 01 AE` | Gen 1a + Gen 4 GDM / USCUID |
| #2 | `49 6B E7 03` | Gen 1a (+ static nonce) |

Comando por tarjeta: `hf mf cload -f hf-mf-82E8159B-dump.bin --1k`
(la escritura gen1a incluye el bloque 0, por lo que **también se copia el UID**).

Ambas escrituras: 64 bloques, `Done!`. Tras la escritura, ambos clones responden con UID **`82 E8 15 9B`**.

---

## 6. Verificación

Para cada clon se volvió a volcar la tarjeta ya escrita y se comparó **byte a byte** contra el origen:

```
cmp hf-mf-82E8159B-dump.bin <volcado_del_clon>.bin  → IDÉNTICOS (1024 bytes)
```

- **Clon #1:** idéntico al origen (1024/1024 bytes).
- **Clon #2:** idéntico al origen (1024/1024 bytes).

Ambos son copias completas y fieles: mismo UID, mismos 16 sectores, mismas llaves y datos.

---

## 7. ¿Son detectables como "magic"?

Se sondearon las capacidades de puerta trasera (lo que haría un lector con anti-clonación). **Ambos son detectables**, por vías distintas:

| Señal delatora | Clon #1 (`1A3F01AE`) | Clon #2 (`49 6B E7 03`) |
|---|---|---|
| Puerta trasera Gen 1a (40/43) | ✅ responde | ✅ responde |
| Backdoors GDM / USCUID | ✅ | — |
| Static nonce | — | ✅ (`009080a2`) |
| Backdoor key = key A/B | ✅ | — |

- **Clon #1** se delata por responder a comandos de puerta trasera Gen 1a y GDM/USCUID, que una tarjeta genuina ignora.
- **Clon #2** se delata sobre todo por el **nonce estático**: una MIFARE Classic real devuelve un nonce distinto en cada autenticación; uno fijo es firma de chip clon/emulado.

**Implicación práctica:**

- Contra un lector común (la mayoría): los clones pasan sin problema.
- Contra un sistema con anti-clonación: ambos pueden ser rechazados. Para sigilo se requerirían tarjetas **Gen 2 / CUID** (sin puerta trasera Gen 1a) o Gen 3/4 bien configuradas.

---

## 8. Conclusiones

- Origen test2 (`82 E8 15 9B`, MIFARE Classic 1K, llaves de fábrica) leído y volcado sin modificarlo.
- Dos clones producidos y **verificados byte a byte**; funcionales frente a lectores comunes.
- Ambos clones son **detectables como magic** por un lector con anti-clonación.

