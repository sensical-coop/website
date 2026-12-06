---
title: 'Flujos de datos de sensores e IoT'
seoTitle: "Flujos de datos IoT: datos y resultados de calidad | Sensical"
description: "De las lecturas en bruto de los sensores a resultados fiables: controles de calidad, calibración, procesamiento e informes en flujos automatizados."
draft: false
featured: true
weight: 6
heroHeading: 'Flujos de datos de sensores e IoT'
heroSubHeading: ''
section_title: 'Servicios'
translationKey: iotdataworkflows
labels:
- "Datos IoT"
- "Calidad de datos"
- "Automatización"
related_pages:
- integracion-sensores-ambientales
- integracion-software-datos
- co-creacion
---

Los sensores y los dispositivos conectados producen datos constantemente: estaciones de calidad del aire, sondas de suelo y de agua, contadores de energía, máquinas y vehículos sobre el terreno. Recoger esos datos es, y debe ser, solo el primer paso. Diseñamos {{< accent >}}flujos de datos que convierten los datos en bruto de los sensores en datos listos para el análisis e información útil para tomar decisiones{{< /accent >}}, con controles de calidad, calibración, valores derivados, alarmas e informes.

{{< alert type="bg-sensical" >}}

### El problema

Casi todos los proyectos de sensores pueden mostrar un gráfico, pero muchos menos pueden indicar su incertidumbre y la calidad de sus datos. Tanto los sensores de bajo coste como los de gama alta derivan con el tiempo, envejecen antes si no se mantienen bien y, en la mayoría de los casos, reaccionan a la humedad y la temperatura. Las calibraciones puntuales hechas en condiciones de laboratorio se aplican a menudo durante años, con correcciones guardadas en notebooks de Jupyter o en hojas de cálculo. Los huecos y los valores planos se promedian en cifras mensuales sin que los usuarios lo noten. Cuando un regulador, un financiador o la ciudadanía preguntan cómo se obtuvo una cifra, nadie puede responder con seguridad.

{{</alert>}}

## Nuestro trabajo

Construimos de forma iterativa a partir de los flujos de datos existentes, sin alterar los procedimientos en los que ya se confía.

1. **Seguir los datos**: desde el dispositivo que genera cada dato, pasando por la red y la plataforma de datos, hasta el informe o la decisión que respaldan, y hasta las personas que los utilizan.
2. **Inventario**: entender los dispositivos, los vocabularios y formatos de datos, las frecuencias de muestreo, las calibraciones, los procedimientos de validación, las hojas de cálculo, los scripts y los informes antes de seguir adelante.
3. **Identificación de riesgos y KPI**: detectar pasos manuales, procesos obsoletos o difíciles de gestionar, lecturas que faltan o se repiten, deriva de los sensores y vulnerabilidades del proceso, y después definir los KPI del proceso y los resultados esperados.
4. **Aprovechar el conocimiento existente**: los cálculos y los informes existentes suelen reflejar años de decisiones.
5. **Reconstruirlo juntos**: definir con tu equipo los nuevos controles de calidad, calibraciones y valores derivados, automatizar el procesamiento de los datos siempre que sea posible y generar informes y paneles que faciliten la verificación humana.
6. **Validación**: el nuevo flujo se ejecuta con datos históricos y sus resultados se contrastan con los procedimientos existentes.
7. **Traspaso**: documentación, formación y una implantación por etapas, para que tu equipo se haga cargo del flujo.

{{< divider
    image="images/drawings/workflow-drawing.svg"
    height="110"
    margin="40vw"
>}}

## Para quién

+ **Equipos de investigación y administraciones públicas** que gestionan redes de sensores de calidad del aire, medio ambiente o agricultura y quieren mejorar sus flujos de datos.
+ **Organizaciones con flujos de trabajo anticuados** que todavía dependen de hojas de cálculo manuales.
+ **Redes de monitorización** que comunican o publican cifras, a un regulador, a un financiador o a la ciudadanía, y necesitan demostrar su trazabilidad.
+ **Proyectos de ciencia ciudadana y comunitarios** que necesitan datos fiables de redes de sensores de bajo coste.

## Qué ofrecemos

+ **Análisis del flujo de trabajo**: análisis del ciclo de vida de los datos, con sus riesgos y cuellos de botella
+ **Un flujo objetivo mejorado** y una hoja de ruta por etapas
+ **Calidad de datos**: comprobaciones de plausibilidad, detección de huecos, valores planos y deriva
+ **Calibración y correcciones**: co-ubicación con instrumentos de referencia, modelos de calibración y su mantenimiento en el tiempo
+ **Valores derivados e indicadores** calculados automáticamente a medida que llegan los datos
+ **Informes y paneles** generados a partir de datos validados, en formatos interoperables
+ **Validación con resultados históricos**, y acompañamiento durante la transición al nuevo flujo
+ **Formación y documentación**

## Conocimiento del sector

Nuestra experiencia abarca la calidad del aire (partículas, gases, CO2), la monitorización ambiental y agrícola, y la medición de emisiones de vehículos y su normativa (consulta nuestro proyecto de [cálculo de emisiones](/es/proyectos/calculo-emisiones/)). Trabajamos con series temporales largas, distintos tipos de bases de datos, redes en malla LoRa (consulta nuestro proyecto [Mesh Things](/es/proyectos/mesh-things/)) y formatos de datos interoperables como CSV, JSON, Parquet, NetCDF y Excel.

{{< alert type="border-sensical" >}}

### Autonomía

El flujo de trabajo pertenece a las personas que lo usan. Lo [co-creamos](/es/servicios/co-creacion/) con ellas, usando siempre que se puede las herramientas que ya tienen, para que puedan cambiar un umbral, una calibración o un informe por su cuenta, sin llamarnos.

{{< /alert >}}

## Hablemos

Cuéntanos cómo llegan los datos de tus sensores a tus informes en [info@sensical.es](mailto:info@sensical.es). Para llevar los datos del sensor a una plataforma, consulta nuestro servicio de [integración de sensores ambientales](/es/servicios/integracion-sensores-ambientales/); para conectarlos con otros sistemas, consulta [integración de software y datos](/es/servicios/integracion-software-datos/).
