# Datos y preparación 📂

Esta carpeta documenta el conjunto de datos y las decisiones de preparación del proyecto **Brecha digital en Galicia**.

## Fuente de los datos

- **Organismo publicador:** Instituto Galego de Estatística (IGE).
- **Tabla:** T4780 – Equipamiento tecnológico de los hogares.
- **Operación estadística de referencia:** encuesta sobre equipamiento y uso de tecnologías de información y comunicación en los hogares del Instituto Nacional de Estadística (INE).
- **Territorios:** Galicia y España.
- **Periodo:** 2022–2026.

La fuente publica porcentajes de hogares para cinco indicadores de acceso y equipamiento tecnológico. La metodología publicada toma como referencia los hogares en los que reside al menos una persona de entre 15 y 74 años.

## Indicadores

1. Viviendas con algún tipo de ordenador.
2. Viviendas con acceso a Internet.
3. Viviendas con conexión de banda ancha.
4. Viviendas con teléfono fijo.
5. Viviendas con teléfono móvil.

## Modelo de datos

La tabla limpia utiliza un formato largo:

| Campo | Descripción | Tipo de dato |
|---|---|---|
| `Indicador` | Indicador de acceso o equipamiento tecnológico | Texto |
| `Año` | Año de referencia | Número entero |
| `Territorio` | España o Galicia | Texto |
| `Valor` | Porcentaje publicado en escala 0–100 | Número decimal |

El nivel de detalle esperado es un registro por cada combinación de **indicador × año × territorio**. Con cinco indicadores, cinco años y dos territorios, la tabla contiene 50 registros.

## Proceso de trabajo en Excel y Power Query

1. Conservar los datos descargados de la fuente en la hoja `Raw_Data`.
2. Retirar de la consulta las filas iniciales y finales que no forman parte de los datos.
3. Estandarizar los nombres de los indicadores y de las columnas.
4. Anular la dinamización de las columnas de año y territorio para obtener una tabla en formato largo.
5. Dividir el atributo original en los campos `Año` y `Territorio`.
6. Asignar los tipos de datos adecuados.
7. Validar el número de filas, los territorios, los años, los valores vacíos y los errores.
8. Cargar el resultado en `Clean_Data` como la tabla `tbl_BrechaDigital`.

## Nota importante sobre los valores

El campo `Valor` contiene porcentajes en una escala de 0 a 100 (por ejemplo, 95,4 significa 95,4 %). No se debe aplicar directamente el formato de porcentaje de Excel a estos valores, porque se mostrarían incorrectamente. Si se necesita un campo numérico con formato porcentual real, habrá que dividir el valor entre 100 en una columna derivada y documentar esa transformación.

## Archivos

El libro de Excel de trabajo lo mantiene el autor y se añadirá manualmente a este repositorio. Este README no sustituye ni contiene una copia del conjunto de datos original. Antes de reutilizar los datos, consulta la publicación del IGE/INE y sus notas metodológicas vigentes.
