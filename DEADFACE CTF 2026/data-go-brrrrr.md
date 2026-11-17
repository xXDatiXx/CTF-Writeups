# Data Go Brrrrr

| Campo | Valor |
|---|---|
| Reto | Data Go Brrrrr |
| Puntos | 25 |
| Categoría | PCAP / Forense de red |
| Autor | @RP-01? |
| Archivo | `PCAP01.pcap` |
| Flag | `deadface{icmp_3xfil_wh3n_th3y_least_susp3ct}` |

## Descripción

Un cliente quiere saber qué pasa en su red. Hay datos saliendo de la red y el tráfico sospechoso se ha limitado a un pequeño segmento. El objetivo es encontrar la flag asociada a los datos que se están exfiltrando.

## Resumen

La captura mezcla tráfico normal (pings con `id=0x0001`, DNS y HTTP) con un flujo ICMP distinto: pings con `id=0x0539` entre `192.168.1.50` y `10.10.14.7`. Ese flujo no recibe respuestas y su campo de datos contiene texto en base64, dividido en fragmentos a lo largo de varios paquetes. Al extraer los fragmentos en orden, unirlos y decodificar el base64, se obtiene la flag.

## Paso a paso

### 1. Identificar el tráfico sospechoso

En Wireshark, la captura muestra dos grupos de tráfico:

- **Normal:** pings con `id=0x0001` hacia `192.168.1.1`, una consulta DNS a `www.example.com` y una petición HTTP a `93.184.216.34`.
- **Sospechoso:** pings con `id=0x0539` (1337 en decimal) entre `192.168.1.50` y `10.10.14.7`. Las peticiones no tienen respuesta ("no response found!") y su tamaño es distinto al de los pings normales.

Para aislar el flujo sospechoso, usa el filtro:

```
icmp.ident == 0x0539 && icmp.type == 8
```

### 2. Extraer los datos de cada paquete

```bash
tshark -r PCAP01.pcap -Y "icmp.ident == 0x0539 && icmp.type == 8" \
  -T fields -e frame.number -e icmp.seq -e data.data > datos_icmp.txt
cat datos_icmp.txt
```

Salida:

```
13  0  5a4756685a475a68
15  1  5932563761574e74
17  2  6346387a65475a70
19  3  6246393361444e75
21  4  5833526f4d336c66
23  5  6247566863335266
25  6  6333567a63444e6a
27  7  6448303d
```

Cada campo `data.data` está en hexadecimal. Las columnas son: número de frame, número de secuencia (`icmp.seq`) y datos.

### 3. Convertir el hexadecimal a texto

Al pasar cada bloque de hex a ASCII, se obtiene una cadena base64 dividida en trozos:

| seq | Hex | ASCII |
|---|---|---|
| 0 | `5a4756685a475a68` | `ZGVhZGZh` |
| 1 | `5932563761574e74` | `Y2V7aWNt` |
| 2 | `6346387a65475a70` | `cF8zeGZp` |
| 3 | `6246393361444e75` | `bF93aDNu` |
| 4 | `5833526f4d336c66` | `X3RoM3lf` |
| 5 | `6247566863335266` | `bGVhc3Rf` |
| 6 | `6333567a63444e6a` | `c3VzcDNj` |
| 7 | `6448303d` | `dH0=` |

### 4. Unir los fragmentos y decodificar base64

Los trozos se unen en el orden de `icmp.seq`, y el resultado es:

```
ZGVhZGZhY2V7aWNtcF8zeGZpbF93aDNuX3RoM3lfbGVhc3Rfc3VzcDNjdH0=
```

Un script para hacer todo el proceso:

```python
import base64
import binascii

datos = b""
with open("datos_icmp.txt") as f:
    filas = [l.strip().split("\t") for l in f if l.strip()]

# Ordenar por número de secuencia y concatenar
for fila in sorted(filas, key=lambda x: int(x[1])):
    datos += binascii.unhexlify(fila[2])

b64 = datos.decode()
print(base64.b64decode(b64).decode())
```

Resultado:

```
deadface{icmp_3xfil_wh3n_th3y_least_susp3ct}
```

## Flag

```
deadface{icmp_3xfil_wh3n_th3y_least_susp3ct}
```

## Por qué funciona

- **ICMP como canal encubierto:** el protocolo ICMP sirve para diagnóstico (ping), pero su campo de datos admite cualquier contenido. Un atacante puede llevar información en él para evitar firewalls que solo vigilan HTTP o DNS.
- **Codificación en dos capas:** el texto se pasa a base64 y luego se parte en fragmentos. Así, cada paquete lleva solo una parte del mensaje.
- **Orden por secuencia:** `icmp.seq` indica el orden original de los fragmentos. Hay que usarlo para reconstruir el mensaje correctamente.

## Errores comunes

- **Unir los fragmentos sin ordenarlos.** Si se concatenan en el orden de los frames, el resultado puede ser incorrecto si hubo retransmisiones o paquetes intercalados.
- **Decodificar el hexadecimal directamente como flag.** La salida hexadecimal primero da una cadena base64, no el texto final.
- **Ignorar los paquetes sin respuesta.** Ese fue justo el indicador del tráfico anómalo.

## Lecciones

- En un análisis de red, un flujo con un identificador poco común (como `id=0x0539`) y sin respuestas merece revisión.
- Los campos de datos de ICMP pueden esconder información. Herramientas como `tshark` permiten extraerlos fácilmente con filtros.
- Las capas de codificación (hex, base64) son transformaciones sencillas. Identificarlas rápidamente acelera el análisis.
- Cuando el resultado parece una cadena base64, decodifícala antes de buscar la flag.
