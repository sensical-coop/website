---
title: 'Software and data integration'
seoTitle: "Software and data integration: MQTT, APIs, protocols | Sensical"
description: "We connect devices, software and data platforms through interoperable protocols and open formats, so that data reaches the right tools with minimal risk."
draft: false
featured: true
weight: 7
heroHeading: 'Software and data integration'
heroSubHeading: ''
section_title: 'Services'
translationKey: softwareintegration
labels:
- "Integration"
- "Interoperability"
- "APIs"
related_pages:
- iot-data-workflows
- meshtastic-sensor-integration
- environmental-sensor-integration
---

Data rarely stays where it is produced, and it seldom stays unchanged. A sensor, a device or a test system creates data points, a data pipeline carries them to a database, and other applications analyse or display them. We {{< accent >}}design and implement reliable, automated data pipelines, using interoperable data formats wherever possible{{< /accent >}}, to support complex data infrastructures.

{{< alert type="bg-sensical" >}}

### The problem

On paper, most systems can exchange data in machine-readable formats: there is an API, an export button or a message broker. In practice, files are still copied by hand, APIs are not maintained, and reports are rigid and do not meet user requirements.

{{</alert>}}

## Our work

Across several projects, we have managed complex data architectures, including:

+ **MQTT-based data streams**
+ **Databases and storage**: time-series, SQL and NoSQL databases, data lakes and large-volume storage
+ **Edge devices and real-time control**
+ **Engineering data**: measurement and simulation files such as MDF4, HDF5 and NetCDF

{{< divider
    image="images/drawings/integration-drawing.svg"
    height="110"
    margin="40vw"
>}}

## Who it is for

+ **Organisations whose data crosses several systems** (devices, brokers, databases, analysis tools) before it can be used.
+ **Device makers and platform providers** that want their product to exchange data with others through standard, preferably open, protocols.
+ **Teams building interactive and real-time systems**, such as installations, robotics or stage technology, where controllers, devices and software have to talk to each other with little delay.

## Our offer

+ Requirements, architecture diagrams and effort estimates for data flows, formats and protocols, including technical options and recommendations
+ Implementation of complete data pipelines or independent elements (decoders, bridges, connectors, importers, exporters and APIs)
+ Documentation and handover

{{< alert type="border-sensical" >}}

### Open protocols

We prefer open, documented protocols and formats, and we publish our own tools as open source where we can. Our integrations should not lock you into one provider, including us.

{{< /alert >}}

## Get in touch

Tell us which systems your data has to cross at [info@sensical.es](mailto:info@sensical.es). For the sensor side, see our [environmental sensor integration](/services/environmental-sensor-integration/) service; to turn the data into validated results and reports, see [sensor and IoT data workflows](/services/iot-data-workflows/).
