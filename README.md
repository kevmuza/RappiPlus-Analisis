## RappiPlus: análisis del desempeño comercial y comportamiento de usuarios

# 1. Contexto del negocio

RappiPlus es un servicio de suscripción dentro del ecosistema de Rappi, diseñado para aumentar la frecuencia de compra y el valor generado por usuario. Para evaluar su desempeño, es necesario comprender el comportamiento de las ventas, la rentabilidad del negocio y el recorrido de los usuarios durante el proceso de compra.

Este proyecto analiza información de pedidos, catálogo de productos, inversión en marketing y actividad de usuarios para identificar patrones de comportamiento y oportunidades de mejora.

# 2. Problema y objetivo del análisis

**El análisis busca responder tres preguntas principales:**

**Desempeño comercial:** ¿Cómo se comportan los ingresos, las ventas y las unidades comercializadas?

**Rentabilidad:** ¿Cuál es la relación entre ingresos, costos e inversión en marketing?

**Experiencia de compra y retención:** ¿En qué etapas del proceso de compra se pierden usuarios y cuántos regresan después de registrarse?

El objetivo es transformar los datos disponibles en indicadores, hallazgos y recomendaciones que puedan apoyar la toma de decisiones del negocio.

# 3. Mi contribución

Desarrollé el análisis utilizando Python, SQL y Power BI. Mi trabajo incluyó:

- Exploración y validación de los conjuntos de datos.

- Limpieza y transformación de información para su posterior análisis.

- Cálculo de indicadores comerciales y de comportamiento.

- Consultas SQL para analizar el funnel de conversión y la retención por cohortes.

- Aplicación de una prueba estadística para evaluar cambios en la conversión del checkout.

- Construcción de un dashboard interactivo en Power BI para presentar indicadores y facilitar la exploración de resultados.

# 4. Metodología y herramientas

**Python — Preparación y análisis de datos**

Utilicé Pandas para explorar, validar, limpiar y transformar los datos de pedidos, catálogo y marketing. También revisé valores nulos, inconsistencias, registros negativos y valores atípicos.

**SQL — Análisis del comportamiento de usuarios**

Utilicé consultas SQL, CTE y agregaciones para analizar las etapas del funnel de conversión y calcular la retención semanal de usuarios agrupados por mes de registro.

**Estadística — Evaluación de experimentos**

Apliqué una prueba Z para dos proporciones independientes con un nivel de significancia del 5 %, con el propósito de evaluar si una modificación en la interfaz del checkout produjo un cambio estadísticamente significativo en la conversión.

**Power BI — Visualización y comunicación**

Construí un dashboard con indicadores generales, tendencias de ingresos y rentabilidad, desempeño de productos y categorías, análisis por país y detalle de pedidos.

# 5. Principales resultados del análisis

**Desempeño comercial**

En el conjunto de pedidos procesado se obtuvo:

Ingresos registrados: **$9.646.814,24.**

Ticket promedio por pedido: **$387,33.**

Promedio de productos por pedido: **1,51.**

Inversión en marketing registrada: **$2.871.843,53.**

Estos indicadores permiten describir el comportamiento comercial de los pedidos y dimensionar la inversión en marketing.

Nota: el cálculo de costos y utilidad debe validarse antes de publicar una conclusión sobre rentabilidad.

**Funnel de conversión**

El análisis identificó los siguientes usuarios únicos por evento:

First visit: 7.796.

Add to cart: 7.634.

Select item: 7.582.

Begin checkout: 7.208.

Add payment info: 6.250.

Purchase: 6.240.

La consulta calculó una diferencia del 13,29 % entre los usuarios registrados en begin_checkout y add_payment_info, la mayor caída porcentual entre las etapas comparadas.

Este resultado señala una oportunidad para investigar posibles fricciones durante el proceso de checkout y la introducción de la información de pago.

**Retención por cohortes**

Se agruparon los usuarios según su mes de registro y se calculó su actividad durante las semanas posteriores.

En las cinco cohortes analizadas, la retención semanal se ubicó aproximadamente entre el 40 % y el 44 %.

Este análisis permite comparar el comportamiento de las cohortes y observar cómo evoluciona la actividad de los usuarios después de su registro.

**Experimento de checkout**

Se compararon las tasas de conversión de los grupos de control y tratamiento:

Control: **15,69 %.**

Tratamiento: **16,29 %.**

Estadístico Z: **-0,8133.**

Valor p: **0,416059.**

Nivel de significancia: **0,05.**

Aunque el grupo de tratamiento presentó una conversión ligeramente superior, la diferencia no fue estadísticamente significativa. Por tanto, no se encontró evidencia suficiente para concluir que el cambio de interfaz mejorara la conversión.

# 6. Entregables

El proyecto incluye dos entregables principales:

**Notebook de análisis:** contiene la preparación de datos en Python, consultas SQL, análisis del funnel, retención por cohortes y prueba estadística.

**Dashboard de Power BI:** presenta indicadores comerciales y permite explorar el desempeño por periodo, producto, categoría, país y otros filtros disponibles.

# 7. Conclusiones y oportunidades de mejora

El análisis permitió abordar diferentes dimensiones del desempeño comercial y del comportamiento de los usuarios. Entre las oportunidades identificadas se encuentran investigar la pérdida de usuarios durante el checkout, monitorear la retención de las cohortes y continuar evaluando cambios en la experiencia de compra mediante experimentos controlados.

Los resultados deben interpretarse considerando el alcance y las limitaciones de los datos disponibles. En particular, para determinar si RappiPlus aumenta la frecuencia de compra sería necesario realizar una comparación directa y válida entre usuarios suscritos y no suscritos.

El proyecto demuestra la aplicación de herramientas de análisis de datos para preparar información, construir indicadores, evaluar hipótesis y comunicar resultados mediante visualizaciones.
