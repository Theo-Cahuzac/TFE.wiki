## Contraintes techniques générales

1. Taille : le boîtier de contrôle doit s'insérer dans les emplacements muraux existants (60mm de diamètre, 40mm de profondeur).
2. Isolation : le boîtier doit être réalisé en matériau isolant (plastique imprimé en 3D).
3. Démontabilité : tous les boîtiers doivent être démontables et leurs composants individuellement remplaçables.


## Contraintes techniques spécifiques

### Boîtier de contrôle 
1. Le microcontrôleur doit-être le plus compact possible tout en intégrant wifi et Matter
2. L’alimentation doit délivrer du 5V stable avec un courant suffisant pour tous les composants simultanément.
3. Il faut 2 relais (montée/descente) avec une sécurité pour éviter l’activation simultanée avec NO et NC pour permettre un interblocage mécanique.
4. Le PCB doit être le plus petit possible tout en restant aux normes de sécurité.
5. Le boîtier doit être pilotable manuellement.

### Boîtier extérieur 
1. Le boîtier extérieur doit pouvoir mesurer la luminosité, la température et l’humidité

### Boîtier hub 
1. Le boîtier hub doit héberger le système d’exploitation « Home Assistant » pour contrôler tous les volets
2. Le boîtier hub doit pouvoir afficher toutes les données importantes au client.

3.3.	Contraintes logicielles
1. L’application doit pouvoir contrôler un ou plusieurs volets à distance.
2. L’application doit pouvoir contrôler plusieurs volets en même temps.
3. Un affichage des données (luminosité, température, état des volets, etc.) doit être disponible.
4. Possibilité d’effectuer des automatisations en fonction de l’heure ou de la journée.
5. Possibilité d’effectuer des automatisations en fonction des informations recueillies par les capteurs extérieurs.

## Solutions existantes 
Il existe un vaste marché dans le domaine de la domotique et des volets électriques. Plusieurs acteurs notables, tels que Somfy et Bubendorff, sont souvent mentionnés lorsque l'on parle de volets électriques. Cependant, ces solutions sont assez chères et utilisent un écosystème fermé.

Un autre acteur notable, beaucoup moins cher, est Shelly, qui propose de petits modules de contrôle pour volets roulants. Cependant, ceux-ci sont relativement difficiles à réparer en cas de panne.

C'est pour cette raison que mon projet a vu le jour : proposer une solution 100 % transparente et open source, tout en essayant d'être la moins chère possible.