# Precios de la vivienda en España: ciclos, zonas y reacción a crisis

Análisis completo, en un notebook de Python (Google Colab), de cómo ha subido y bajado el precio de la vivienda en España entre 2007 y 2026, en qué se diferencian unas zonas de otras y cómo reacciona el mercado ante crisis, leyes duras y buenas noticias.

## Preguntas que responde
1. ¿Cuándo sube y cuándo baja el precio? (ciclos)
2. ¿Qué zonas se parecen y cuáles se separan?
3. ¿Ha crecido el precio más que la renta?
4. ¿Qué acompaña al precio: población, compraventas, hipotecas, alquiler?
5. ¿Cómo reacciona cada aspecto del mercado ante crisis, leyes duras y buenas noticias?

## Datos
- **Oficiales:** INE (índice de precios IPV, IPC, renta, población, compraventas, hipotecas) y Ministerio de Vivienda (alquiler por municipio, valor tasado por provincia). Cubren 2007-2026.
- **Kaggle (no oficiales):** panel trimestral por comunidad (edad, inmigración, costes de materiales y energía), edades y precio anual con mapas. Llegan a 2022-2023. Se validan contra los oficiales: los costes son series nacionales y el precio difiere hasta un 33 % del valor tasado, así que no se usan para medir subidas.

## Métodos
Índices rebasados, euros reales (deflactados con el IPC), ciclos (pico, valle, recuperación), clustering de comunidades, correlaciones, regresión con efectos fijos, panel balanceado de alquiler, validación temporal de predicciones, desfases (qué va antes) y **estudio de eventos** de 13 hechos (Lehman, rescate bancario, Covid, Ucrania, subida de tipos, Ley de Vivienda, golden visa, Irán, etc.) con diferencia en diferencias para el tope al alquiler catalán.

## Conclusiones
- **Ciclo:** pico en 2007-08, caída del 37 % hasta 2014 y recuperación desde 2015. En 2026T3 el índice está un **35 % por encima del máximo** y sube un 12 % al año. 18 de 19 comunidades ya superan su máximo; solo Navarra no.
- **Dos velocidades:** Baleares, Madrid, Cataluña y la costa se separan del interior. La dispersión entre provincias está en máximos y Madrid cuesta 4,8 veces más por m² que Ciudad Real.
- **Accesibilidad:** desde 2015 el precio sube más que la renta (+42 % frente a +18 % en euros reales). Comprar 80 m² cuesta 10,9 años de renta por persona (15,4 en 2008), pero en Baleares, Madrid y Cataluña ha empeorado desde 2015.
- **Mercado:** las compraventas cayeron un 60 % (el precio, un 35 %) y las hipotecas un 85 %. En 2026 las ventas bajan un 5,7 % mientras el precio sigue subiendo. El alquiler sube menos que la compra.
- **Factores:** la renta no explica el precio en ninguna versión del modelo; población e hipotecas lo acompañan de forma débil. La inmigración llega unos 2 años después de la subida del precio. **No se pueden afirmar causas.**
- **Crisis y leyes:** el **volumen reacciona antes y más que el precio**. Tras malas noticias y leyes duras caen las ventas y el precio aguanta o sigue subiendo; solo la crisis bancaria de 2008 lo bajó de forma clara. El fin del estado de alarma fue el mayor impulso. Baleares, Madrid y Cataluña ganan más con las buenas noticias, y la reacción de cada comunidad no se repite de un shock a otro.
- **Tope al alquiler catalán:** no se ve una bajada del alquiler en estos datos.

## Límites
Un solo ciclo y pocas comunidades; estudio de eventos descriptivo, no causal (eventos solapados, tendencia previa tosca); la tasación no es el precio de venta; la renta es por persona; los datos de Kaggle acaban en 2022; Irán (2026) tiene solo unos 3 trimestres de datos.

## Cómo ejecutarlo
1. Sube el notebook `analisis_vivienda_espana_final.ipynb` y los CSV a una carpeta de Google Drive.
2. Ajusta `DATA_DIR` en la primera celda a esa carpeta.
3. Ejecuta todas las celdas (≈ 1 minuto).

Dependencias: pandas, numpy, matplotlib, scipy, statsmodels, scikit-learn, geopandas y shapely (para los mapas).
