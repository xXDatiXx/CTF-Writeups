# Schedule of Concern

| Campo | Valor |
|---|---|
| Reto | Schedule of Concern |
| Puntos | 20 |
| Categoría | SQL / Database |
| Autor | @syyntax |
| Servicio | MySQL shell de Aurora Health |
| Flag | `deadface{9}` |

## Descripción

El formulario de medicamentos de Aurora Health se filtró en DEADFACE. Antes de evaluar la exposición del suministro de sustancias controladas, los investigadores necesitan una línea base: cuántos medicamentos del formulario pertenecen a la clase más estrictamente regulada, DEA Schedule II.

## Resumen

La clasificación DEA está en la columna `dea_schedule` de la tabla `aurora_pharmacy.drugs`. Contar los registros con valor `II` da el resultado. No hay registros eliminados ni variantes de formato que requieran limpieza.

## Paso a paso

### 1. Revisar columnas de `drugs`

```sql
SELECT COLUMN_NAME, DATA_TYPE
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_SCHEMA = 'aurora_pharmacy' AND TABLE_NAME = 'drugs';
```

Columnas: `drug_id`, `ndc`, `brand_name`, `generic_name`, `dea_schedule`, `form`, `strength`.

### 2. Revisar valores de `dea_schedule`

```sql
SELECT dea_schedule, COUNT(*) AS total
FROM aurora_pharmacy.drugs
GROUP BY dea_schedule;
```

| dea_schedule | total |
|---|---|
| II | 9 |
| III | 4 |
| IV | 5 |
| V | 2 |
| N | 12 |

La categoría `N` indica medicamentos no controlados. Antes de contar conviene revisar los valores, porque un formato inconsistente (`CII`, `2`) provocaría un conteo incompleto.

### 3. Contar Schedule II

```sql
SELECT COUNT(*) AS schedule_ii_count
FROM aurora_pharmacy.drugs
WHERE dea_schedule = 'II';
```

Resultado: **9**.

## Flag

```
deadface{9}
```

## Errores comunes

- Contar con `LIKE '%II%'`, que también coincidiría con valores como `III`. Usar igualdad exacta evita ese error.
- Olvidar revisar los valores distintos de la columna antes de filtrar, lo que puede dejar fuera registros con formato diferente.

## Lecciones

- Antes de escribir un filtro, revisa los valores reales de la columna con `GROUP BY`.
- Un `LIKE` demasiado amplio puede contar de más; la igualdad exacta es más segura cuando el dominio de valores es pequeño y conocido.
