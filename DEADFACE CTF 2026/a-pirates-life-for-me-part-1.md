# A Pirate's Life for Me: Part 1

| Campo | Valor |
|---|---|
| Reto | A Pirate's Life for Me: Part 1 |
| Puntos | 25 |
| Categoría | PCAP / Forense de red |
| Autor | @Cyb0rgSw0rd |
| Archivo | `pirateslife.pcap` |
| Flag | `deadface{X-M4rk5_th3_sp0t_I_gu355}` |

## Descripción

Una captura del WiFi de una cafetería, tomada justo después de varias brechas (la universidad, un sitio gubernamental y un hospital). El barista vio a alguien usando un navegador que nunca había visto. Hay que revisar la captura y encontrar la bandera.

## Resumen

El tráfico HTTP de un cliente con el user agent `SunstalkerDFBrower/2.0` contiene tres headers personalizados. Cada uno lleva una parte de la bandera, identificada por su número (`X-1`, `X-2`, `X-3`). Al unir las partes en orden se obtiene la flag completa.

## Paso a paso

### 1. Abrir la captura y localizar el flujo HTTP sospechoso

En Wireshark, abre `pirateslife.pcap`. La captura tiene más de 440 000 paquetes, así que conviene filtrar desde el inicio. Un primer filtro útil es buscar el user agent del navegador desconocido:

```
http.user_agent contains "Sunstalker"
```

Solo aparecen unas pocas peticiones, todas del mismo cliente (`172.16.14.43`).

### 2. Revisar los headers personalizados

Al abrir cada petición y mirar la sección HTTP, aparecen headers que no son estándar. Por ejemplo, en el frame 19114 (GET a `nightvaleuniversity.edu`):

```
X-1-Trace-Part: deadface{X-M4rk5_
```

Hay otros dos con el mismo patrón en peticiones a distintos dominios.

### 3. Extraer las peticiones con `tshark`

También puedes obtener todos los headers desde la línea de comandos:

```bash
tshark -r pirateslife.pcap -Y 'http.user_agent contains "Sunstalker"' \
  -T fields -e frame.number -e http.host -e http.request.uri -e http.request.line
```

Si el archivo está comprimido, extrae primero el `.7z`. Otra opción es buscar directamente en los bytes del archivo:

```bash
grep -a -o "X-[0-9]-[A-Za-z-]*: [^\r]*" pirateslife.pcap
```

### 4. Ordenar y unir las partes

Las tres partes aparecen en peticiones a dominios distintos:

| Parte | Header | Host |
|---|---|---|
| 1 | `X-1-Trace-Part: deadface{X-M4rk5_` | `nightvaleuniversity.edu` |
| 2 | `X-2-Mark: th3_sp0t_` | `aurorahhs.com` |
| 3 | `X-3-Spot: I_gu355}` | `birdsarejustbirds.gov` |

Al unir los valores en el orden de su número, queda:

```
deadface{X-M4rk5_th3_sp0t_I_gu355}
```

## Flag

```
deadface{X-M4rk5_th3_sp0t_I_gu355}
```

## Por qué funciona

- **Tráfico HTTP en texto claro:** los headers HTTP viajan sin cifrar, así que cualquiera con la captura puede leerlos.
- **Identificador del cliente:** el user agent es una forma sencilla de agrupar el tráfico de un mismo dispositivo, aunque el navegador tenga un nombre poco común.
- **Fragmentación por headers:** cada petición lleva una parte del mensaje, y el número de la parte indica el orden.

## Errores comunes

- **Buscar solo en el primer header encontrado.** La flag está repartida en tres peticiones, y ninguna contiene la bandera completa.
- **Ignorar los nombres de los headers.** No todos siguen el mismo formato (`X-1-Trace-Part`, `X-2-Mark`, `X-3-Spot`), así que conviene leerlos todos.
- **Unir las partes en el orden en que aparecen en la captura.** El orden correcto es el número de parte, que no coincide necesariamente con el orden de los frames.

## Lecciones

- Filtra por atributos del tráfico (user agent, host, método) para reducir una captura grande a unos pocos paquetes.
- Revisa los headers HTTP personalizados: los atacantes y los retos los usan para ocultar datos.
- Si el enunciado habla de un dispositivo o navegador raro, busca su user agent antes de revisar todo el tráfico.
- Cuando la flag está partida, identifica el patrón de numeración y reconstrúyela en orden.
