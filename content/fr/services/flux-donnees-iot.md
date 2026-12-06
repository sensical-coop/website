---
title: 'Chaînes de données capteurs et IoT'
seoTitle: "Données capteurs et IoT : données et résultats de qualité | Sensical"
description: "Des mesures brutes de capteurs à des résultats fiables : contrôles qualité, étalonnage, traitement et rapports dans des chaînes de données automatisées."
draft: false
featured: true
weight: 6
heroHeading: 'Chaînes de données capteurs et IoT'
heroSubHeading: ''
section_title: 'Services'
translationKey: iotdataworkflows
labels:
- "Données IoT"
- "Qualité des données"
- "Automatisation"
related_pages:
- integration-capteurs-environnementaux
- integration-logiciels-donnees
- co-creation
---

Les capteurs et les objets connectés produisent des données en continu : stations de qualité de l'air, sondes de sol et d'eau, compteurs d'énergie, machines et véhicules sur le terrain. Collecter ces données n'est, et ne doit être, que la première étape. Nous concevons {{< accent >}}des chaînes de données qui transforment les mesures brutes des capteurs en données prêtes pour l'analyse et en informations utiles à la décision{{< /accent >}}, avec contrôles qualité, étalonnage, valeurs dérivées, alarmes et rapports.

{{< alert type="bg-sensical" >}}

### Le problème

Presque tous les projets de capteurs savent afficher un graphique, mais beaucoup moins savent en indiquer l'incertitude et la qualité des données. Les capteurs bas coût comme haut de gamme dérivent avec le temps, vieillissent plus vite s'ils sont mal entretenus et, dans la plupart des cas, réagissent à l'humidité et à la température. Des étalonnages ponctuels réalisés en laboratoire sont souvent appliqués pendant des années, avec des corrections conservées dans des notebooks Jupyter ou des tableurs. Les lacunes et les valeurs figées sont moyennées en chiffres mensuels sans que les utilisateurs s'en aperçoivent. Quand un régulateur, un financeur ou le public demande comment un chiffre a été obtenu, personne ne peut répondre avec certitude.

{{</alert>}}

## Notre travail

Nous construisons de façon itérative à partir des flux de données existants, sans perturber les procédures auxquelles on fait déjà confiance.

1. **Suivre les données** : de l'appareil qui produit chaque mesure, à travers le réseau et la plateforme de données, jusqu'au rapport ou à la décision qu'elles éclairent, et jusqu'aux personnes qui les utilisent.
2. **Inventaire** : comprendre les appareils, les vocabulaires et formats de données, les fréquences d'échantillonnage, les étalonnages, les procédures de validation, les tableurs, les scripts et les rapports avant d'aller plus loin.
3. **Identification des risques et KPI** : repérer les étapes manuelles, les processus obsolètes ou difficiles à gérer, les mesures manquantes ou en double, la dérive des capteurs et les vulnérabilités du processus, puis définir les KPI du processus et les résultats attendus.
4. **S'appuyer sur les connaissances existantes** : les calculs et les rapports existants reflètent souvent des années de décisions.
5. **Reconstruire ensemble** : définir avec votre équipe les nouveaux contrôles qualité, étalonnages et valeurs dérivées, automatiser le traitement des données autant que possible, et produire des rapports et tableaux de bord qui facilitent la vérification humaine.
6. **Validation** : la nouvelle chaîne est exécutée sur des données historiques, et ses résultats sont confrontés aux procédures existantes.
7. **Passation** : documentation, formation et déploiement progressif, pour que votre équipe s'approprie la chaîne.

{{< divider
    image="images/drawings/workflow-drawing.svg"
    height="110"
    margin="40vw"
>}}

## Pour qui

+ **Équipes de recherche et organismes publics** qui exploitent des réseaux de capteurs pour la qualité de l'air, l'environnement ou l'agriculture, et souhaitent améliorer leurs chaînes de données.
+ **Organisations aux processus vieillissants** qui dépendent encore de tableurs manuels.
+ **Réseaux de mesure** qui communiquent ou publient des chiffres, à un régulateur, un financeur ou au public, et doivent en démontrer la traçabilité.
+ **Projets de science participative et projets citoyens** qui ont besoin de données fiables issues de réseaux de capteurs bas coût.

## Ce que nous proposons

+ **Analyse de la chaîne** : analyse du cycle de vie des données, avec ses risques et ses goulets d'étranglement
+ **Une chaîne cible améliorée** et une feuille de route par étapes
+ **Qualité des données** : contrôles de plausibilité, détection des lacunes, des valeurs figées et des dérives
+ **Étalonnage et corrections** : colocalisation avec des instruments de référence, modèles d'étalonnage et leur maintenance dans le temps
+ **Valeurs dérivées et indicateurs** calculés automatiquement à l'arrivée des données
+ **Rapports et tableaux de bord** produits à partir de données validées, dans des formats interopérables
+ **Validation par rapport aux résultats historiques**, et accompagnement pendant la transition vers la nouvelle chaîne
+ **Formation et documentation**

## Connaissance du domaine

Notre expérience couvre la qualité de l'air (particules, gaz, CO2), les mesures environnementales et agricoles, et la mesure des émissions des véhicules et sa réglementation (voir notre projet de [calcul des émissions](/fr/projets/calcul-emissions/)). Nous travaillons avec de longues séries temporelles, différents types de bases de données, des réseaux maillés LoRa (voir notre projet [Mesh Things](/fr/projets/mesh-things/)) et des formats de données interopérables comme CSV, JSON, Parquet, NetCDF et Excel.

{{< alert type="border-sensical" >}}

### Autonomie

La chaîne appartient aux personnes qui l'utilisent. Nous la [co-créons](/fr/services/co-creation/) avec elles, en utilisant autant que possible les outils dont elles disposent déjà, pour qu'elles puissent modifier un seuil, un étalonnage ou un rapport par elles-mêmes, sans faire appel à nous.

{{< /alert >}}

## Parlons-en

Expliquez-nous comment les données de vos capteurs arrivent jusqu'à vos rapports à [info@sensical.es](mailto:info@sensical.es). Pour acheminer d'abord les données du capteur jusqu'à une plateforme, consultez notre service d'[intégration de capteurs environnementaux](/fr/services/integration-capteurs-environnementaux/) ; pour les relier à d'autres systèmes, consultez [intégration de logiciels et de données](/fr/services/integration-logiciels-donnees/).
