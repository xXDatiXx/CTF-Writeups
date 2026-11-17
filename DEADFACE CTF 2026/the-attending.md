# The Attending

| Campo | Valor |
|---|---|
| Reto | The Attending |
| Puntos | 40 |
| Categoría | SQL / Database |
| Autor | @syyntax |
| Servicio | MySQL shell de Aurora Health |
| Flag | `deadface{mreyes}` |

## Descripción

El paciente marcado como VIP (`is_vip = 1`) en la tabla `patients` de Aurora Health tuvo exactamente un ingreso inpatient en noviembre de 2025. El objetivo es identificar al médico que firmó ese ingreso, el primer nombre de la cadena que DEADFACE utilizó, y reportar su nombre de usuario en el sistema.

## Resumen

El paciente VIP es el `patient_id` 1007, identificado en el reto anterior. Su ingreso inpatient de noviembre de 2025 es el encuentro 5017, cuyo `attending_provider_id` es 5. Ese ID corresponde a Marcus Reyes en la tabla `providers`, con el `username` `mreyes`.

## Paso a paso

### 1. Confirmar el ingreso inpatient de noviembre de 2025

```sql
SELECT encounter_id, encounter_type, attending_provider_id, admit_date, discharge_date
FROM aurora_ehr.encounters
WHERE patient_id = 1007
  AND encounter_type = 'Inpatient'
  AND admit_date BETWEEN '2025-11-01' AND '2025-11-30';
```

Resultado: un único encuentro, `5017`, con `attending_provider_id` 5, admisión el 2025-11-14 y alta el 2025-11-17.

### 2. Revisar la estructura de `providers`

```sql
SELECT COLUMN_NAME, DATA_TYPE
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_SCHEMA = 'aurora_ehr' AND TABLE_NAME = 'providers';
```

La tabla incluye `provider_id`, `first_name`, `last_name`, `specialty`, `department`, `username`, `status` y `handler_ref`, entre otras.

### 3. Buscar al proveedor 5

```sql
SELECT * FROM aurora_ehr.providers
WHERE provider_id = 5;
```

| provider_id | first_name | last_name | specialty | department | username | status |
|---|---|---|---|---|---|---|
| 5 | Marcus | Reyes | Pain Management | Pain Clinic | mreyes | active |

El departamento coincide con el del encuentro (*Pain Clinic*), lo que confirma la relación.

## Flag

```
deadface{mreyes}
```

## Errores comunes

- Tomar el paciente equivocado. El filtro `is_vip = 1` devuelve solo un registro, pero conviene verificarlo en lugar de asumirlo.
- Confundir `attending_provider_id` con otro campo de proveedor. En `encounters`, el campo correcto es el del médico responsable del ingreso.
- Buscar el username en `aurora_audit.users` cuando `providers` ya lo contiene. Esa tabla podría tener cuentas de otros usuarios con nombres parecidos.

## Lecciones

- Las cadenas de relaciones en bases clínicas se siguen por claves foráneas: paciente → encuentro → proveedor.
- Filtrar por tipo de encuentro y rango de fechas evita tomar un ingreso que no corresponde.
- Verifica que el departamento del encuentro coincida con el del proveedor como control adicional.
