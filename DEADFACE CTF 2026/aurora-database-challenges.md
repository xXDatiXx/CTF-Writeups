# Aurora Health: Retos de bases de datos

Este documento resume seis retos de SQL sobre la base de datos de Aurora Health, expuesta en el leak de DEADFACE. Todos se resuelven con consultas MySQL en la shell provista.

## Resumen

| # | Reto | Puntos | Base / tablas principales | Flag |
|---|---|---|---|---|
| 1 | Admitted Under Another Name | 15 | `aurora_ehr.patients`, `clinical_notes`, `encounters` | `deadface{AH-0044719}` |
| 2 | Schedule of Concern | 20 | `aurora_pharmacy.drugs` | `deadface{9}` |
| 3 | The Attending | 40 | `aurora_ehr.encounters`, `providers` | `deadface{mreyes}` |
| 4 | Prying Eyes | 55 | `aurora_audit.access_log`, `users` | `deadface{rborden}` |
| 5 | Veltrexa (audit trail) | — | `aurora_trials.data_changes`, `results` | `deadface{2.3}` |
| 6 | Diversion (Schedule II) | — | `aurora_pharmacy.dispenses`, `prescriptions`, `prescribers`, `drugs` | `deadface{BR2938471}` |

Los retos 1 a 4 forman una cadena: la marca VIP lleva al paciente, el paciente al ingreso, el ingreso al médico, y el MRN permite buscar quién consultó el expediente.

---

## 1. Admitted Under Another Name

**Objetivo:** encontrar el MRN real del paciente VIP que se registró con un nombre falso.

**Pasos:**

1. Enumerar las tablas con `INFORMATION_SCHEMA.TABLES`. Las relevantes son `aurora_ehr.patients`, `clinical_notes`, `encounters` y `aurora_audit.access_log`.
2. Revisar las columnas de `patients`. Aparecen `is_vip`, `alias` y `mrn`.
3. Buscar la pista en las notas clínicas:
   ```sql
   SELECT * FROM aurora_ehr.clinical_notes WHERE note_text LIKE '%VIP%';
   ```
   La nota 9001 dice "Patient admitted under alias per VIP protocol... See confidential addendum", y pertenece al encuentro 5017.
4. Listar los VIP:
   ```sql
   SELECT patient_id, mrn, first_name, last_name, alias, dob, is_vip, deleted_at
   FROM aurora_ehr.patients WHERE is_vip = 1;
   ```
   Hay un único registro: `patient_id` 1007, MRN `AH-0044719`.
5. Confirmar con `encounters` que el encuentro 5017 pertenece al paciente 1007.

**Flag:** `deadface{AH-0044719}`

**Nota:** las consultas de verificación (duplicados por fecha de nacimiento y comparación con `access_log`) recomendadas en el write-up individual deben ejecutarse antes de dar el reto por cerrado.

---

## 2. Schedule of Concern

**Objetivo:** contar los medicamentos del formulario que son DEA Schedule II.

**Pasos:**

1. Revisar las columnas de `aurora_pharmacy.drugs`. La clasificación está en `dea_schedule`.
2. Revisar los valores distintos para detectar formatos inconsistentes:
   ```sql
   SELECT dea_schedule, COUNT(*) AS total
   FROM aurora_pharmacy.drugs GROUP BY dea_schedule;
   ```
   Resultado: `II` 9, `III` 4, `IV` 5, `V` 2, `N` 12. Los valores están limpios.
3. Contar:
   ```sql
   SELECT COUNT(*) AS schedule_ii_count
   FROM aurora_pharmacy.drugs WHERE dea_schedule = 'II';
   ```

**Flag:** `deadface{9}`

**Lección:** antes de filtrar, revisa los valores reales de la columna. Usar igualdad exacta evita contar de más con `LIKE`.

---

## 3. The Attending

**Objetivo:** identificar al médico responsable (attending) del único ingreso inpatient de noviembre de 2025 del paciente VIP, y reportar su username.

**Pasos:**

1. Partir del paciente VIP identificado en el reto 1 (`patient_id` 1007).
2. Buscar su ingreso inpatient en noviembre de 2025:
   ```sql
   SELECT encounter_id, encounter_type, attending_provider_id, admit_date, discharge_date
   FROM aurora_ehr.encounters
   WHERE patient_id = 1007 AND encounter_type = 'Inpatient'
     AND admit_date BETWEEN '2025-11-01' AND '2025-11-30';
   ```
   Resultado: encuentro 5017, `attending_provider_id` 5.
3. Buscar al proveedor en `providers`:
   ```sql
   SELECT * FROM aurora_ehr.providers WHERE provider_id = 5;
   ```
   Resultado: Marcus Reyes, Pain Management, Pain Clinic, username `mreyes`.

**Flag:** `deadface{mreyes}`

**Lección:** las relaciones clínicas se siguen por claves foráneas (paciente → encuentro → proveedor). Verifica también que el departamento del encuentro coincida con el del proveedor.

---

## 4. Prying Eyes

**Objetivo:** encontrar la cuenta que consultó más veces el expediente del paciente VIP, y reportar su username.

