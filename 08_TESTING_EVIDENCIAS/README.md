# 08_TESTING_EVIDENCIAS

Pruebas que demuestran que la base **BD_DataSalud_Atenciones** funciona y que sus cifras son confiables. Cada prueba es un archivo `.sql` que se ejecuta en SQL Server Management Studio (SSMS) y devuelve una tabla que se puede capturar como evidencia.

## Requisitos

- La base ya cargada (restaurada desde el `.bak` o creada con los scripts de `03_SQL_SERVER`).
- Haber ejecutado `EXEC dbo.usp_cargar_warehouse;` después de la última carga (pruebas 3 y 4).

## Las 6 pruebas

| N.º | Archivo | Qué comprueba | Resultado esperado |
|---|---|---|---|
| 1 | `01_cuadre_por_lote.sql` | Por cada lote: filas cargadas + filas en cuarentena, y el paso `5_CUADRE` del `etl_log` | Cada lote con sus filas cargadas y rechazadas; el cuadre en `OK` |
| 2 | `02_integridad_del_modelo.sql` | Sin hechos huérfanos, sin claves repetidas, meses entre 1 y 12, sin cifras negativas ni filas sin lote | Todos los controles con `problemas = 0` y estado `OK` |
| 3 | `03_vistas_vs_tabla_de_hechos.sql` | Las 3 vistas suman lo mismo que `Atencion_Diagnostico` | Estado `OK` en las 3 vistas |
| 4 | `04_warehouse_vs_modelo.sql` | Las 3 tablas `dw.Resumen_*` suman lo mismo que el modelo relacional | Estado `OK` en las 3 tablas |
| 5 | `05_top_departamentos_y_diagnosticos.sql` | El modelo responde preguntas de negocio: top 10 de departamentos y ranking de diagnósticos | Mismo orden que los gráficos de Power BI |
| 6 | `06_evolucion_y_perfil.sql` | Evolución mensual con variación frente al mes anterior (`LAG`) y perfil por sexo y etapa | Una fila por mes, sin saltos inexplicables |

### Qué técnica usa cada una

- **CTE (`WITH ... AS`)**: arma una consulta temporal con nombre para ordenar la lógica (pruebas 1, 2, 3, 4 y 6).
- **`UNION ALL`**: junta varios controles en una sola tabla de resultados (pruebas 2, 3 y 4).
- **`LEFT JOIN ... WHERE ... IS NULL`**: busca filas sin pareja, es decir huérfanas (prueba 2).
- **`FULL OUTER JOIN`**: une lotes que están en una tabla, en la otra o en ambas (prueba 1).
- **`LAG() OVER (ORDER BY ...)`**: trae el valor del mes anterior para calcular la variación (prueba 6).
- **`SUM(SUM(x)) OVER ()`**: calcula el porcentaje de cada departamento sobre el total (prueba 5).
- **`CASE WHEN`**: convierte la comparación en un estado `OK` o `REVISAR`.

## Otras pruebas del proyecto (ya están en `03_SQL_SERVER`)

| Qué se prueba | Archivo |
|---|---|
| Funciones | `01_DATABASE/05_prueba_funciones.sql` |
| Carga y ETL | `02_AUTOMATIZACION/06_pruebas_carga.sql` |
| Roles y permisos | `03_SEGURIDAD/02_pruebas_roles.sql` |
| Triggers de auditoría y validación | `04_AUDITORIA/03_pruebas_triggers.sql` |
| Consultas de auditoría | `04_AUDITORIA/04_consultas_auditoria.sql` |
| Índice, antes y después | `06_RENDIMIENTO/01_indice_y_prueba_velocidad.sql` |
| Respaldo y restauración en `_TEST` | `05_BACKUPS/01` y `05_BACKUPS/02` |

## Cómo guardar las evidencias

1. Ejecutar el archivo en SSMS y capturar la pestaña **Resultados** (y **Mensajes** en las pruebas de tiempo).
2. Guardar la imagen en la carpeta `evidencias/` con el mismo número de la prueba, por ejemplo `evidencias/01_cuadre_por_lote.png`.
3. Anotar el resultado en la tabla de abajo.

## Registro de resultados

| N.º | Fecha | Responsable | Resultado | Evidencia |
|---|---|---|---|---|
| 1 | | | | `evidencias/01_cuadre_por_lote.png` |
| 2 | | | | `evidencias/02_integridad_del_modelo.png` |
| 3 | | | | `evidencias/03_vistas_vs_tabla_de_hechos.png` |
| 4 | | | | `evidencias/04_warehouse_vs_modelo.png` |
| 5 | | | | `evidencias/05_top_departamentos_y_diagnosticos.png` |
| 6 | | | | `evidencias/06_evolucion_y_perfil.png` |

## Consultas

Los scripts completos están en esta carpeta. Se resumen aquí para leerlos directamente en GitHub:

