## Home Assistant

Home Assistant à été le choix logique pour être le coeur du projet. En effet, Home Asssistant supporte nativement un très grand nombres d'appareil Wi-Fi, Zigbee et Matter. En plus de permettre grâce à ESPHome (qui est aussi intégré nativement) de créer et d'ajouter ses propres appareils, ce qui dans le cas actuel est exactement ce qui est recherché.

La plateforme possède également de nombreuses autres fonctionnalités telles que les automatisations, la création de scénario, la visualisation des données, la séparation des appareils en fonction de leurs emplacements dans la maison, etc. En plus d'être open source et gratuit.

## ESPHome 

ESPHome est un framework open source permettant de configurer l'ESP32 de manière déclarative (fichiers YAML), sans nécessiter d'écrire de bas niveau. Il s'intègre nativement avec Home Assistant.