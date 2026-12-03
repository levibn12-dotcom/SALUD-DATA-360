# 09_GESTION_PROYECTO

Cómo se organizó, repartió y controló el proyecto **DataSalud: atenciones de salud mental del Minsa, 2017**, que lleva los datos desde Excel hasta un modelo en estrella en SQL Server y un tablero en Power BI.

> Completar los campos entre corchetes `[ ]` con los datos reales del equipo antes de entregar.

## 1. Objetivo

Construir una base de datos que reciba los archivos de atenciones del Minsa, limpie y valide los datos, los guarde en un modelo en estrella y los deje listos para analizar en Power BI, con seguridad, auditoría, índice y respaldo.

**Alcance**

- Dos fuentes: `Mamis_Minsa.xlsx` (106 filas, violencia y maltrato) y `Atendidos_Minsa.xlsx` (52 611 filas, salud mental en general).
- Una base en SQL Server con 5 tablas del modelo, tablas de apoyo (origen, cuarentena, auditoría y log del ETL) y 3 tablas resumen en el esquema `dw`.
- Un tablero en Power BI conectado al modelo.
- Pruebas con evidencias y un respaldo `.bak` para restaurar la base.

**Fuera de alcance:** datos posteriores a 2017 y análisis predictivo.

## 2. Equipo y responsabilidades

| Integrante | Rol | Parte de la exposición | Entregables |
|---|---|---|---|
| [Nombre 1] | Expositor 1: datos y modelo | Diapositivas 2 a 4 | `02_DATOS_FUENTE`, diseño de las 5 tablas |
| [Nombre 2] | Expositor 2: calidad y programación | Diapositivas 5 a 8 | Cuarentena, auditoría, funciones y triggers |
| [Nombre 3] | Expositor 3: carga, análisis y operación | Diapositivas 9 a 11 | ETL, vistas, warehouse, seguridad, índice y respaldo |
| [Nombre 4] | Expositor 4: Power BI y cierre | Diapositivas 12 a 15 | `06_POWER_BI`, hallazgos y conclusiones |

## 3. Cronograma de hitos

| Hito | Descripción | Fecha prevista | Fecha real | Estado |
|---|---|---|---|---|
| H1 | Análisis de los Excel y definición de las columnas | [AAAA-MM-DD] | | Terminado |
| H2 | Modelo en estrella: tablas, llaves y restricciones | [AAAA-MM-DD] | | Terminado |
| H3 | Carga: tabla origen, `BULK INSERT`, ETL y cuarentena | [AAAA-MM-DD] | | Terminado |
| H4 | Funciones, vistas, triggers y auditoría | [AAAA-MM-DD] | | Terminado |
| H5 | Warehouse: 3 tablas resumen en el esquema `dw` | [AAAA-MM-DD] | | Terminado |
| H6 | Seguridad, índice y respaldos | [AAAA-MM-DD] | | Terminado |
| H7 | Power BI: modelo, medidas y visuales | [AAAA-MM-DD] | | [Estado] |
| H8 | Pruebas y evidencias (`08_TESTING_EVIDENCIAS`) | [AAAA-MM-DD] | | [Estado] |
| H9 | Big Data con PySpark (`07_BIG_DATA_SPARK`) | [AAAA-MM-DD] | | [Estado] |
| H10 | Documentación, ensayo y exposición final | [AAAA-MM-DD] | | [Estado] |

## 4. Fases de trabajo

```
Datos fuente -> Modelo -> Carga y ETL -> Warehouse -> Power BI -> Pruebas -> Exposición
   (H1)         (H2)       (H3, H4)       (H5)         (H7)        (H8)       (H10)
                                 Seguridad, índice, respaldo (H6)
                                         Big Data (H9)
```

El trabajo fue **incremental**: cada fase dejó algo que ya se podía ejecutar y probar antes de pasar a la siguiente.

## 5. Estado por carpeta del repositorio

