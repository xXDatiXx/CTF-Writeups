# Prying Eyes

| Campo | Valor |
|---|---|
| Reto | Prying Eyes |
| Puntos | 55 |
| Categoría | SQL / Database |
| Autor | @syyntax |
| Servicio | MySQL shell de Aurora Health |
| Flag | `deadface{rborden}` |

## Descripción

Aurora Health registra cada vez que un miembro del personal abre el expediente de un paciente. El objetivo es encontrar la cuenta que más veces accedió al expediente del paciente VIP y reportar su nombre de usuario.

## Resumen

El MRN del VIP (`AH-0044719`, obtenido en el reto *Admitted Under Another Name*) identifica sus accesos en `aurora_audit.access_log` mediante el campo `patient_mrn`. Agrupar por `user_id` y ordenar por número de accesos da como resultado la cuenta 10 con 47 accesos. Esa cuenta corresponde al usuario `rborden` en `aurora_audit.users`.

## Paso a paso

### 1. Contar accesos por cuenta para el MRN del VIP

```sql
SELECT user_id, COUNT(*) AS accesses
FROM aurora_audit.access_log
WHERE patient_mrn = 'AH-0044719'
GROUP BY user_id
ORDER BY accesses DESC;
```

| user_id | accesses |
|---|---|
| 10 | 47 |
| 3 | 5 |
| 7 | 2 |
| 12 | 2 |
| 6 | 1 |
| 18 | 1 |

La cuenta 10 tiene casi diez veces más accesos que la siguiente.

### 2. Revisar la estructura de `users`

```sql
SELECT COLUMN_NAME, DATA_TYPE
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_SCHEMA = 'aurora_audit' AND TABLE_NAME = 'users';
```

Columnas relevantes: `user_id`, `username`, `full_name`, `role`, `department`, `status`.

### 3. Resolver el `user_id` 10

```sql
SELECT * FROM aurora_audit.users
WHERE user_id = 10;
```

| user_id | username | full_name | role | department | status |
|---|---|---|---|---|---|
| 10 | rborden | Rebecca Borden | Health Information Clerk | HIM | active |

### 4. Verificación cruzada

Consultar por `patient_id` 1007 en lugar del MRN devuelve exactamente los mismos conteos, lo que confirma que los registros son consistentes:

```sql
SELECT user_id, COUNT(*) AS accesses
FROM aurora_audit.access_log
WHERE patient_id = 1007
GROUP BY user_id
ORDER BY accesses DESC;
```

## Flag

```
deadface{rborden}
```

## Errores comunes

- Dejar el placeholder `<user_id_con_mas_accesos>` tal cual en la consulta. MySQL no lo acepta como valor; hay que sustituirlo por el número real.
- Contar accesos sin agrupar por cuenta, lo que suma todos los registros del paciente y no identifica a nadie.
- Confundir `role` o `department` con el identificador. El dato a reportar es `username`.

## Lecciones

- Los logs de auditoría suelen referenciar a los pacientes por un identificador distinto al ID interno, así que conviene usar el campo que la tabla realmente indexa (`patient_mrn` aquí).
- Verificar el resultado con un segundo campo de identificación (`patient_id`) ayuda a detectar registros incompletos o inconsistentes.
- Una cuenta con un volumen de accesos muy superior al resto merece revisión, aunque en este caso la pregunta pedía solo el usuario.
