---
title: 'Integración de software y datos'
seoTitle: "Integración de software y datos: MQTT, APIs, protocolos | Sensical"
description: "Conectamos dispositivos, software y plataformas de datos con protocolos interoperables y formatos abiertos, para que los datos lleguen a donde se necesitan."
draft: false
featured: true
weight: 7
heroHeading: 'Integración de software y datos'
heroSubHeading: ''
section_title: 'Servicios'
translationKey: softwareintegration
labels:
- "Integración"
- "Interoperabilidad"
- "APIs"
related_pages:
- flujos-datos-iot
- integracion-sensores-meshtastic
- integracion-sensores-ambientales
---

Los datos rara vez se quedan donde se generan, y pocas veces se quedan sin cambios. Un sensor, un dispositivo o un sistema de ensayo genera datos, un _pipeline_ de datos los lleva hasta una base de datos y otras aplicaciones los analizan o los representan. {{< accent >}}Diseñamos e implementamos _pipelines_ de datos fiables y automatizados, con formatos de datos interoperables siempre que es posible{{< /accent >}}, para dar soporte a infraestructuras de datos complejas.

{{< alert type="bg-sensical" >}}

### El problema

Sobre el papel, la mayoría de los sistemas pueden intercambiar datos en formatos legibles por máquina: hay una API, un botón de exportación o un _broker_ de mensajes. En la práctica, los archivos se siguen copiando a mano, las APIs no se mantienen y los informes son rígidos y no responden a lo que necesitan los usuarios.

{{</alert>}}

## Nuestro trabajo

En varios proyectos hemos gestionado arquitecturas de datos complejas, entre ellas:

+ **Flujos de datos basados en MQTT**
+ **Bases de datos y almacenamiento**: bases de datos de series temporales, SQL y NoSQL, _data lakes_ y almacenamiento de grandes volúmenes
+ **Dispositivos _edge_ y control en tiempo real**
+ **Datos de ingeniería**: archivos de medida y de simulación como MDF4, HDF5 y NetCDF

{{< divider
    image="images/drawings/integration-drawing.svg"
    height="110"
    margin="40vw"
>}}

## Para quién

+ **Organizaciones cuyos datos atraviesan varios sistemas** (dispositivos, _brokers_, bases de datos, herramientas de análisis) antes de poder usarse.
+ **Fabricantes de dispositivos y proveedores de plataformas** que quieren que su producto intercambie datos con otros mediante protocolos estándar, preferiblemente abiertos.
+ **Equipos que crean sistemas interactivos y en tiempo real**, como instalaciones, robótica o tecnología escénica, donde controladores, dispositivos y software tienen que comunicarse con poco retardo.

## Qué ofrecemos

+ Requisitos, diagramas de arquitectura y estimaciones de esfuerzo para los flujos de datos, formatos y protocolos, con las opciones técnicas y nuestras recomendaciones
+ Implementación de _pipelines_ de datos completos o de elementos independientes (decodificadores, puentes, conectores, importadores, exportadores y APIs)
+ Documentación y traspaso

{{< alert type="border-sensical" >}}

### Protocolos abiertos

Preferimos protocolos y formatos abiertos y documentados, y publicamos nuestras propias herramientas como código abierto siempre que podemos. Nuestras integraciones no deberían atarte a un único proveedor, tampoco a nosotros.

{{< /alert >}}

## Hablemos

Cuéntanos qué sistemas tienen que atravesar tus datos en [info@sensical.es](mailto:info@sensical.es). Para la parte de sensores, consulta nuestro servicio de [integración de sensores ambientales](/es/servicios/integracion-sensores-ambientales/); para convertir los datos en resultados validados e informes, consulta [flujos de datos de sensores e IoT](/es/servicios/flujos-datos-iot/).
