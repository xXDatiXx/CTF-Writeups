# Cereal Killer 02

| Campo | Valor |
|---|---|
| Reto | Cereal Killer 02 |
| Puntos | 150 |
| Categoría | Reverse engineering |
| Autor | @TheZeal0t |
| Archivos | `re03-lin-x86.bin`, `re03-win-x86.exe`, `re03-ck02.7z` |
| Flag | `deadface{N0rdics-R3ally-like-Frank3nb3rry-cuz-bro-is-tall-like-they-are!}` |

## Resumen

El programa oculta un mensaje. Construye un buffer de 256 bytes haciendo XOR de dos arreglos que están guardados dentro del binario, y luego busca en ese buffer el marcador `badf00d`. El detalle clave es que uno de los arreglos debe **invertirse** antes del XOR. El resultado descifrado es un laberinto de texto. Si lo lees en orden, obtienes la flag, y el cereal favorito de los nórdicos es **Frankenberry**.

## Nota de seguridad

El archivo comprimido también contiene `KlippyAI-trained-on-CK02.exe`. No lo ejecutes. Es un programa empaquetado que te pide desactivar el antivirus, y es una trampa. Solo necesitas el binario de Linux, y todo lo siguiente se hace con análisis estático (leer el código y los datos, sin ejecutar programas desconocidos).

## Paso 1: Leer la salida del programa

Al ejecutarlo, el programa imprime una historia y luego dice:

```
[!] ERROR! The key has been tampered with.
[!] ERROR! TIME is REVERSIBLE, but the KEY is NOT... Go Back!  GO BACK!!!
```

El mensaje dice dos cosas: la clave "está alterada", y algo tiene que ir **hacia atrás**. Guarda esa pista.

## Paso 2: Encontrar los dos arreglos

Desensambla `main` (con `objdump -d` o Ghidra). El código hace lo siguiente:

1. Copia 257 bytes de una zona de datos de solo lectura a un arreglo local `A`.
2. Copia 256 bytes de otra zona de datos a un arreglo `B`.
3. Calcula `str[i] = A[i] ^ B[i]` para `i = 0..255`.
4. Llama a `memmem(str, 256, "badf00d", 7)`. Si encuentra el marcador, imprime `str` como flag.

En el binario de Linux, las dos zonas de datos están en estos offsets del archivo:

| Arreglo | Longitud | Offset en el archivo |
|---|---|---|
| `A` | 257 bytes | `0x2a20` |
| `B` | 256 bytes | `0x2b24` |

Para confirmar que son los bytes correctos, compara `A ^ B` con el buffer que ves en gdb en la llamada a `memmem`. Coinciden exactamente. Entonces los datos están bien, y el problema está en cómo se combinan.

## Paso 3: Descubrir el truco

El mensaje dice que el tiempo es reversible, así que probamos transformaciones simples sobre `B`: rotaciones e inversión. El siguiente script prueba todas las rotaciones de `A` y `B`, normales e invertidas, y busca el marcador `badf00d` o el texto `deadface{`.

```python
import itertools

lin = open("re03-lin-x86.bin", "rb").read()
A = lin[0x2a20:0x2a20 + 256]
B = lin[0x2b24:0x2b24 + 256]

def variantes(x):
    for r in range(256):
        rot = x[r:] + x[:r]
        yield ("rot%d" % r, rot)
        yield ("rev-rot%d" % r, rot[::-1])

for (na, a), (nb, b) in itertools.product(variantes(A), variantes(B)):
    p = bytes(x ^ y for x, y in zip(a, b))
    if b"badf00d" in p:
        print("encontrado:", na, nb)
```

La única combinación que da texto legible es:

- `A` sin cambios (`rot0`)
- `B` invertido (`rev-rot0`)

Así que el cálculo real es:

```python
p = bytes(a ^ b for a, b in zip(A, B[::-1]))
```

Esta es la pista de "el tiempo es reversible": el segundo arreglo se lee al revés.

## Paso 4: Leer el laberinto

Al imprimir `p` (hasta el primer byte NUL), aparece una caja de texto:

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

Varias filas son señuelos: `f e e d`, `f a c e`, `d e a d b eef`, `d e a d`, `badf00d` y `d a 7e4107`. El mensaje real empieza después de la `{` en la fila `f a c e {`.

Para leerlo:

1. Empieza justo después de `{` en la fila que contiene `f a c e {`.
2. Lee de izquierda a derecha, fila por fila, bajando.
3. Ignora espacios, puntos y el borde `*`.
4. Detente en `}`.

Los fragmentos, en orden, son:

```
N 0 r d i c s         -> N0rdics
-R3ally-like-         -> -R3ally-like-
Frank3nb3rry-         -> Frank3nb3rry-
cuz-bro-is- .         -> cuz-bro-is-
tall-like-. .         -> tall-like-
they-are!}. .         -> they-are!}
```

Unidos, el contenido entre las llaves es:

```
N0rdics-R3ally-like-Frank3nb3rry-cuz-bro-is-tall-like-they-are!
```

## Flag

```
deadface{N0rdics-R3ally-like-Frank3nb3rry-cuz-bro-is-tall-like-they-are!}
```

La flag no tiene espacios, puntos ni asteriscos, como pide el reto. La respuesta a la historia es **Frankenberry**, el cereal favorito de los nórdicos.

## Errores comunes

- **Ejecutar `KlippyAI-trained-on-CK02.exe`.** Es una trampa. No lo ejecutes.
- **Suponer que los datos de la clave están corruptos.** Los datos están bien. El programa invierte `B` a propósito.
- **Probar solo correcciones de un byte.** Muchos bytes difieren del texto esperado, así que una corrección de un solo byte no puede funcionar.
- **Leer las filas señuelo.** `f e e d`, `d e a d b eef` y `badf00d` no forman parte del mensaje.

## Lecciones

- Cuando un programa dice que los datos están "alterados", primero revisa el algoritmo. Puede combinar los datos en un orden distinto al que esperas.
- Una comprobación de marcador como `memmem(..., "badf00d")` sirve para confirmar rápido que tienes la transformación correcta.
- El análisis estático basta. Leer el código y los datos del binario resuelve el reto sin ejecutar programas desconocidos.
- Las pistas en los mensajes de error suelen describir la solución. "TIME is REVERSIBLE" apuntaba directamente a invertir un arreglo.
