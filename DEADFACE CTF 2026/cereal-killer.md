# Cereal Killer

| Campo | Valor |
|---|---|
| Reto | Cereal Killer |
| Categoría | Reversing (Linux x86) |
| Archivo | `re01-lin-x86.bin` |
| Flag | `deadface{You-Vill-Eat-Ze-Bugz-Und-You-Vill-Be-Happy!!!}` |

## Descripción

Los Insectoides tienen un cereal de desayuno favorito. Para descubrirlo hay que introducir la contraseña correcta del binario, que lleva a la flag. El enunciado indica que la flag de ejemplo `deadface{I-For-One-Welcome-Our-New-Buggy-Overlords}` es falsa.

## Resumen

El binario compara un SHA1 de la entrada con un hash objetivo codificado en base64 con un alfabeto personalizado. Si coincide, usa la contraseña como clave RC4 para descifrar un segundo blob, que resulta ser una URL a una imagen. La imagen contiene la flag.

## Paso a paso

### 1. Análisis estático

Al descompilar `main` se observan tres partes:

1. `base64_decode` sobre una cadena fija, que produce el hash objetivo.
2. `SHA1(entrada)` seguido de `sprintf("%02x")` para convertir el resultado a hexadecimal, y después `strcmp` contra el hash objetivo.
3. Si la comparación es correcta (`Access granted`), `base64_decode` del segundo blob y `RC4(clave = entrada, datos = blob)`.

Así que la contraseña es el valor cuyo SHA1 coincide con el hash objetivo, y ese mismo valor es la clave RC4.

### 2. Localizar el punto de comparación en `main`

```
main+829:  call   strcmp@plt
```

Poner un breakpoint en esa dirección permite leer el hash calculado y el objetivo con gdb:

```
(gdb) break *0x5655644d
(gdb) run
(gdb) x/s *(char**)$esp
(gdb) x/s *(char**)($esp+4)
```

El primer valor es el SHA1 de la entrada y el segundo el hash objetivo. El hash objetivo recuperado es `68158678a3f9d76a3d1ca12d20b2d6af9bd3f290`.

### 3. Recuperar la contraseña

Al buscar el hash SHA1 en un servicio de tablas precomputadas (CrackStation), se obtiene la cadena:

```
cookiecrisp
```

Tiene sentido con la pista del reto: el cereal favorito de los Insectoides es un cereal de desayuno.

### 4. Ejecutar el binario

```bash
chmod +x ./re01-lin-x86.bin
./re01-lin-x86.bin
```

Al introducir `cookiecrisp`:

```
Please enter the password: cookiecrisp
Access granted
Good job! You are ALMOST there... : https://cerealkiller.lyttonlabs.org/unwanted-guests/ick.png
```

El binario descifra con RC4 (clave `cookiecrisp`) un blob que contiene una URL. La salida no es la flag en texto, sino la ubicación de una imagen.

### 5. Obtener la flag de la imagen

La imagen `ick.png` muestra el retrato de Dr. Charles K. Gesch-ICK-ter, Director de Lytton Labs, con la flag escrita en la esquina superior izquierda:

![Imagen final con la flag](images/ick.png)

```
deadface{You-Vill-Eat-Ze-Bugz-Und-You-Vill-Be-Happy!!!}
```

## Flag

```
deadface{You-Vill-Eat-Ze-Bugz-Und-You-Vill-Be-Happy!!!}
```

## Errores comunes

- Poner el breakpoint en el `strcmp` de la librería compartida en lugar de la llamada dentro de `main`. El primer `strcmp` que se detiene corresponde al cargador dinámico y no a la comparación del programa.
- Escribir la contraseña dentro de gdb en lugar de en la ventana del programa. El comando se interpreta como un comando de gdb.
- Tomar la flag de ejemplo del enunciado como la correcta. Es intencionalmente falsa.
- Esperar que la salida del binario muestre la flag en texto. Devuelve una URL que hay que abrir.

## Lecciones

- Cuando un binario compara un hash, la contraseña se puede recuperar con tablas precomputadas si no tiene sal.
- Reutilizar la contraseña como clave de cifrado es una mala práctica: al recuperarla, también se descifra el contenido protegido.
- En reversing, un breakpoint en una llamada concreta dentro del código del programa (`break *dirección`) es más fiable que uno en el símbolo de una librería.
- Las cadenas codificadas en base64 con alfabeto personalizado no son una protección real; basta con reproducir la función de decodificación.
