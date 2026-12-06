---
title: 'Fluxos de dades de sensors i IoT'
seoTitle: "Dades de sensors i IoT: dades i resultats de qualitat | Sensical"
description: "De lectures de sensors en brut a resultats fiables: control de qualitat, calibratge, processament i informes en fluxos de treball automatitzats."
draft: false
featured: true
weight: 6
heroHeading: 'Fluxos de dades de sensors i IoT'
heroSubHeading: ''
section_title: 'Serveis'
translationKey: iotdataworkflows
labels:
- "Dades IoT"
- "Qualitat de dades"
- "Automatització"
related_pages:
- integracio-sensors-ambientals
- integracio-programari-dades
- co-creacio
---

Els sensors i els dispositius connectats produeixen dades constantment: estacions de qualitat de l'aire, sondes de sòl i d'aigua, comptadors d'energia, màquines i vehicles sobre el terreny. Recollir aquestes dades és, i ha de ser, només el primer pas. Dissenyem {{< accent >}}fluxos de dades que converteixen les dades en brut dels sensors en dades a punt per a l'anàlisi i en informació útil per prendre decisions{{< /accent >}}, amb controls de qualitat, calibratge, valors derivats, alarmes i informes.

{{< alert type="bg-sensical" >}}

### El problema

Gairebé tots els projectes de sensors poden mostrar un gràfic, però molts menys en poden indicar la incertesa i la qualitat de les dades. Tant els sensors de baix cost com els de gamma alta deriven amb el temps, envelleixen abans si no es mantenen bé i, en la majoria dels casos, reaccionen a la humitat i la temperatura. Els calibratges puntuals fets en condicions de laboratori sovint s'apliquen durant anys, amb correccions guardades en quaderns de Jupyter o en fulls de càlcul. Els buits i els valors constants es fan servir en mitjanes mensuals sense que els usuaris se n'adonin. Quan un regulador, un finançador o la ciutadania pregunten com s'ha obtingut una xifra, ningú no pot respondre amb seguretat.

{{</alert>}}

## La nostra feina

Construïm de manera iterativa a partir dels fluxos de dades existents, sense alterar els procediments en què ja es confia.

1. **Seguir les dades**: des del dispositiu que genera cada dada, passant per la xarxa i la plataforma de dades, fins a l'informe o la decisió que sustenten, i fins a les persones que les fan servir.
2. **Inventari**: entendre els dispositius, els vocabularis i formats de dades, les freqüències de mostreig, els calibratges, els procediments de validació, els fulls de càlcul, els scripts i els informes abans d'anar més enllà.
3. **Identificació de riscos i KPI**: detectar passos manuals, processos obsolets o difícils de gestionar, lectures que falten o es repeteixen, deriva dels sensors i vulnerabilitats del procés, i després definir els KPI del procés i els resultats esperats.
4. **Aprofitar el coneixement existent**: els càlculs i els informes existents sovint reflecteixen anys de decisions.
5. **Reconstruir-lo junts**: definir amb el teu equip els nous controls de qualitat, calibratges i valors derivats, automatitzar el processament de les dades sempre que sigui possible i generar informes i quadres de comandament que facilitin la verificació humana.
6. **Validació**: el nou flux s'executa amb dades històriques i se'n contrasten els resultats amb els procediments existents.
7. **Traspàs**: documentació, formació i un desplegament per etapes, perquè el teu equip faci seu el flux.

{{< divider
    image="images/drawings/workflow-drawing.svg"
    height="110"
    margin="40vw"
>}}

## Per a qui és

+ **Equips de recerca i administracions públiques** que gestionen xarxes de sensors de qualitat de l'aire, medi ambient o agricultura i volen millorar els seus fluxos de dades.
+ **Organitzacions amb fluxos de treball antiquats** que encara depenen de fulls de càlcul manuals.
+ **Xarxes de monitoratge** que comuniquen o publiquen xifres, a un regulador, a un finançador o a la ciutadania, i n'han de demostrar la traçabilitat.
+ **Projectes de ciència ciutadana i comunitaris** que necessiten dades fiables de xarxes de sensors de baix cost.

## Què oferim

+ **Anàlisi del flux de treball**: anàlisi del cicle de vida de les dades, amb els seus riscos i colls d'ampolla
+ **Un flux objectiu millorat** i un full de ruta per etapes
+ **Qualitat de les dades**: comprovacions de plausibilitat, detecció de buits, valors constants i deriva
+ **Calibratge i correccions**: coubicació amb instruments de referència, models de calibratge i el seu manteniment al llarg del temps
+ **Valors derivats i indicadors** calculats automàticament a mesura que arriben les dades
+ **Informes i quadres de comandament** generats a partir de dades validades, en formats interoperables
+ **Validació amb resultats històrics**, i suport durant la transició al nou flux
+ **Formació i documentació**

## Coneixement del sector

La nostra experiència abasta la qualitat de l'aire (partícules, gasos, CO2), la monitorització ambiental i agrícola, i la mesura d'emissions de vehicles i la seva normativa (vegeu el nostre projecte de [càlcul d'emissions](/ca/projectes/calcul-emissions/)). Treballem amb sèries temporals llargues, diferents tipus de bases de dades, xarxes en malla LoRa (vegeu el nostre projecte [Mesh Things](/ca/projectes/mesh-things/)) i formats de dades interoperables com CSV, JSON, Parquet, NetCDF i Excel.

{{< alert type="border-sensical" >}}

### Autonomia

El flux és de les persones que el fan servir. El [cocreem](/ca/serveis/co-creacio/) amb elles, amb les eines que ja tenen sempre que és possible, perquè puguin canviar un llindar, un calibratge o un informe pel seu compte, sense haver de trucar-nos.

{{< /alert >}}

## Parlem-ne

Explica'ns com arriben les dades dels teus sensors als teus informes a [info@sensical.es](mailto:info@sensical.es). Per fer arribar primer les dades del sensor a una plataforma, consulta el nostre servei d'[integració de sensors ambientals](/ca/serveis/integracio-sensors-ambientals/); per connectar-les amb altres sistemes, consulta [integració de programari i dades](/ca/serveis/integracio-programari-dades/).
