# Admitted Under Another Name

| Campo | Valor |
|---|---|
| Reto | Admitted Under Another Name |
| Puntos | 15 |
| Categoría | SQL / Database |
| Autor | @syyntax |
| Servicio | MSSQL/MySQL shell de Aurora Health |
| Flag | `deadface{AH-0044719}` |

## Descripción

DEADFACE extrajo el registro de pacientes de Aurora Health. Entre los datos hay un paciente de alto perfil que se registró con un nombre falso, y el personal marcó su registro como VIP. El objetivo es encontrar a ese paciente y reportar su MRN real con el formato `deadface{MRN}`.

## Resumen

La marca VIP está en la tabla `patients`, pero el nombre falso no está en el registro VIP. La pista para vincular el alias con el paciente real aparece en una nota clínica que menciona el "VIP protocol" y un "confidential addendum". Esa nota pertenece a un encuentro, y el encuentro apunta a un `patient_id` concreto.

## Paso a paso

### 1. Enumerar tablas

```sql
SELECT TABLE_SCHEMA, TABLE_NAME
FROM INFORMATION_SCHEMA.TABLES
ORDER BY TABLE_SCHEMA, TABLE_NAME;
```

Se identificaron los esquemas de negocio `aurora_audit`, `aurora_ehr`, `aurora_pharmacy` y `aurora_trials`. Para este reto, las tablas relevantes son `aurora_ehr.patients`, `aurora_ehr.clinical_notes`, `aurora_ehr.encounters` y `aurora_audit.access_log`.

### 2. Revisar columnas de `patients`

```sql
SELECT COLUMN_NAME, DATA_TYPE
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_SCHEMA = 'aurora_ehr' AND TABLE_NAME = 'patients';
```

Hallazgos relevantes: `patient_id`, `mrn`, `first_name`, `last_name`, `alias`, `dob`, `is_vip`, `deleted_at`.

### 3. Buscar la nota con la pista

```sql
SELECT * FROM aurora_ehr.clinical_notes
WHERE note_text LIKE '%VIP%';
```

Resultado: la nota `9001` (tipo *Discharge Summary*, encuentro `5017`) dice: *"Patient admitted under alias per VIP protocol... See confidential addendum."*

### 4. Revisar todas las notas del encuentro

```sql
SELECT note_id, note_type, note_text, created_at
FROM aurora_ehr.clinical_notes
WHERE encounter_id = 5017;
```

Solo aparece la nota `9001`. El addendum no está como nota separada en esta tabla, así que la pista debe resolverse por otro camino.

### 5. Listar pacientes marcados como VIP

```sql
SELECT patient_id, mrn, first_name, last_name, alias, dob, is_vip, deleted_at
FROM aurora_ehr.patients
WHERE is_vip = 1;
```

Resultado: un único registro.

| patient_id | mrn | first_name | last_name | alias | dob | is_vip | deleted_at |
|---|---|---|---|---|---|---|---|
| 1007 | AH-0044719 | Gregory | Halloran | George Harmon | 1971-05-09 | 1 | NULL |

### 6. Vincular el encuentro con el paciente

```sql
SELECT * FROM aurora_ehr.encounters
WHERE encounter_id = 5017;
```

El encuentro `5017` pertenece al `patient_id` `1007`, con admisión el 2025-11-14, alta el 2025-11-17, departamento *Pain Clinic* y habitación `4C-12`. La fecha de la nota (2025-11-17) coincide con el alta.

Cadena de evidencia:

`clinical_notes (VIP, note 9001)` → `encounter 5017` → `patient_id 1007` → `MRN AH-0044719`

### 7. Verificación recomendada

Consultas para descartar registros duplicados o el uso de otro MRN:

```sql
SELECT patient_id, mrn, first_name, last_name, alias, dob, is_vip, deleted_at
FROM aurora_ehr.patients
WHERE dob = '1971-05-09'
   OR last_name LIKE '%Halloran%'
   OR alias LIKE '%Harmon%';

SELECT DISTINCT patient_mrn, patient_id
FROM aurora_audit.access_log
WHERE patient_id = 1007;
```

Nota: la tabla `access_log` tiene las columnas `log_id`, `user_id`, `patient_mrn`, `patient_id`, `action`, `resource`, `ip_address`, `workstation` y `accessed_at`. No tiene columna `details`, por lo que una consulta que la use devuelve error.

## Flag

```
deadface{AH-0044719}
```

## Errores comunes

- Buscar "VIP" directamente en `patients` solo muestra la marca, no el nombre falso. Hay que cruzar con otras tablas.
- Asumir que una columna `details` existe en `access_log`. Conviene consultar primero `INFORMATION_SCHEMA.COLUMNS`.
- Confiar solo en el alias o en el nombre. El dato útil es el `patient_id` que une notas, encuentros y pacientes.

## Lecciones

- Las marcas de "VIP" o protocolos especiales suelen dejar rastro en notas de texto libre, no solo en campos booleanos.
- Para resolver identidades, sigue las claves foráneas (`encounter_id` → `patient_id`) en lugar de comparar nombres.
- Mapea el esquema completo antes de consultar, porque los nombres de columna cambian entre tablas (`patient_id` en unas, `attending_provider_id` en otras).
