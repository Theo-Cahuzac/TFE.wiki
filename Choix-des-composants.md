## Choix des composants 

**Interface physique**
La commande physique des volets se fait grâce un un sipmple **interrupteur** à trois états.

**Microcontrôleur :**
J'ai choisi l'**ESP32-C6-Mini** pour sa petite taille et sa compatibilité avec Matter/Thread qui sera un avantage dans le futur. Attention à choisir un bon constructeur (waveshare, seeed studio, etc.)


**Alimentation :**
Le module **HLK-PM01-DC5** est l’un des convertisseurs secteur vers 5v continu le plus compact, c'est pour cette raison qu'il à été choisit.

**Relais :** 
**Finder 34.51.7.005.0010 5V** sont des relais très compact permettant de gagner beaucoup de place sur le PCB tout en garantissant un bon fonctionnement.
Ils possèdent un contact NC (Normaly Closed) et NO (Normaly Open) ce qui est très utile pour un interlock physique.

**Driver de relais :** 
L'**ULN28003** est une puce intègrant huit paires transistor-résistance de protection, permettant d’activer les relais depuis les sorties logiques de l’esp32.

Tout ces composants sont soudée au PCB avec un fer à souder; tel que repris sur la page "Schémas des boîtiers de contrôle"

## Calcul de l"intensité minimum requise 

selon la datasheet espressif, un esp32-C6 peut consommer jusque 350mA avec un pic Wi-Fi. Selont la datasheet de Finder, deux relais actif consomment 68mA ce qui nous fait un total de 418mA dans le pire des cas, ce qui est en dessous de l'intensité maximal délivrable par le transformateur HLK PM01-DC5.
