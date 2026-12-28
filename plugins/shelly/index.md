# Shelly

## Présentation

Ce plugin permet d'interconnecter Jeedom avec des modules Shelly.

Il permet de commander les relais ou fonctions des différents modules Shelly. Ainsi que récupérer les informations (statut, consommation, couleur ...)

Shelly sont une série de produits fonctionnant en Wifi, ils proposent une application mobile pour leur configuration ainsi qu'un Cloud pour leur utilisation à distance.

Le plugin Jeedom utilise une API locale au module directement, pas besoin du cloud.

https://shelly.cloud/

## Configuration

Le plugin ne comporte pas de configuration générale.

Sur chaque équipement, il faut configurer :

  - l'adresse IP

  - le type
  
Pour un Shelly récent (Plus, Pro, Gen3, Gen4 et suivants), laisser le type « Automatique » : les commandes sont créées d'après ce que l'appareil annonce. Pour un Shelly de première génération, choisir le modèle dans la liste.

Si un user et password sont existants, il est possible de les saisir. Pour un Shelly récent, seul le mot de passe compte.

En plus de la configuration locale, il est possible d'utiliser les API du Cloud Shelly. Cela permettra par exemple d'accéder à des Shelly qui ne sont pas sur le réseau de Jeedom (résidence secondaire, etc)

Dans le cas du Shelly Cloud, pour l'adresse il faut mettre celle du Shelly Cloud. Il faut saisir en plus l'auth_key et l'ID du module Shelly. Attention, le fonctionnement en cloud n'est pas fonctionnel pour tous les modules, notamment les Shelly récents.

Les commandes sont créées automatiquement à la sauvegarde. Pour chaque type, les commandes infos et actions disponibles seront disponibles.

Pour les relais, sur sauvegarde de l'équipement, Jeedom va aller configurer chaque "push url" du Shelly pour recevoir en temps réel les changements d'état.

Pour un Shelly récent, Jeedom crée de la même façon des webhooks pour les relais, volets, lumières, entrées et capteurs. Un Shelly en accepte 20, ou 10 s'il est sur pile. Si la limite est atteinte, les évènements laissés de côté sont indiqués dans le log.

Un Shelly récent sur pile dort presque tout le temps. Il faut le réveiller avec son bouton juste avant de sauvegarder l'équipement. Ensuite, il envoie ses valeurs à chaque réveil.

Si vous changez le mode d'un Shelly (relais ou volet) ou le type d'une entrée (interrupteur ou bouton), sauvegardez de nouveau l'équipement.

Dans le cas du Shelly 1, si le bouton est configuré en "Detached type", alors Jeedom en plus pendant la sauvegarde équipement va créer une commande représentant le bouton et qui sera liée au "push url" du bouton. Permettant ainsi son utilisation en plus du relais comme bouton poussoir dans Jeedom.

## FAQ

> Est-ce que le plugin s'appuie sur des API tiers ?

Oui, le plugin utilise l'API locale des modules Shelly, pas besoin du Cloud ou autre.


## Changelog

[Voir la page dédiée](changelog.md).
