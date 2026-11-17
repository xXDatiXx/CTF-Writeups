# Bad Guys Be Bad

| Campo | Valor |
|---|---|
| Reto | Bad Guys Be Bad |
| Puntos | 350 |
| Categoría | PCAP / Forense de red |
| Autor | @RP-01? |
| Archivo | `deadface_pcap02.pcap` |
| Herramienta | Wireshark |
| Flag | `deadface{c2_traffic_be_bussing}` |

## Descripción

Ya sabemos quién y qué pasó. Ahora hay que encontrar el secreto más oscuro del miembro de DEADFACE responsable. El enunciado indica que está en una ubicación externa de archivos, pero no dice dónde.

## Resumen

El host infectado (`192.168.1.50`) descarga una configuración desde `45.13.37.7:8080` (`/staging.bin`). La configuración indica que el canal de exfiltración es DNS, con la clave XOR `Sp00ky` y el dominio `exfil.deadface-c2.net`. Después, el host envía datos en etiquetas DNS. Al unir esas etiquetas, decodificar base32 y aplicar XOR con la clave se obtiene la flag.

## Paso a paso

### 1. Abrir la captura y confirmar el tamaño

Abre `deadface_pcap02.pcap` en Wireshark. Son unos 544 paquetes, casi todos UDP y TCP. Con **Statistics → Protocol Hierarchy** se ve que domina UDP (DNS) y que hay tráfico HTTP sobre TCP.

### 2. Descartar WireGuard

Antes de buscar nada, comprueba que no haya túneles VPN que haya que descifrar. Aplica el filtro:

```
udp.port == 51820
```

No aparece ningún paquete. La captura no contiene WireGuard, así que todo está en texto claro (HTTP y DNS).

### 3. Revisar las peticiones HTTP

Aplica el filtro:

```
http.request
```

La mayoría son navegación normal hacia dominios comunes (`www.github.com`, `fonts.googleapis.com`, `s3.amazonaws.com`, etc.). Una petición destaca por no ser de navegación:

```
GET /staging.bin HTTP/1.1
Host: 45.13.37.7:8080
User-Agent: X-Loader/1.0 (...)
```

Ya que el destino es una IP y no un dominio, y que el User-Agent se llama `X-Loader`, es sospechoso.

### 4. Seguir el stream y leer la configuración

Haz clic derecho sobre esa petición y selecciona **Follow → TCP Stream**. La respuesta del servidor contiene:

```
# staging config -- do not commit
mode=exfil
channel=dns
xor_key=Sp00ky
target=exfil.deadface-c2.net
```

Esa configuración responde tres preguntas:

- El canal de exfiltración es **DNS**.
- La clave XOR es **`Sp00ky`**.
- El dominio de destino es **`exfil.deadface-c2.net`**.

También puedes exportar el archivo con **File → Export Objects → HTTP** para tenerlo guardado.

### 5. Buscar las consultas DNS al dominio de exfiltración

Aplica el filtro:

```
dns.qry.name contains "exfil.deadface-c2.net"
```

Aparecen cinco consultas, en este orden (se puede ver con la columna de tiempo):

| Consulta | Etiqueta de datos |
|---|---|
| `s00-G4KVCVANDAYB.exfil.deadface-c2.net` | `G4KVCVANDAYB` |
| `s01-KS2TLETCOASR.exfil.deadface-c2.net` | `KS2TLETCOASR` |
| `s02-KYGRAMBPKJKT.exfil.deadface-c2.net` | `KYGRAMBPKJKT` |
| `s03-IGZGANBVSBI6.exfil.deadface-c2.net` | `IGZGANBVSBI6` |
| `s04-FY.exfil.deadface-c2.net` | `FY` |

El prefijo `sNN-` indica el orden. La parte que sigue son los datos codificados en base32.

Cada consulta tiene una respuesta del servidor (`192.168.1.1`), que no aporta datos pero confirma la comunicación.

Para ver los datos sin depender del orden de los paquetes, agrega la columna `dns.qry.name` a la vista y ordena por la etiqueta `sNN`.

### 6. Unir las etiquetas y decodificar

Une los datos en el orden de la secuencia:

```
G4KVCVANDAYB KS2TLETCOASR KYGRAMBPKJKT IGZGANBVSBI6 FY
```

Wireshark no decodifica base32 ni XOR por sí solo, así que usa una herramienta auxiliar como **CyberChef**:

1. **From Base32** con la cadena unida (añade el relleno `=` si lo pide).
2. **XOR** con la clave `Sp00ky` en formato UTF8, con la opción de clave repetida.

Equivalente en Python, si lo prefieres:

```python
import base64
labels = ["G4KVCVANDAYB","KS2TLETCOASR","KYGRAMBPKJKT","IGZGANBVSBI6","FY"]
s = "".join(labels)
raw = base64.b32decode(s + "=" * ((8 - len(s) % 8) % 8))
key = b"Sp00ky"
print(bytes(b ^ key[i % len(key)] for i, b in enumerate(raw)).decode())
```

Resultado:

```
deadface{c2_traffic_be_bussing}
```

## Flag

```
deadface{c2_traffic_be_bussing}
```

## Pista falsa

El User-Agent de la petición a `staging.bin` es `X-Loader/1.0` y contiene una cadena en base64. Al decodificarla sale "nice try - wrong thread, keep digging". No forma parte de la flag.

## Por qué funciona

- **Tráfico en texto claro:** HTTP y DNS sin cifrar permiten leer la configuración del malware y los datos exfiltrados.
- **Exfiltración por DNS:** el malware esconde datos en nombres de dominio. Muchos firewalls permiten DNS sin revisarlo a fondo.
- **Capas de codificación:** base32 para que los datos sean válidos en un nombre DNS, y XOR con una clave fija para ocultarlos de una lectura casual.

## Errores comunes

- **Buscar WireGuard.** El enunciado lo menciona como pista falsa. Si buscas `udp.port == 51820` y no aparece nada, no hay túnel que descifrar.
- **Ignorar el orden de las etiquetas.** Unir las etiquetas en otro orden produce base32 inválido o texto sin sentido.
- **Olvidar el relleno de base32.** Algunas herramientas requieren `=` al final.
- **Tomar la pista falsa por la flag.** La cadena "nice try" no tiene el formato `deadface{...}`.

## Lecciones

- Un destino por IP directa en lugar de un dominio, con un User-Agent poco habitual, es una señal fuerte de tráfico malicioso.
- Un archivo de configuración en texto claro expone todo el plan: canal, clave y destino.
- Las consultas DNS con nombres muy largos o con prefijos numerados son una señal clara de exfiltración.
- Para cerrar el análisis, combina Wireshark para encontrar los datos y una herramienta de decodificación para transformarlos.
