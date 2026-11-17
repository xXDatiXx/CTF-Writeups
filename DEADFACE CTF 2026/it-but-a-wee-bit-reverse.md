# It But A Wee Bit Reverse

| Campo | Valor |
|---|---|
| Reto | It But A Wee Bit Reverse |
| Puntos | 15 |
| Categoría | Reverse engineering |
| Autor | @RP-01? |
| Archivo | `re02.bin` (ELF, Linux x86-64) |
| Contraseña | `sunshine42` |
| Flag | `deadface{x0r_1s_not_encryption}` |

## Descripción

El binario de un miembro de DEADFACE pide una contraseña. El enunciado advierte que `strings` no sirve, porque el texto está protegido de forma que no aparece en claro. Hay que entender qué valida el programa para obtener el secreto.

## Resumen

El programa usa XOR en dos lugares. La contraseña tiene 10 caracteres, y cada uno se compara con un byte almacenado (`pw_enc`) después de aplicar XOR con `0x42`. Si la contraseña es correcta, el programa usa esa misma contraseña como clave cíclica para descifrar 31 bytes (`flag_enc`) y los imprime.

## Paso a paso

### 1. Analizar `main`

El código descompilado muestra la lógica principal:

1. Lee una línea con `fgets` y quita el salto de línea.
2. Comprueba que la longitud sea exactamente 10. Si no lo es, imprime `Access denied.`.
3. Para cada índice `i` de 0 a 9, verifica:

   ```c
   if ((buf[i] ^ 0x42) != pw_enc[i]) -> Access denied.
   ```

4. Si todas las comparaciones coinciden, imprime `Access granted!` y descifra la flag:

   ```c
   for (i = 0; i < 0x1f; i++)
       putchar(buf[i % 10] ^ flag_enc[i]);
   ```

Hay dos arreglos de datos (`pw_enc` y `flag_enc`) que el decompilador no muestra con su contenido.

### 2. Localizar los arreglos con gdb

```
gdb -q ./re02.bin
(gdb) info variables
```

Salida relevante:

```
0x0000000000004010  pw_enc
0x0000000000004020  flag_enc
```

Así sabemos que `pw_enc` tiene 10 bytes y `flag_enc` 31 bytes.

### 3. Leer los bytes

```
(gdb) x/10xb &pw_enc
(gdb) x/31xb &flag_enc
```

### 4. Recuperar la contraseña

Como `pw_enc[i] = pw[i] ^ 0x42`, la contraseña se obtiene aplicando el mismo XOR. En gdb, define una función que lo calcule:

```
(gdb) define showpw
>set $i = 0
>while $i < 10
>  printf "%c", *((unsigned char*)&pw_enc + $i) ^ 0x42
>  set $i = $i + 1
>end
>printf "\n"
>end
(gdb) showpw
sunshine42
```

### 5. Ejecutar el programa con la contraseña

```
(gdb) run
Enter password: sunshine42
Access granted!
deadface{x0r_1s_not_encryption}
```

El programa imprime la flag directamente, porque la contraseña correcta es la clave para descifrarla.

## Flag

```
deadface{x0r_1s_not_encryption}
```

## Por qué funciona

- **XOR es reversible:** si `c = p ^ k`, entonces `p = c ^ k`. Con una constante (`0x42`) basta con volver a aplicarla.
- **La clave se reutiliza:** la contraseña sirve como clave cíclica de 10 bytes para la flag. Esto hace que la verificación y el descifrado dependan de la misma información.
- **Sin cifrado real:** el nombre de la flag lo dice: "XOR is not encryption". Ocultar con XOR solo impide leer el texto con `strings`, no protege el contenido frente a alguien que analice la lógica.

## Errores comunes

- **Usar `strings` buscando la flag.** No aparece en texto claro, por eso el reto lo advierte.
- **Escribir `pw_enc[0]` en gdb.** Como el binario no tiene información de tipos, hay que usar `x` o casts como `*((unsigned char*)&pw_enc + i)`.
- **Olvidar el módulo de 10 en la flag.** El índice de la clave es `i % 10`, no `i`.
- **Ignorar la longitud.** Si la contraseña no mide exactamente 10 caracteres, el programa la rechaza antes de comparar.

## Lecciones

- Cuando un programa compara entradas con datos almacenados, los datos se pueden revertir aplicando la misma operación.
- En reversing, los símbolos (`info variables`) dan las direcciones de los datos sin necesidad de desensamblar todo.
- gdb puede ejecutar cálculos sencillos con `define` y `printf`, sin herramientas externas.
- Una operación XOR con clave constante o reutilizada no es cifrado seguro.

end