### 01_cuadre_por_lote
```sql
-- y que el ETL haya registrado su cuadre de sumas en OK.

USE BD_DataSalud_Atenciones;
GO

-- (A) Por lote: cuantas filas llegaron al modelo y cuantas a cuarentena
WITH cargado AS (
    SELECT lote_id,
           COUNT(*)                         AS filas_cargadas,
           SUM(CAST(atendidos  AS BIGINT))  AS atendidos_cargados,
           SUM(CAST(atenciones AS BIGINT))  AS atenciones_cargadas
    FROM dbo.Atencion_Diagnostico
    GROUP BY lote_id
),
rechazado AS (
    SELECT lote_id, COUNT(*) AS filas_cuarentena
    FROM dbo.tbl_cuarentena_atenciones
    GROUP BY lote_id
)
SELECT COALESCE(c.lote_id, r.lote_id)                         AS lote_id,
       ISNULL(c.filas_cargadas, 0)                            AS filas_cargadas,
       ISNULL(r.filas_cuarentena, 0)                          AS filas_cuarentena,
       ISNULL(c.filas_cargadas, 0) + ISNULL(r.filas_cuarentena, 0) AS filas_procesadas,
       ISNULL(c.atendidos_cargados, 0)                        AS atendidos_cargados,
       ISNULL(c.atenciones_cargadas, 0)                       AS atenciones_cargadas
FROM cargado c
FULL OUTER JOIN rechazado r ON r.lote_id = c.lote_id
ORDER BY 1;

-- (B) Lo que dejo escrito el ETL en el paso de cuadre (debe decir OK)
SELECT id_etl, fecha_hora, estado, detalle
FROM dbo.etl_log
WHERE etapa = '5_CUADRE'
ORDER BY id_etl;
GO
```

### 02_integridad_del_modelo
```sql

USE BD_DataSalud_Atenciones;
GO

WITH controles AS (
    SELECT 'Hechos sin ubicacion' AS control, COUNT(*) AS problemas
    FROM dbo.Atencion_Diagnostico f
    LEFT JOIN dbo.Ubicacion u ON u.id_ubicacion = f.id_ubicacion
    WHERE u.id_ubicacion IS NULL
    UNION ALL
    SELECT 'Hechos sin genero', COUNT(*)
    FROM dbo.Atencion_Diagnostico f
    LEFT JOIN dbo.Genero g ON g.id_genero = f.id_genero
    WHERE g.id_genero IS NULL
    UNION ALL
    SELECT 'Hechos sin rango de edad', COUNT(*)
    FROM dbo.Atencion_Diagnostico f
    LEFT JOIN dbo.Rango_Edad e ON e.id_rango_edad = f.id_rango_edad
    WHERE e.id_rango_edad IS NULL
    UNION ALL
    SELECT 'Hechos sin diagnostico', COUNT(*)
    FROM dbo.Atencion_Diagnostico f
    LEFT JOIN dbo.Diagnostico d ON d.id_diagnostico = f.id_diagnostico
    WHERE d.id_diagnostico IS NULL
    UNION ALL
    SELECT 'Combinaciones repetidas (misma clave)', COUNT(*)
    FROM (
        SELECT id_ubicacion, id_genero, id_rango_edad, id_diagnostico, anio, nro_mes
        FROM dbo.Atencion_Diagnostico
        GROUP BY id_ubicacion, id_genero, id_rango_edad, id_diagnostico, anio, nro_mes
        HAVING COUNT(*) > 1
    ) x
    UNION ALL
    SELECT 'Meses fuera de 1 a 12', COUNT(*)
    FROM dbo.Atencion_Diagnostico
    WHERE nro_mes NOT BETWEEN 1 AND 12
    UNION ALL
    SELECT 'Cifras negativas', COUNT(*)
    FROM dbo.Atencion_Diagnostico
    WHERE atendidos < 0 OR atenciones < 0
    UNION ALL
    SELECT 'Filas sin lote', COUNT(*)
    FROM dbo.Atencion_Diagnostico
    WHERE lote_id IS NULL
)
SELECT control,
       problemas,
       CASE WHEN problemas = 0 THEN 'OK' ELSE 'REVISAR' END AS estado
FROM controles;
GO
```

### 03_vistas_vs_tabla_de_hechos
```sql

USE BD_DataSalud_Atenciones;
GO

WITH hechos AS (
    SELECT SUM(CAST(atendidos  AS BIGINT)) AS atendidos,
           SUM(CAST(atenciones AS BIGINT)) AS atenciones
    FROM dbo.Atencion_Diagnostico
),
vistas AS (
    SELECT 'vw_total_por_ubicacion_diagnostico' AS objeto,
           SUM(CAST(total_atendidos  AS BIGINT)) AS atendidos,
           SUM(CAST(total_atenciones AS BIGINT)) AS atenciones
    FROM dbo.vw_total_por_ubicacion_diagnostico
    UNION ALL
    SELECT 'vw_evolucion_mensual',
           SUM(CAST(total_atendidos  AS BIGINT)),
           SUM(CAST(total_atenciones AS BIGINT))
    FROM dbo.vw_evolucion_mensual
    UNION ALL
    SELECT 'vw_por_sexo_etapa_diagnostico',
           SUM(CAST(total_atendidos  AS BIGINT)),
           SUM(CAST(total_atenciones AS BIGINT))
    FROM dbo.vw_por_sexo_etapa_diagnostico
)
SELECT v.objeto,
       v.atendidos   AS atendidos_vista,
       h.atendidos   AS atendidos_hechos,
       v.atenciones  AS atenciones_vista,
       h.atenciones  AS atenciones_hechos,
       CASE WHEN v.atendidos = h.atendidos AND v.atenciones = h.atenciones
            THEN 'OK' ELSE 'REVISAR' END AS estado
FROM vistas v
CROSS JOIN hechos h;
GO
```

