---
title: "Cálculo de emisiones de vehículos y validación de resultados de ensayo"
seoTitle: "Software de cálculo de emisiones y evaluación RDE | Sensical"
description: "Evaluación de emisiones reglamentarias y en conducción real (RDE): análisis normativo, control de datos, correcciones e informes, en un add-in de UniPlot."
draft: false
featured: true
weight: 7
translationKey: emissioncomputation
heroHeading: "Cálculo de emisiones"
heroSubHeading: "Resultados de emisiones validados, basados en la legislación"
client: "ENORISE (add-in de UniPlot)"
year: "2020–2026"
services:
- iotdataworkflows
- engineeringproductmanagement
- environmentaldatacollection
related_projects:
- uniplot
labels:
- "Emisiones"
- "Legislación"
- "Datos de sensores"
image: "/images/projects/emission-computation/rde-trip-es.png"
# The cover is a plot on white: keep the plain black banner
heroImage: false
---

Los vehículos y los motores deben demostrar que sus emisiones se mantienen dentro de los límites legales, en el banco de ensayo y en carretera. El resultado depende de analizadores de gases, caudalímetros y otros sensores, y de una larga cadena de cálculos que los requisitos reglamentarios definen al detalle. Hemos diseñado un add-in para [UniPlot](/es/proyectos/uniplot/), cuyo desarrollo de producto dirigimos, que convierte esta cadena de análisis en un flujo de evaluación repetible: {{< accent >}}del texto legislativo a datos verificados, emisiones corregidas y el informe oficial{{< /accent >}}.

{{< carousel fit="contain" ratio="4/3" label="Cálculo de emisiones" >}}
![Tres gráficos apilados de un trayecto de emisiones en conducción real: la velocidad del vehículo en las fases urbana, rural y de autopista, el caudal de emisión de NOx y el NOx por kilómetro, que acaba por debajo de una línea discontinua que marca el límite](/images/projects/emission-computation/rde-trip-es.png "Un trayecto de emisiones en conducción real: velocidad, caudal de emisión de NOx y NOx por kilómetro frente a un límite. Datos sintéticos.")
![Diagrama de la cadena de cálculo: señales de sensores, alineación temporal, control de datos, correcciones, emisiones instantáneas, validez del trayecto, evaluación e informe, con las reglas de la legislación alimentando cada paso](/images/projects/emission-computation/computation-chain-es.svg "La cadena de cálculo. Las reglas de la legislación alimentan cada paso.")
{{< /carousel >}}

## El reto

Las normativas de emisiones de vehículos son procedimientos complejos y en constante evolución, y su complejidad varía según el mercado. Las normas europeas de emisiones en conducción real (RDE), su evolución hacia Euro 7, los procedimientos de la EPA estadounidense y la normativa china definen cada una qué parámetros de emisiones deben medirse, cómo deben alinearse y corregirse, cómo se valida un ensayo y cómo se determinan los indicadores y las métricas finales. Los equipos de ensayo suelen implementar estas reglas en hojas de cálculo, un tipo de ensayo tras otro. {{<accent>}}Sin embargo, el resultado tiene que ser trazable, repetible y fácil de adaptar a los cambios normativos.{{</accent>}}

## Análisis de la legislación

Antes de cualquier implementación técnica, hay que entender la normativa como una especificación. Para cada normativa y cada modificación, definimos:

+ **Pasos de cálculo**: magnitudes, unidades de medida y procedimiento de cálculo.
+ **Controles de datos**: condiciones de validación de cada medición de ensayo o trayecto RDE, y sus limitaciones.
+ **Variabilidad y diferencias regionales**: en qué se diferencian las regiones, los tipos de vehículo y las versiones de una misma normativa, para que una sola evaluación pueda adaptarse a todas ellas.
+ **Casos de prueba**: casos que los desarrolladores pueden implementar y los ingenieros pueden contrastar con la normativa.

## El add-in de UniPlot

El add-in Emission Computation de UniPlot sigue la cadena que describen las normativas:

+ **Datos de sensores**: concentraciones de gases medidas por los analizadores, caudal de escape, datos del vehículo y del motor, posición y condiciones ambientales, cada uno con su propia frecuencia de muestreo y su propio retardo.
+ **Alineación temporal**: los datos de los sensores y las señales en bruto se sincronizan para evitar resultados espurios.
+ **Control de datos**: comprobaciones de deriva y de plausibilidad de los analizadores, datos que faltan y condiciones de trayecto que fija la normativa.
+ **Correcciones**: conversión de concentraciones en base seca a base húmeda, y otras correcciones reglamentarias.
+ **Emisiones instantáneas y totales**: caudales másicos de emisión por contaminante y, después, resultados por trayecto y por fase (urbana, rural, autopista), según el método de evaluación que fija cada normativa.
+ **Informes**: resultados del ensayo, comprobaciones de validez y gráficos de los datos.

## Decisiones técnicas

+ **Reglas como datos.** Los parámetros reglamentarios (límites, fronteras entre fases, condiciones) se guardan en tablas editables, de modo que una nueva modificación es sobre todo un cambio de datos, verificado con casos de prueba, lo que evita versiones de software innecesarias.
+ **Trazabilidad.** Cada canal intermedio está disponible en UniPlot, lo que permite a los ingenieros ver exactamente de dónde sale un resultado y compararlo con otras herramientas.
+ **Un solo proceso para varias normativas.** La cadena de procesamiento es común y las diferencias regionales quedan aisladas, lo que limita el impacto de las próximas actualizaciones para Euro 7, la EPA o China.

## Relevancia para el desarrollo de sensores

La evaluación de emisiones de vehículos se basa en el procesamiento de datos de sensores con reglas estrictas: retardos, deriva, unidades, muestras que faltan y correcciones deciden si un resultado es fiable, y un resultado no válido puede costar miles de euros. Aplicamos el mismo rigor a nuestro servicio de [integración de sensores ambientales](/es/servicios/integracion-sensores-ambientales/).

## Contacto

Para hablar de una evaluación de emisiones, de una normativa que implementar o de una cadena de medida que verificar, escríbenos a [info@sensical.es](mailto:info@sensical.es).
