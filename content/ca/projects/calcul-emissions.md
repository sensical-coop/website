---
title: "Càlcul d'emissions de vehicles i validació de resultats d'assaig"
seoTitle: "Programari de càlcul d'emissions i avaluació RDE | Sensical"
description: "Avaluació d'emissions reglamentàries i RDE: anàlisi de la legislació, comprovació de dades de sensors, correccions i informes, en un complement d'UniPlot."
draft: false
featured: true
weight: 7
translationKey: emissioncomputation
heroHeading: "Càlcul d'emissions"
heroSubHeading: "Resultats d'emissions validats, basats en la legislació"
client: "ENORISE (complement d'UniPlot)"
year: "2020–2026"
services:
- iotdataworkflows
- engineeringproductmanagement
- environmentaldatacollection
related_projects:
- uniplot
labels:
- "Emissions"
- "Legislació"
- "Dades de sensors"
image: "/images/projects/emission-computation/rde-trip-ca.png"
# The cover is a plot on white: keep the plain black banner
heroImage: false
---

Els vehicles i els motors han de demostrar que les seves emissions es mantenen dins dels límits legals, al banc d'assaig i a la carretera. El resultat depèn d'analitzadors de gasos, cabalímetres i altres sensors, i d'una llarga cadena de càlculs que els requisits reglamentaris defineixen al detall. Hem dissenyat un complement per a [UniPlot](/ca/projectes/uniplot/), i en dirigim el desenvolupament de producte. Converteix aquesta cadena d'anàlisi en un flux d'avaluació repetible: {{< accent >}}del text legislatiu a dades comprovades, emissions corregides i l'informe oficial{{< /accent >}}.

{{< carousel fit="contain" ratio="4/3" label="Càlcul d'emissions" >}}
![Tres gràfics superposats d'un trajecte d'emissions en conducció real: la velocitat del vehicle en les fases urbana, interurbana i d'autopista, la taxa d'emissió de NOx, i el NOx per quilòmetre, que baixa per sota d'una línia de límit discontínua](/images/projects/emission-computation/rde-trip-ca.png "Un trajecte d'emissions en conducció real: velocitat, taxa d'emissió de NOx i NOx per quilòmetre davant d'un límit. Dades sintètiques.")
![Diagrama de la cadena de càlcul: senyals dels sensors, alineació temporal, comprovació de dades, correccions, emissions instantànies, validació del trajecte, avaluació i informe, amb les regles de la legislació alimentant cada pas](/images/projects/emission-computation/computation-chain-ca.svg "La cadena de càlcul. Les regles de la legislació alimenten cada pas.")
{{< /carousel >}}

## El repte

Les normatives d'emissions de vehicles són procediments complexos i en evolució constant, i la seva complexitat varia segons el mercat. La normativa europea d'emissions en conducció real (RDE), la seva evolució cap a l'Euro 7, els procediments de l'EPA dels Estats Units i la normativa xinesa defineixen, cadascuna, quins paràmetres d'emissions s'han de mesurar, com s'han d'alinear i corregir, com es valida un assaig i com es determinen els indicadors i les mètriques finals. Els equips d'assaig sovint implementen aquestes regles en fulls de càlcul, un tipus d'assaig rere l'altre. {{<accent>}}Tanmateix, el resultat ha de ser traçable, repetible i fàcil d'adaptar als canvis normatius.{{</accent>}}

## Anàlisi de la legislació

Abans de qualsevol implementació tècnica, cal entendre la normativa com una especificació. Per a cada normativa i esmena, definim:

+ **Passos de càlcul**: magnituds, unitats de mesura i procediment de càlcul.
+ **Comprovacions de dades**: condicions de validació de cada mesura d'assaig o trajecte RDE, i les seves limitacions.
+ **Variabilitat i diferències regionals**: en què es diferencien les regions, els tipus de vehicle i les versions d'una mateixa normativa, perquè una sola avaluació s'hi pugui adaptar.
+ **Casos de prova**: casos que els desenvolupadors poden implementar i els enginyers poden contrastar amb la normativa.

## El complement d'UniPlot

El complement Emission Computation d'UniPlot segueix la cadena que descriuen les normatives:

+ **Dades dels sensors**: concentracions de gasos dels analitzadors, cabal d'escapament, dades del vehicle i del motor, posició i condicions ambientals, cadascuna amb la seva freqüència de mostreig i el seu retard.
+ **Alineació temporal**: les dades dels sensors i els senyals en brut se sincronitzen per evitar resultats espuris.
+ **Comprovació de dades**: comprovacions de deriva i de plausibilitat dels analitzadors, dades que falten i condicions del trajecte que fixa la normativa.
+ **Correccions**: conversió de concentracions en base seca a base humida, i altres correccions reglamentàries.
+ **Emissions instantànies i totals**: cabals màssics d'emissió per contaminant i, després, resultats per trajecte i per fase (urbana, interurbana, autopista), segons el mètode d'avaluació que fixa cada normativa.
+ **Informes**: resultats de l'assaig, comprovacions de validesa i gràfics de les dades.

## Decisions tècniques

+ **Les regles com a dades.** Els paràmetres reglamentaris (límits, fronteres entre fases, condicions) es guarden en taules editables, de manera que una nova esmena és sobretot un canvi de dades, verificat amb casos de prova, cosa que evita versions de programari innecessàries.
+ **Traçabilitat.** Tots els canals intermedis estan disponibles a UniPlot, perquè els enginyers puguin veure exactament d'on surt un resultat i comparar-lo amb altres eines.
+ **Un sol procés per a diverses normatives.** La cadena de processament és compartida i les diferències regionals queden aïllades, cosa que limita l'impacte de les properes actualitzacions per a l'Euro 7, l'EPA o la Xina.

## Rellevància per al desenvolupament de sensors

L'avaluació d'emissions de vehicles es basa en el processament de dades de sensors amb regles estrictes: retards, deriva, unitats, mostres que falten i correccions decideixen si un resultat és fiable, i un resultat no vàlid pot costar milers d'euros. Apliquem el mateix rigor al nostre servei d'[integració de sensors ambientals](/ca/serveis/integracio-sensors-ambientals/).

## Contacte

Per parlar d'una avaluació d'emissions, d'una normativa per implementar o d'una cadena de mesura per comprovar, escriu-nos a [info@sensical.es](mailto:info@sensical.es).
