---
title: 'Intégration de logiciels et de données'
seoTitle: "Intégration de logiciels et de données : MQTT, API | Sensical"
description: "Nous relions appareils, logiciels et plateformes de données via des protocoles interopérables et des formats ouverts, pour que les données arrivent aux bons outils."
draft: false
featured: true
weight: 7
heroHeading: 'Intégration de logiciels et de données'
heroSubHeading: ''
section_title: 'Services'
translationKey: softwareintegration
labels:
- "Intégration"
- "Interopérabilité"
- "API"
related_pages:
- flux-donnees-iot
- integration-capteurs-meshtastic
- integration-capteurs-environnementaux
---

Les données restent rarement là où elles sont produites, et rarement inchangées. Un capteur, un appareil ou un système d'essai produit des données, un pipeline de données les achemine jusqu'à une base de données, et d'autres applications les analysent ou les représentent. Nous {{< accent >}}concevons et mettons en œuvre des pipelines de données fiables et automatisés, avec des formats interopérables chaque fois que possible{{< /accent >}}, au service d'infrastructures de données complexes.

{{< alert type="bg-sensical" >}}

### Le problème

Sur le papier, la plupart des systèmes savent échanger des données dans des formats lisibles par machine : il existe une API, un bouton d'export ou un broker de messages. En pratique, des fichiers sont encore copiés à la main, les API ne sont pas maintenues, et les rapports sont rigides et ne répondent pas aux besoins des utilisateurs.

{{</alert>}}

## Notre travail

Sur plusieurs projets, nous avons géré des architectures de données complexes, notamment :

+ **Flux de données basés sur MQTT**
+ **Bases de données et stockage** : bases de données de séries temporelles, SQL et NoSQL, data lakes et stockage de grands volumes
+ **Appareils edge et contrôle en temps réel**
+ **Données d'ingénierie** : fichiers de mesure et de simulation comme MDF4, HDF5 et NetCDF

{{< divider
    image="images/drawings/integration-drawing.svg"
    height="110"
    margin="40vw"
>}}

## Pour qui

+ **Organisations dont les données traversent plusieurs systèmes** (appareils, brokers, bases de données, outils d'analyse) avant de pouvoir être utilisées.
+ **Fabricants d'appareils et fournisseurs de plateformes** qui veulent que leur produit échange des données avec d'autres via des protocoles standard, de préférence ouverts.
+ **Équipes qui construisent des systèmes interactifs et temps réel**, comme des installations, de la robotique ou de la technique de scène, où contrôleurs, appareils et logiciels doivent communiquer avec peu de latence.

## Ce que nous proposons

+ Des exigences, des schémas d'architecture et des estimations de charge pour les flux de données, les formats et les protocoles, avec les options techniques et nos recommandations
+ La mise en œuvre de pipelines de données complets ou d'éléments indépendants (décodeurs, ponts, connecteurs, importateurs, exportateurs et API)
+ La documentation et la passation

{{< alert type="border-sensical" >}}

### Protocoles ouverts

Nous privilégions les protocoles et formats ouverts et documentés, et nous publions nos propres outils en open source chaque fois que possible. Nos intégrations ne doivent pas vous enfermer chez un fournisseur, nous compris.

{{< /alert >}}

## Parlons-en

Dites-nous quels systèmes vos données doivent traverser à [info@sensical.es](mailto:info@sensical.es). Pour le volet capteurs, consultez notre service d'[intégration de capteurs environnementaux](/fr/services/integration-capteurs-environnementaux/) ; pour transformer les données en résultats validés et en rapports, consultez notre service [chaînes de données capteurs et IoT](/fr/services/flux-donnees-iot/).