### 04_warehouse_vs_modelo
```sql
-- Si da REVISAR: falta ejecutar EXEC dbo.usp_cargar_warehouse; despues de la ultima carga.

USE BD_DataSalud_Atenciones;
GO

WITH hechos AS (
    SELECT SUM(CAST(atendidos  AS BIGINT)) AS atendidos,
           SUM(CAST(atenciones AS BIGINT)) AS atenciones
    FROM dbo.Atencion_Diagnostico
),
warehouse AS (
    SELECT 'dw.Resumen_Tiempo_Diagnostico' AS tabla, COUNT(*) AS filas,
           SUM(CAST(total_atendidos  AS BIGINT)) AS atendidos,
           SUM(CAST(total_atenciones AS BIGINT)) AS atenciones
    FROM dw.Resumen_Tiempo_Diagnostico
    UNION ALL
    SELECT 'dw.Resumen_Ubicacion', COUNT(*),
           SUM(CAST(total_atendidos  AS BIGINT)),
           SUM(CAST(total_atenciones AS BIGINT))
    FROM dw.Resumen_Ubicacion
    UNION ALL
    SELECT 'dw.Resumen_Perfil', COUNT(*),
           SUM(CAST(total_atendidos  AS BIGINT)),
           SUM(CAST(total_atenciones AS BIGINT))
    FROM dw.Resumen_Perfil
)
SELECT w.tabla,
       w.filas,
       w.atendidos  AS atendidos_dw,
       h.atendidos  AS atendidos_hechos,
       w.atenciones AS atenciones_dw,
       h.atenciones AS atenciones_hechos,
       CASE WHEN w.atendidos = h.atendidos AND w.atenciones = h.atenciones
            THEN 'OK' ELSE 'REVISAR' END AS estado
FROM warehouse w
CROSS JOIN hechos h;
GO
```

### 05_top_departamentos_y_diagnosticos
```sql
-- preguntas reales y que coincide con lo que se ve en Power BI.

USE BD_DataSalud_Atenciones;
GO

-- (A) Top 10 departamentos por atenciones, con su porcentaje del total
SELECT TOP 10
       departamento,
       SUM(total_atenciones) AS atenciones,
       SUM(total_atendidos)  AS atendidos,
       dbo.fn_promedio_atenciones(SUM(total_atendidos), SUM(total_atenciones)) AS atenciones_por_persona,
       CAST(100.0 * SUM(total_atenciones) / SUM(SUM(total_atenciones)) OVER () AS DECIMAL(5,2)) AS porcentaje_del_total
FROM dbo.vw_total_por_ubicacion_diagnostico
GROUP BY departamento
ORDER BY atenciones DESC;

-- (B) Diagnosticos de mayor a menor
SELECT diagnostico,
       SUM(total_atenciones) AS atenciones,
       SUM(total_atendidos)  AS atendidos,
       dbo.fn_promedio_atenciones(SUM(total_atendidos), SUM(total_atenciones)) AS atenciones_por_persona
FROM dbo.vw_total_por_ubicacion_diagnostico
GROUP BY diagnostico
ORDER BY atenciones DESC;
GO
```

### 06_evolucion_y_perfil
```sql

USE BD_DataSalud_Atenciones;
GO

-- (A) Atenciones por mes y cuanto subieron o bajaron frente al mes anterior
WITH mensual AS (
    SELECT anio, nro_mes, total_atenciones
    FROM dbo.vw_evolucion_mensual
)
SELECT anio,
       nro_mes,
       total_atenciones,
       LAG(total_atenciones) OVER (ORDER BY anio, nro_mes) AS mes_anterior,
       total_atenciones - LAG(total_atenciones) OVER (ORDER BY anio, nro_mes) AS variacion,
       CAST(100.0 * (total_atenciones - LAG(total_atenciones) OVER (ORDER BY anio, nro_mes))
            / NULLIF(LAG(total_atenciones) OVER (ORDER BY anio, nro_mes), 0) AS DECIMAL(8,2)) AS variacion_pct
FROM mensual
ORDER BY anio, nro_mes;

-- (B) Perfil: atenciones por sexo y etapa de vida
SELECT sexo, etapa,
       SUM(total_atendidos)  AS atendidos,
       SUM(total_atenciones) AS atenciones
FROM dbo.vw_por_sexo_etapa_diagnostico
GROUP BY sexo, etapa
ORDER BY sexo, atenciones DESC;
GO
```