**Pasos:**

1. Usar el MRN del VIP (`AH-0044719`). El `access_log` lo referencia en `patient_mrn`.
2. Contar accesos por cuenta:
   ```sql
   SELECT user_id, COUNT(*) AS accesses
   FROM aurora_audit.access_log
   WHERE patient_mrn = 'AH-0044719'
   GROUP BY user_id ORDER BY accesses DESC;
   ```
   Resultado: `user_id` 10 con 47 accesos. El siguiente tiene 5.
3. Resolver el usuario:
   ```sql
   SELECT * FROM aurora_audit.users WHERE user_id = 10;
   ```
   Resultado: `rborden`, Rebecca Borden, Health Information Clerk, HIM.
4. Verificar: contar por `patient_id = 1007` da los mismos resultados.

**Flag:** `deadface{rborden}`

**Lección:** los logs de auditoría pueden usar un identificador distinto al ID interno. Verifica el resultado con un segundo campo de identificación.

---

## 5. Veltrexa (audit trail)

**Objetivo:** recuperar el valor original que fue sobrescrito en un endpoint de eficacia primario de un estudio de Fase III.

**Pasos:**

1. Revisar las columnas de `aurora_trials.data_changes`: `change_id`, `study_id`, `table_name`, `record_ref`, `field_name`, `old_value`, `new_value`, `changed_by`, `changed_at`, `reason`.
2. Agrupar por tabla y campo para localizar cambios poco frecuentes:
   ```sql
   SELECT table_name, field_name, COUNT(*) AS cambios
   FROM aurora_trials.data_changes
   GROUP BY table_name, field_name ORDER BY cambios;
   ```
   El campo `results.primary_efficacy_delta` tiene una sola edición. Las demás son rutinarias (`subjects.arm`, `subjects.status`, `subjects.enrollment_date`).
3. Consultar esa edición:
   ```sql
   SELECT * FROM aurora_trials.data_changes
   WHERE table_name = 'results' AND field_name LIKE '%efficacy%'
   ORDER BY changed_at;
   ```
   Resultado: change 500001, `record_ref` VELT-0137, `old_value` 2.3, `new_value` 6.0, `changed_by` mreyes, motivo "Query resolution per monitor".

**Flag:** `deadface{2.3}`

**Verificación pendiente:** confirmar que el estudio 1 es Veltrexa y que es Fase III:
```sql
SELECT study_id, study_name, phase FROM aurora_trials.studies WHERE study_id = 1;
```

**Lección:** en auditorías, busca las ediciones que no encajan con el patrón del resto. Una sola modificación en un campo crítico es la señal más fuerte.

---

## 6. Diversion (Schedule II)

**Objetivo:** encontrar el prescriptor con mayor cantidad total de Schedule II dispensado entre el 1 de octubre y el 31 de diciembre de 2025, y reportar su número DEA.

**Pasos:**

1. Revisar las columnas de las cuatro tablas. Las claves de unión son `dispenses.rx_id` → `prescriptions.rx_id`, `prescriptions.drug_id` → `drugs.drug_id` y `prescriptions.prescriber_id` → `prescribers.prescriber_id`. La cantidad real dispensada está en `dispenses.quantity_dispensed`.
2. Agregar:
   ```sql
   SELECT pr.prescriber_id, pr.dea_number, pr.first_name, pr.last_name,
          COUNT(*) AS dispensaciones,
          SUM(d.quantity_dispensed) AS cantidad_total
   FROM aurora_pharmacy.dispenses d
   JOIN aurora_pharmacy.prescriptions p ON d.rx_id = p.rx_id
   JOIN aurora_pharmacy.drugs dr ON p.drug_id = dr.drug_id
   JOIN aurora_pharmacy.prescribers pr ON p.prescriber_id = pr.prescriber_id
   WHERE dr.dea_schedule = 'II'
     AND d.dispensed_at >= '2025-10-01'
     AND d.dispensed_at < '2026-01-01'
   GROUP BY pr.prescriber_id, pr.dea_number, pr.first_name, pr.last_name
   ORDER BY cantidad_total DESC;
   ```
3. Resultado: Marcus Reyes (prescriber_id 2, DEA `BR2938471`) con 5220 unidades en 29 dispensaciones. El siguiente, Dorothy Hill, tiene 150.

**Flag:** `deadface{BR2938471}`

**Lección:** cuando una consulta falla por nombre de columna, revisa el esquema en lugar de adivinarlo. Y un valor extremo frente a la mediana es la señal típica de desvío.

---

## Lecciones generales

- Empieza siempre con `INFORMATION_SCHEMA` para conocer tablas y columnas. Varios errores vinieron de suponer nombres como `prescription_id` en lugar de `rx_id`.
- Las pistas suelen estar en texto libre (notas clínicas) o en campos de auditoría (`reason`, `changed_by`).
- Verifica cada respuesta con un segundo camino: otro campo de identificación, otra tabla o otra consulta.
- Agrupa antes de decidir. Un conteo o una suma por entidad revela rápidamente los valores atípicos.
