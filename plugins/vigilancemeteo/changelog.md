# Changelog

Important : en cas de mise à jour disponible pour laquelle il n'y a pas d'information dans cette section, c'est qu'elle n'intègre aucune nouveauté majeure. Cela peut être un ajout de documentation, une correction de documentation, des traductions ou bien de la correction de bugs mineurs.

## 30 décembre 2026

- **Vigilance outre-mer** : La Réunion, Guadeloupe, Martinique, Guyane, Mayotte, Saint-Martin et Saint-Barthélemy sont pris en charge. Sauvegarder chaque équipement existant pour créer la commande `mer`
- Alertes cycloniques : le niveau est ramené aux quatre couleurs habituelles (violet devient rouge, pré-alerte devient jaune) et `risque` garde le nom d'origine, par exemple « cyclone violet »
- Pollens : le log précise que l'indice d'Atmo France ne couvre pas l'outre-mer, les niveaux y restent à « inconnu »

## 28 décembre 2026

- **Action nécessaire pour le surf** : choisir une localisation puis sauvegarder chaque équipement existant
- Vigilance, pluie à 1h, recherche de ville, plages et surf fonctionnent de nouveau, avec les nouvelles adresses de Météo-France. Cet accès n'est pas officiel et peut changer : pour une vigilance plus fiable, utiliser le plugin Météo France, qui passe par l'API officielle
- Surf : `minimum` contient la hauteur significative des vagues, `maximum` la hauteur maximale et `compassDirection` un angle en degrés
- **Pollens** : pollens.fr ayant fermé, les niveaux viennent de l'indice d'Atmo France, sans clé, pour six espèces ; les autres restent à « inconnu ». La latitude et la longitude de la localisation sont maintenant nécessaires
- Vigilance : la Corse est reconnue avec la localisation Jeedom, et un département absent ou hors métropole n'affiche plus « vert »
- Alertes globales : une panne du flux ne bloque plus les autres mises à jour
- Qualité de l'air : la connexion est chiffrée, la clé n'est plus écrite dans les logs et une mesure absente n'est plus enregistrée à 0
- Marées : appels plus fiables et délai entre deux requêtes ramené de 15 à 3 minutes (merci jpty)
- Une erreur sur un équipement n'arrête plus la mise à jour des autres
- Compatibilité PHP 8

## 03 février 2025

- Crues : passage à la version 2 de hubeau.eaufrance.fr (merci jpty)

## 09 octobre 2024
- crues
    - Retour au site www.vigicrues.gouv.fr puis à hubeau.eaufrance.fr si vigicrues n'a pas répondu.
    - Suppression de PHP notice quand la hauteur ou le débit d'eau n'est pas disponible

- pollens
    - Échelonnement dans l'heure des requêtes à pollens.fr
    - Suppression de cette maj par le cronHourly Trop d'erreurs à la minute 0.
    - Message d'erreur de connexion plus détaillé.
    - Correction dans le template du lien vers le site pollens.fr dans le titre de l'équipement. Une modale vide était ouverte.


## 14 juin 2024
- Correction des crues. Le site vigicrues.gouv.fr ne répondait plus aux requetes du plugin.

## 21 décembre 2022
- Correction URL de récupération des marées. Mise en place d'un délai de 15 minutes entre 2 requêtes au site meteoconsult. Suppression des coordonnées sur les ports lorsque celles ci ne renvoient pas d'horaires de marée. Correction à faire dans le fichier plugins/vigilancemeteo/core/config/PortsMareeInfo.json pour retrouver ces ports. Merci de communiquer vos corrections.
- Corrections des niveaux de pollens. Il n'y a plus que 3 niveaux: 1 vert, 2 orange et 3 rouge

## 15 janvier 2022

- Correction du layout v4
- Rétablissement du fonctionnement des horaires de marées.
3 nouvelles commandes sont créées. Marée précédente, Marée suivante et Tableau des marées. Elles nécessitent que l'équipement soit resauvegardé pour être créées. Une compatibilité partielle avec les numéros de port de maree.info a été préservée. Les numéros de port sont dans une liste déroulante. Certains ports pour lesquels je n'ai pas trouvé de correspondance exacte ne sont plus sélectionnables. Voir le fichier core/config/PortsMareeInfo.json pour la correspondance. Les champs latitude et longitude sont nécessaires. Merci de communiquer vos corrections éventuelles.

## 29 mai 2020

Changement des noms des templates utilisateur de xxxx_user.html en custom.xxxx.html 
La mise à jour du plugin sur une version de Jeedom à partir de la 4.0.56 nécessite la copie des fichiers xxxx_user.html en custom.xxxx.html

## Février 2020

Ajout des alertes de GDACS

## Janvier 2020

Possibilité d'utiliser la configuration géographique de Jeedom directement (nécessite le core en 4.0.36 minimum)

Suppression du type Seisme comme l'API n'est plus disponible

## 30 Juin 2018

Correction météo des plages

## 15 Mai 2018

Ajout d'une commande refresh

## Mars 2018

Refonte de la doc
