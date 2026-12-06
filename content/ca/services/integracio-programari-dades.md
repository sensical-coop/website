---
title: 'Integració de programari i dades'
seoTitle: "Integració de programari i dades: MQTT, API, protocols | Sensical"
description: "Connectem dispositius, programari i plataformes de dades amb protocols interoperables i formats oberts, perquè les dades arribin on calen amb el mínim risc."
draft: false
featured: true
weight: 7
heroHeading: 'Integració de programari i dades'
heroSubHeading: ''
section_title: 'Serveis'
translationKey: softwareintegration
labels:
- "Integració"
- "Interoperabilitat"
- "API"
related_pages:
- fluxos-dades-iot
- integracio-sensors-meshtastic
- integracio-sensors-ambientals
---

Les dades poques vegades es queden on es produeixen, i poques vegades es queden igual. Un sensor, un dispositiu o un sistema d'assaig genera dades, un _pipeline_ de dades les porta fins a una base de dades i altres aplicacions les analitzen o les representen. {{< accent >}}Dissenyem i implementem _pipelines_ de dades fiables i automatitzats, amb formats de dades interoperables sempre que és possible{{< /accent >}}, per donar suport a infraestructures de dades complexes.

{{< alert type="bg-sensical" >}}

### El problema

Sobre el paper, la majoria de sistemes poden intercanviar dades en formats llegibles per màquina: hi ha una API, un botó d'exportació o un _broker_ de missatges. A la pràctica, encara es copien fitxers a mà, les API no es mantenen i els informes són rígids i no responen al que necessiten els usuaris.

{{</alert>}}

## La nostra feina

En diversos projectes hem gestionat arquitectures de dades complexes, entre les quals:

+ **Fluxos de dades basats en MQTT**
+ **Bases de dades i emmagatzematge**: bases de dades de sèries temporals, SQL i NoSQL, _data lakes_ i emmagatzematge de grans volums
+ **Dispositius _edge_ i control en temps real**
+ **Dades d'enginyeria**: fitxers de mesura i simulació com MDF4, HDF5 i NetCDF

{{< divider
    image="images/drawings/integration-drawing.svg"
    height="110"
    margin="40vw"
>}}

## Per a qui és

+ **Organitzacions les dades de les quals travessen diversos sistemes** (dispositius, _brokers_, bases de dades, eines d'anàlisi) abans de poder-les fer servir.
+ **Fabricants de dispositius i proveïdors de plataformes** que volen que el seu producte intercanviï dades amb altres mitjançant protocols estàndard, preferiblement oberts.
+ **Equips que creen sistemes interactius i en temps real**, com ara instal·lacions, robòtica o tecnologia escènica, on controladors, dispositius i programari s'han de comunicar amb poc retard.

## Què oferim

+ Requisits, diagrames d'arquitectura i estimacions d'esforç per als fluxos de dades, formats i protocols, amb les opcions tècniques i les nostres recomanacions
+ Implementació de _pipelines_ de dades complets o d'elements independents (descodificadors, ponts, connectors, importadors, exportadors i API)
+ Documentació i traspàs

{{< alert type="border-sensical" >}}

### Protocols oberts

Preferim protocols i formats oberts i documentats, i publiquem les nostres pròpies eines com a codi obert sempre que podem. Les nostres integracions no t'haurien de lligar a un sol proveïdor, tampoc a nosaltres.

{{< /alert >}}

## Parlem-ne

Explica'ns quins sistemes han de travessar les teves dades a [info@sensical.es](mailto:info@sensical.es). Per a la part dels sensors, consulta el nostre servei d'[integració de sensors ambientals](/ca/serveis/integracio-sensors-ambientals/); per convertir les dades en resultats i informes validats, consulta [fluxos de dades de sensors i IoT](/ca/serveis/fluxos-dades-iot/).
