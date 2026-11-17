# Looking Back

| Campo | Valor |
|---|---|
| Reto | Looking Back |
| Puntos | 30 |
| Categoría | Forensics / Privilege Escalation / Linux |
| Autor | @syyntax |
| Servicio | Terminal de Linux (charon) |
| Flag | `deadface{h1st0ry_r3m3mb3rs_4ll}` |

## Descripción

Quien usó por última vez la cuenta `svc-deploy` fue descuidado. Hay muchos miembros de DEADFACE en esta máquina. El objetivo es acceder a la cuenta de uno de ellos y leer la flag de su directorio personal.

## Resumen

La cuenta `svc-deploy` no tiene permisos de sudo, pero su historial de comandos contiene un script de rotación de contraseñas que dejó en texto plano la contraseña de `deephax` (`Sk4t3rB0y_S1nce_2011`), aplicada con `chpasswd`. Con esa credencial se cambia a `deephax` y se lee `flag.txt` en su home.

## Paso a paso

### 1. Verificar el contexto y buscar rastros de `svc-deploy`

```bash
id
whoami
last svc-deploy | head -20
sudo grep -i "svc-deploy" /var/log/auth.log* 2>/dev/null | tail -40
```

`last` falla porque `/var/log/wtmp` no existe. `sudo` pide contraseña para `svc-deploy`, que no se conoce, así que hay que buscar otra vía.

### 2. Intentar otras fuentes de evidencia

```bash
ls -la /var/log/auth.log* /var/log/secure* 2>/dev/null
journalctl _COMM=sudo -o short 2>/dev/null | grep -i svc-deploy | tail -40
ls -la /home/
find /home -maxdepth 2 -iname "*flag*" 2>/dev/null
```

Los logs de autenticación no están disponibles para esta cuenta. En `/home` se ven los directorios de los miembros de DEADFACE, con permisos que solo permiten el acceso a su propio dueño.

### 3. Revisar el historial de cada miembro

```bash
for u in $(ls /home); do echo "== $u"; cat /home/$u/.bash_history 2>/dev/null | tail -5; done
```

El historial de `svc-deploy` contiene:

```bash
cat README.txt
systemctl status charon-collector.service || true
# ticket OPS-4471: rotate member pw after onboarding
echo "deephax:Sk4t3rB0y_S1nce_2011" | sudo chpasswd
history -c
```

La contraseña quedó en el historial de comandos. Además, el comando `history -c` no borra el archivo `.bash_history` del disco; solo limpia la sesión actual, por lo que el registro sigue disponible.

### 4. Buscar más rastros de `svc-deploy`

```bash
grep -ril "svc-deploy" /opt /srv /etc /var/www /home 2>/dev/null
```

Esto confirma `/opt/deploy/README.txt` como otra referencia, aunque la contraseña ya estaba en el historial.

### 5. Cambiar a `deephax` y leer la flag

```bash
su deephax
# Password: Sk4t3rB0y_S1nce_2011
strings /home/deephax/flag.txt
```

El directorio `/home/deephax` contiene `flag.txt`, `notes.txt` y el proyecto `kingmaker-scraper`, que incluye un archivo `gh0st404_note.txt` que puede dar contexto adicional.

## Flag

```
deadface{h1st0ry_r3m3mb3rs_4ll}
```

Nota: la flag de `/home/svc-deploy/flag.txt` corresponde a otro reto, por lo que no se usa aquí.

## Errores comunes

- Intentar adivinar la contraseña de `svc-deploy` con `sudo`. Es innecesario, y los intentos fallidos quedan registrados.
- Buscar solo en los logs. Cuando faltan o no son legibles, el historial de comandos de otros usuarios suele ser la fuente más útil.
- Ejecutar `cat` sobre `<archivo_de_flag>` tal cual aparece en la plantilla. Hay que usar el nombre real del archivo.

## Lecciones

- Los scripts de administración que incluyen credenciales en la línea de comandos dejan esas credenciales en el historial de bash. Usar variables de entorno, archivos con permisos restringidos o un gestor de secretos evita esta exposición.
- `history -c` solo limpia la memoria de la sesión. Para borrar el rastro hay que eliminar o vaciar `~/.bash_history`.
- Un ticket que pide "rotar contraseña tras el onboarding" es una señal de que la contraseña temporal se transmitió por un canal inseguro.
- Revisa los homes de otros usuarios aunque no tengas permisos completos: a menudo se puede leer el historial o los archivos de configuración de forma indirecta.
