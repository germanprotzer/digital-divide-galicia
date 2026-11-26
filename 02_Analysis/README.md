# Análisis 📊

Esta carpeta documenta el enfoque analítico para comparar el acceso a tecnologías digitales en los hogares de Galicia y España entre 2022 y 2026.

## Preguntas de análisis

- ¿Cuál es la diferencia entre Galicia y España para cada indicador y año?
- ¿La brecha se reduce o aumenta a lo largo del periodo?
- ¿Qué indicadores presentan las mayores y menores diferencias territoriales?
- ¿Cuál es la variación interanual de cada indicador en cada territorio?

## Enfoque de comparación

El conjunto de datos limpio está estructurado con un registro por indicador, año y territorio. La tabla dinámica inicial se organiza de la siguiente manera:

- **Filas:** `Indicador` y, debajo, `Año`.
- **Columnas:** `Territorio`.
- **Valores:** `Valor`.

La tabla dinámica es el punto de partida de la comparación. Se deben desactivar los subtotales y los totales generales que sumen porcentajes de distintos años, ya que esa suma no representa un total con significado analítico.

## Métricas derivadas propuestas

Una vez finalizado el diseño de la tabla dinámica, calcularemos:

- **Brecha en puntos porcentuales:** valor de Galicia − valor de España.
- **Brecha absoluta:** valor absoluto de la diferencia en puntos porcentuales.
- **Variación interanual:** valor del año actual − valor del año anterior, calculado por separado para cada territorio e indicador.

La diferencia entre dos porcentajes debe expresarse en **puntos porcentuales**, no como variación porcentual, salvo que se calcule expresamente una variación relativa.

## Criterios de interpretación

- Comparar datos equivalentes: mismo indicador, año y definición.
- Diferenciar las diferencias en puntos porcentuales de las variaciones porcentuales relativas.
- No atribuir causalidad a partir de comparaciones descriptivas.
- Tener en cuenta la población de referencia y la metodología de la encuesta.
- No interpretar como totales significativos las sumas de porcentajes de varios años.

## Progreso actual

La tabla limpia de 50 registros ya está cargada en Excel y se ha creado una tabla dinámica inicial. Todavía hay que finalizar su configuración y retirar los subtotales y totales generales antes de completar las comparaciones.

Por el momento, este repositorio no presenta conclusiones definitivas. Los resultados se incorporarán una vez que los cálculos estén revisados.
