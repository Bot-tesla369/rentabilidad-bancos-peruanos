# Rentabilidad de los bancos peruanos

**Pregunta:** ¿cómo evolucionó la utilidad de los principales bancos del Perú desde 2010, quién explica los cambios y qué papel juega la eficiencia?

## Resultado

De enero a septiembre de 2026 los bancos ganaron **S/ 12 376 millones**, **77 % más que en 2019** (soles corrientes, sin ajustar por inflación). En 2020, por la pandemia, la utilidad cayó 67 %; desde 2021 se recuperó.

- **El BCP** (*Crédito* en las series) explica el 43 % de la caída de 2020 y el 58 % del aumento entre 2019 y 2026. Le sigue BBVA (*Continental*), con 18 %.
- **Los cuatro mayores bancos** generan el 84 % de la utilidad (89 % en 2010).
- **Eficiencia:** los bancos que gastan menos por cada sol de ingreso suelen ganar más por su tamaño (correlación de rangos negativa en los 17 años, mediana −0,48). Es una asociación, no una prueba de causa.

## Gráficos

**Utilidad del sistema, de enero a septiembre de cada año.** Sube hasta 2019, cae en 2020 y desde 2025 supera cualquier año anterior.

![Utilidad del sistema](reports/figures/01_utilidad_sistema.png)

**Los cuatro mayores bancos.** El BCP se separa del resto desde 2019; Interbank y Scotiabank van parejos.

![Bancos principales](reports/figures/02_bancos_principales.png)

**Utilidad por punto de participación en los créditos.** Compara bancos de distinto tamaño: el BCP lidera con S/ 166 millones por punto; MiBanco y Santander siguen.

![Utilidad por participación](reports/figures/03_utilidad_por_participacion.png)

**Eficiencia y utilidad por tamaño.** Bajo cero, los bancos más eficientes ganan más por su tamaño. Así ocurre todos los años, aunque en 2015, 2016 y 2019 casi no se nota.

![Eficiencia y utilidad](reports/figures/04_eficiencia_y_utilidad.png)

## Datos y método

- **Fuente:** [BCRPData, indicadores de las empresas bancarias](https://estadisticas.bcrp.gob.pe/estadisticas/series/mensuales/indicadores-de-las-empresas-bancarias): utilidad acumulada, eficiencia (gastos operativos / margen financiero e ingresos por servicios) y participación en las colocaciones de 15 bancos, mensual de 2010-01 a 2026-09. Consulta del 5 de diciembre de 2026. Los originales están en `data/raw/`.
- **Método:** notebook de 5 pasos, [01_rentabilidad_bancaria.ipynb](notebooks/01_rentabilidad_bancaria.ipynb): descarga, limpieza y controles, exploración con SQL, aporte de cada banco al cambio y correlación de rangos (Spearman). Como la utilidad es acumulada en el año, siempre se compara el mismo tramo, enero a septiembre.
- **Reproducir:** instala con `dnf` `python3-ipykernel`, `python3-matplotlib` y `python3-pandas` ([versiones](requirements.txt)), abre el notebook en Visual Studio Code y ejecuta las celdas en orden.

## Límites

- No hay ROA ni ROE por banco: el BCRP no los publica por banco cada mes. La rentabilidad se mide en soles y por punto de participación.
- Soles corrientes, sin descontar la inflación.
- La eficiencia se toma como la publica el BCRP; no se confirmó si es mensual o acumulada del año.
- La correlación usa entre 8 y 11 bancos por año.
- Los 15 bancos suman entre 96,5 % y 100,6 % de la utilidad del sistema; superar 100 % es una inconsistencia de la fuente.
- No se usaron los cuadros de la SBS (B-2201, B-2401), porque su página bloquea la descarga por código.

**Para profundizar:** añadir ROA y ROE desde la SBS (descarga manual) y explicar la utilidad con partidas contables (margen, provisiones, gastos). [Plan inicial](PLAN_DE_INVESTIGACION.md).

## Autores y uso de IA

- **Daniel Romero:** dirigió el proyecto y revisó el resultado.
- **Claude** (asistente de IA de Anthropic, con Claude Code), coautor: propuso el método, escribió el código y los textos, y verificó los controles. También figura en [codemeta.json](codemeta.json).
