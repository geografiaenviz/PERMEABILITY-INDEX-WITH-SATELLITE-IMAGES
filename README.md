# PERMEABILITY-INDEX-WITH-SATELLITE-IMAGES
This index allows us to infer how permeable or not a soil is, an approximate way for urban planning and aquifer recharge work.

Índice de Impermeabilidad Espectral (IIE) – Cuenca Querétaro

Este proyecto calcula un Índice de Impermeabilidad Espectral (IIE) para la cuenca de Querétaro utilizando imágenes satelitales Sentinel-2. El índice permite inferir la capacidad de infiltración del suelo, es decir, qué tan permeable o impermeable es un área, lo cual es útil para planeación urbana, gestión de aguas pluviales y recarga de acuíferos.

Descripción del cálculo

Selección de imágenes:
Se filtran imágenes Sentinel-2 para la cuenca, considerando un rango de fechas específico y baja cobertura de nubes.

Cálculo de índices base:

NDVI (Normalized Difference Vegetation Index): identifica la vegetación.

NDBI (Normalized Difference Built-up Index): identifica áreas urbanizadas o construidas.

Cálculo del Índice de Impermeabilidad Espectral (IIE):
Se obtiene restando NDVI a NDBI, generando un índice donde:

Valores positivos altos → áreas más impermeables (urbanas, construidas)

Valores negativos → áreas más permeables (vegetación, suelos naturales)

Visualización:
Se representan los valores del IIE en una paleta de colores para identificar zonas impermeables e infiltrables dentro de la cuenca.

Exportación de resultados:
El índice generado se exporta como imagen georreferenciada para su análisis en SIG o herramientas de planeación urbana.

Aplicaciones

Planeación urbana: identificar zonas aptas para construcción evitando áreas con alta impermeabilidad.

Recarga de acuíferos: localizar áreas donde el agua puede infiltrarse y alimentar el subsuelo.

Gestión de riesgos hidrológicos: planificar infraestructura de drenaje y mitigación de inundaciones.
