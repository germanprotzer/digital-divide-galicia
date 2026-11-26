# Brecha digital en Galicia: comparación con España (2022–2026) 📶

Proyecto de Excel y Power Query para analizar el acceso de los hogares a distintas tecnologías digitales en Galicia y compararlo con el conjunto de España.

## Descripción del proyecto

Este proyecto estudia cinco indicadores de equipamiento tecnológico de los hogares en Galicia y España durante el periodo 2022–2026. El objetivo es preparar un conjunto de datos fiable y trazable, y utilizarlo para comparar la evolución de Galicia respecto al contexto nacional.

Forma parte de un portfolio práctico centrado en Excel, preparación de datos, análisis de negocio y fundamentos de Business Intelligence.

## Preguntas que queremos responder

- ¿Cómo se compara Galicia con España en los indicadores seleccionados?
- ¿La diferencia entre Galicia y España se reduce, aumenta o se mantiene?
- ¿En qué tecnologías se observan las mayores diferencias?
- ¿Cómo han evolucionado los indicadores entre 2022 y 2026?

Estas son preguntas de análisis, no conclusiones. Los resultados se incorporarán cuando los cálculos y las comparaciones estén terminados y validados.

## Datos y fuente

**Fuente:** Instituto Galego de Estatística (IGE), tabla **T4780 – Equipamiento tecnológico de los hogares**, basada en la encuesta sobre equipamiento y uso de tecnologías de información y comunicación en los hogares del Instituto Nacional de Estadística (INE).

- **Ámbito geográfico:** Galicia y España.
- **Periodo:** 2022–2026.
- **Indicadores:** 5.
- **Registros analíticos esperados:** 50 (5 indicadores × 5 años × 2 territorios).

Los cinco indicadores son:
1. Viviendas con algún tipo de ordenador.
2. Viviendas con acceso a Internet.
3. Viviendas con conexión de banda ancha.
4. Viviendas con teléfono fijo.
5. Viviendas con teléfono móvil.

**Nota metodológica importante:** los porcentajes publicados se refieren a viviendas en las que reside al menos una persona de entre 15 y 74 años. Esta población de referencia debe tenerse en cuenta al interpretar los resultados.

Los datos originales se conservan separados de la tabla transformada para el análisis. No se incorporan cifras sintéticas de ventas, cuotas de mercado ni otros datos empresariales inventados.

## Herramientas y técnicas

- Microsoft Excel.
- Power Query.
- Limpieza y transformación de datos.
- Anulación de dinamización de columnas (transformación de formato ancho a formato largo).
- Asignación de tipos de datos y controles de calidad.
- Tablas dinámicas.
- Análisis comparativo y diseño de dashboard (pendiente).

## Estructura del libro de Excel

El archivo de trabajo se organiza en cuatro hojas:

| Hoja | Finalidad |
|---|---|
| `Raw_Data` | Datos originales de la fuente, conservados sin modificar |
| `Clean_Data` | Tabla analítica limpia creada con Power Query |
| `Analysis` | Tabla dinámica y cálculos comparativos |
| `Dashboard` | Visualización final (pendiente) |

La tabla limpia se llama `tbl_BrechaDigital` y utiliza los campos `Indicador`, `Año`, `Territorio` y `Valor`.

Los valores se almacenan en la escala porcentual original (0–100). No deben convertirse directamente al formato de porcentaje de Excel, ya que, por ejemplo, un valor de 84,5 se mostraría incorrectamente como 8450 %.

## Estructura del repositorio

- `01_Data/` — fuente, alcance, definiciones y notas sobre la preparación de los datos.
- `02_Analysis/` — preguntas analíticas, metodología de comparación y resultados.
- `03_Dashboard/` — planificación del dashboard y criterios de visualización.

## Estado actual del proyecto

- [x] Datos de la fuente importados en Excel.
- [x] Datos originales conservados en la hoja `Raw_Data`.
- [x] Transformación de datos completada en Power Query.
- [x] Tabla limpia creada con 50 registros y tipos de datos revisados.
- [x] Tabla dinámica inicial creada en `Analysis`.
- [ ] Finalizar el diseño de la tabla dinámica y eliminar subtotales y totales generales que puedan inducir a error.
- [ ] Calcular e interpretar las diferencias entre Galicia y España y las variaciones interanuales.
- [ ] Construir y revisar el dashboard.
- [ ] Documentar las conclusiones y limitaciones finales.

Este estado refleja el trabajo realizado hasta el momento. El análisis comparativo y el dashboard todavía no están terminados.

## Calidad y transparencia de los datos

- Conservar los datos originales de la fuente sin modificarlos.
- Documentar la fuente, el periodo, el ámbito geográfico, las definiciones y las notas metodológicas relevantes.
- Diferenciar los datos publicados de los cálculos derivados durante el análisis.
- No interpretar la suma de porcentajes de distintos años como un total con significado analítico.
- Documentar las limitaciones antes de extraer conclusiones.

## Autor

**German Protzer**  
Análisis de Datos | Excel | Power Query | Power BI
