---
title: "Calcul des émissions des véhicules et validation des résultats d'essai"
seoTitle: "Logiciel de calcul des émissions et d'évaluation RDE | Sensical"
description: "Évaluation réglementaire des émissions et RDE : analyse de la législation, contrôle des données capteurs, corrections et rapports, dans un add-in UniPlot."
draft: false
featured: true
weight: 7
translationKey: emissioncomputation
heroHeading: "Calcul des émissions"
heroSubHeading: "Des résultats d'émissions validés, fondés sur la réglementation"
client: "ENORISE (add-in UniPlot)"
year: "2020–2026"
services:
- iotdataworkflows
- engineeringproductmanagement
- environmentaldatacollection
related_projects:
- uniplot
labels:
- "Émissions"
- "Législation"
- "Données de capteurs"
image: "/images/projects/emission-computation/rde-trip-fr.png"
# The cover is a plot on white: keep the plain black banner
heroImage: false
---

Les véhicules et les moteurs doivent prouver que leurs émissions restent dans les limites légales, au banc d'essai comme sur route. Le résultat dépend d'analyseurs de gaz, de débitmètres et d'autres capteurs, ainsi que d'une longue chaîne de calculs que les exigences réglementaires définissent en détail. Nous avons conçu un add-in pour [UniPlot](/fr/projets/uniplot/), dont nous pilotons le développement produit, qui transforme cette chaîne d'analyse en un processus d'évaluation reproductible : {{< accent >}}du texte réglementaire aux données vérifiées, aux émissions corrigées et au rapport officiel{{< /accent >}}.

{{< carousel fit="contain" ratio="4/3" label="Calcul des émissions" >}}
![Trois graphiques superposés d'un trajet d'émissions en conduite réelle : la vitesse du véhicule sur les phases urbaine, rurale et autoroutière, le débit d'émission de NOx, et les NOx rapportés à la distance qui passent sous une ligne de limite en pointillés](/images/projects/emission-computation/rde-trip-fr.png "Un trajet d'émissions en conduite réelle : vitesse, débit d'émission de NOx et NOx rapportés à la distance face à une limite. Données synthétiques.")
![Schéma de la chaîne de calcul : signaux des capteurs, alignement temporel, contrôles des données, corrections, émissions instantanées, validation du trajet, évaluation et rapport, les règles de la législation alimentant chaque étape](/images/projects/emission-computation/computation-chain-fr.svg "La chaîne de calcul. Les règles de la législation alimentent chaque étape.")
{{< /carousel >}}

## Le défi

Les réglementations sur les émissions des véhicules sont des procédures complexes et en constante évolution, dont la complexité varie selon le marché. Les règles européennes sur les émissions en conduite réelle (RDE), leur évolution vers Euro 7, les procédures de l'EPA américaine et les réglementations chinoises définissent chacune quels paramètres d'émissions doivent être mesurés, comment ils doivent être alignés et corrigés, comment un essai est validé et comment les indicateurs et métriques finaux sont déterminés. Les équipes d'essais implémentent souvent ces règles dans des tableurs, un type d'essai à la fois. {{<accent>}}Or le résultat doit être traçable, reproductible et facile à adapter aux évolutions réglementaires.{{</accent>}}

## Analyse de la législation

Avant toute mise en œuvre technique, la réglementation doit être comprise comme une spécification. Pour chaque réglementation et chaque amendement, nous définissons :

+ **Les étapes de calcul** : grandeurs, unités de mesure et procédure de calcul.
+ **Les contrôles des données** : conditions de validation de chaque mesure d'essai ou trajet RDE, et leurs limites.
+ **La variabilité et les différences régionales** : ce qui distingue les régions, les types de véhicules et les versions d'une même réglementation, pour qu'une seule évaluation puisse s'adapter à toutes.
+ **Les cas de test** : des cas que les développeurs peuvent implémenter et que les ingénieurs peuvent confronter à la réglementation.

## L'add-in UniPlot

L'add-in Emission Computation d'UniPlot suit la chaîne décrite par les réglementations :

+ **Données des capteurs** : concentrations de gaz mesurées par les analyseurs, débit d'échappement, données du véhicule et du moteur, position et conditions ambiantes, chacune avec sa propre fréquence d'échantillonnage et son propre retard.
+ **Alignement temporel** : les données des capteurs et les signaux bruts sont synchronisés pour éviter des résultats erronés.
+ **Contrôles des données** : contrôles de dérive et de plausibilité des analyseurs, données manquantes, et conditions de trajet fixées par la réglementation.
+ **Corrections** : conversion des concentrations de base sèche en base humide, et autres corrections réglementaires.
+ **Émissions instantanées et totales** : débits massiques d'émission par polluant, puis résultats par trajet et par phase (urbaine, rurale, autoroutière), selon la méthode d'évaluation fixée par chaque réglementation.
+ **Rapports** : résultats d'essai, contrôles de validité et graphiques des données.

## Choix techniques

+ **Les règles comme des données.** Les paramètres réglementaires (limites, bornes des phases, conditions) sont conservés dans des tables modifiables : un nouvel amendement se traduit donc surtout par une modification de données, vérifiée sur des cas de test, ce qui évite des versions logicielles inutiles.
+ **Traçabilité.** Chaque canal intermédiaire est disponible dans UniPlot : les ingénieurs peuvent voir exactement d'où vient un résultat, et le comparer à celui d'autres outils.
+ **Un seul processus pour plusieurs réglementations.** La chaîne de traitement est partagée et les différences régionales sont isolées, ce qui limite l'impact des prochaines mises à jour pour Euro 7, l'EPA ou la Chine.

## Intérêt pour le développement de capteurs

L'évaluation des émissions des véhicules repose sur le traitement de données de capteurs soumis à des règles strictes : retards, dérive, unités, échantillons manquants et corrections déterminent si un résultat est fiable, et un résultat invalide peut coûter des milliers d'euros. Nous appliquons la même rigueur à notre service d'[intégration de capteurs environnementaux](/fr/services/integration-capteurs-environnementaux/).

## Nous contacter

Pour parler d'une évaluation des émissions, d'une réglementation à implémenter ou d'une chaîne de mesure à vérifier, écrivez-nous à [info@sensical.es](mailto:info@sensical.es).