| Carpeta | Contenido | Estado |
|---|---|---|
| `01_DOCUMENTACION` | Informe y presentación | [ ] |
| `02_DATOS_FUENTE` | Excel y CSV de origen | [ ] |
| `03_SQL_SERVER` | Scripts, `.bak` y README por parte | [x] |
| `04_NOSQL_MONGODB` | Importación y consultas en MongoDB | [ ] |
| `05_DATA_WAREHOUSE_ETL` | ETL, tablas `dw` y consultas de informe | [x] |
| `06_POWER_BI` | `.pbix`, capturas y README | [ ] |
| `07_BIG_DATA_SPARK` | Procesamiento con PySpark | [ ] |
| `08_TESTING_EVIDENCIAS` | 6 pruebas SQL y capturas | [ ] |
| `09_GESTION_PROYECTO` | Este documento | [x] |

Marcar `[x]` cuando cada carpeta esté completa.

## 6. Decisiones técnicas

| Decisión | Motivo |
|---|---|
| Tabla origen con todas las columnas en texto | La carga nunca falla por datos sucios; la limpieza se hace después con `TRY_CAST` |
| Tabla de cuarentena en lugar de borrar filas | Ninguna fila se pierde en silencio y permite cuadrar: origen = cargado + cuarentena |
| Modelo en estrella (1 tabla de hechos y 4 catálogos) | Cada valor se guarda una sola vez y Power BI filtra más fácil |
| Clave de fila: año + mes + ubicación + sexo + etapa + diagnóstico | Define qué es un duplicado; los repetidos van a cuarentena |
| Un archivo por lote (`LOTE_REAL_01`, `LOTE_REAL_02`) | Cada carga se puede rastrear y cuadrar por separado |
| 3 tablas resumen en el esquema `dw` | Power BI lee tablas pequeñas y ya agrupadas |
| Promedio de atenciones calculado en medidas, no promediando la columna de cada fila | Promediar promedios da un resultado incorrecto |
| `.bak` comprimido como entrega | Pesa unos 5 MB y trae estructura y datos |

## 7. Riesgos y cómo se resolvieron

| Riesgo | Qué pasó o qué podía pasar | Solución |
|---|---|---|
| Permisos de carpeta | SQL Server no podía leer el CSV ni escribir el respaldo | Usar la carpeta `Backup` del propio SQL Server, que ya tiene permisos |
| Versión de SQL Server | Un `.bak` solo se restaura en la misma versión o en una más nueva | Indicar en el README que se creó en SQL Server 2025 |
| Datos duplicados | Volver a cargar el mismo lote duplicaría las cifras | Restricción `UNIQUE`, cuarentena y cuadre de sumas en el ETL |
| Doble conteo de personas | Sumar `atendidos` entre meses puede contar dos veces a la misma persona | Documentarlo como limitación de los datos |
| Límite de GitHub | Los archivos de más de 100 MB no se suben | El `.bak` comprimido pesa menos; si creciera, usar *Releases* |
| Rutas distintas en cada computadora | Los scripts traen rutas de ejemplo | Cambiar `C:\Public\` y `C:\DATOS\` según el equipo |

## 8. Control de versiones

- Repositorio en GitHub con una carpeta por componente, numeradas del 01 al 09.
- Cada carpeta tiene su `README.md` y los scripts numerados en el orden en que se ejecutan.
- Mensajes de commit cortos que indican la carpeta y el cambio, por ejemplo `05: agrega consultas de informe del warehouse`.
- Cada integrante trabaja en su carpeta para evitar conflictos al subir cambios.

## 9. Herramientas

| Uso | Herramienta |
|---|---|
| Base de datos | SQL Server 2025 y SSMS (T-SQL) |
| Datos de origen | Excel y CSV en UTF-8 |
| Visualización | Power BI Desktop |
| NoSQL | MongoDB |
| Big Data | PySpark |
| Versionado | Git y GitHub |
| Comunicación del equipo | [WhatsApp / Teams / Discord] |

## 10. Lecciones aprendidas

- Cargar todo como texto y validar después evita que una sola fila mala detenga toda la carga.
- Registrar cada paso del ETL en un log permite explicar cualquier cifra.
- Probar la restauración del respaldo es lo que demuestra que el respaldo sirve.
- Dividir los scripts en archivos numerados hace el proyecto más fácil de ejecutar y de exponer.
