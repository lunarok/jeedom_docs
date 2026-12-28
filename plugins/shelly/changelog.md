# Changelog

Important : en cas de mise à jour disponible pour laquelle il n'y a pas d'information dans cette section, c'est qu'elle n'intègre aucune nouveauté majeure. Cela peut être un ajout de documentation, une correction de documentation, des traductions ou bien de la correction de bugs mineurs.

## Décembre 2026

- **Action nécessaire** : sauvegarder chaque Shelly Plus, Pro, Gen3 ou Gen4 pour recevoir ses changements d'état en temps réel et créer ses nouvelles commandes
- Tous les Shelly récents sont pris en charge avec le type « Automatique » : relais, volets, variateurs, ampoules, fil pilote, compteurs d'énergie, entrées, capteurs de température, humidité, fuite, fumée, présence et luminosité
- La génération est détectée sur l'appareil : le Shelly 1 Pro et les modèles récents déclarés comme anciens remontent de nouveau leur état
- Le mot de passe des Shelly récents est pris en charge
- Un Shelly sur pile est lu à son réveil et n'est hors ligne qu'après un jour sans nouvelle
- Shelly Duo en mode cloud : les commandes sont créées
- Un Shelly en erreur n'empêche plus l'actualisation des autres

## Version mai 2021

Passage sur le moteur de dépendances du core 4.2

## Version décembre 2021

Ajout des premiers modèles Shelly Plus

## Version janvier 2021

Ajout du mode CCT pour les Shelly RGBW

## Version décembre 2020

Ajout de la configuration des webhook via la page équipement en plus des webhook jeedom

## Version octobre 2020

Ajout du Shelly Uni

Modification du mode d'ajout des actions sur le nouvel EndPoint

## Version octobre 2020

Ajout du toggle sur les lampes

Suppression du ping et utilisation du code retour HTTP pour le test de dispo

Suppression du nodejs externe pour récupérer les retours des Shelly

## Version avril 2020

Ajout des modèles Duo, Vintage, Door et 3EM

## Version février 2020

Ajout du mode de control via le Shelly Cloud en alternative au réseau local

## Version janvier 2020

Correction sur Dimmer et RGBW

Ajout des modules addons températures

Ajout des trigger long_push et short_push

## Version décembre 2019

Ajout du modèle Dimmer

## Version septembre 2019

Ajout des modèles EM, Flood

Ajout d'une commande info "online" pour savoir si un Shelly est accessible sur le réseau

Ajout d'un mode "virtuels" pour les Shelly 2, 2.5 et 4 pour créer de multiples devices avec un simple relais (afin de faciliter l'intégration dans les assistants vocaux ou app mobile)

## Version aout 2019

Ajout de la possibilité de créer des équipements "virtuel" pour les Shelly 2, 2.5 et 4 (pour profiter pleinement de Google par exemple sans passer par un plugin supplémentaire)

## Version 1er juillet 2019

Ajout du Shelly 1PM

Ajout des URL Webhook pour le temps réel

## Version du 11 mars 2019

Ajout du retour statut en mode VR du Shelly 2

Ajout du "gain" pour la luminosité couleur sur RGBW2

## Version du 12 février 2019

Ajout de la possibilité d'utiliser un credential configuré dans l'appli

Ajout du RGBW2
