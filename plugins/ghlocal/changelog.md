# Changelog

Important : en cas de mise à jour disponible pour laquelle il n'y a pas d'information dans cette section, c'est qu'elle n'intègre aucune nouveauté majeure. Cela peut être un ajout de documentation, une correction de documentation, des traductions ou bien de la correction de bugs mineurs.

## Décembre 2026

- La synthèse vocale accepte tous les caractères et n'est lue qu'une fois le son prêt
- « Jouer TTS » ne déclenche plus d'autres commandes
- Les outils sont trouvés avec Debian 12
- Les commandes avec argument fonctionnent, par exemple `volume 50`
- L'envoi d'un fichier ADB fonctionne
- Un appareil éteint ne bloque plus les autres
- Mots de passe et clés ne sont plus écrits dans les logs
- Les messages d'erreur s'affichent de nouveau dans l'interface avec Jeedom 4.4 et suivants

## Version mai 2021

Passage sur le moteur de dépendances du core 4.2

## Version février 2021

Des commandes spécifiques pour Assistant Relay (https://assistantrelay.com/) sont disponible. D'abord sur les chromecast, de cette facon on peut lancer une interaction google et son reour est lu sur le chromecast (et donc sans poser la question à l'oral mais via la commande jeedom). Il y a aussi un nouveau type d'équipement qui permet de lancer des questions sans retour audio (celui ci ainsi que le contenu texte sont conservés dans des commandes infos). Et le plugin permet aux plugins de communication du type Telegram d'utiliser les interactions Google. Pour utiliser cette nouvelle fonction, le plugin doit être modifié (cela a été fait pour Telegram)

## Version juillet 2020

Méthode de récupération des token en automatique (Google Hub)

Ajout d'un périphérique Bluetooth à la main possible (pour scan par Google Hub)

Ajout de la commande URL Jeedom pour afficher Jeedom sur un CC via autologin interne

Nouveaux types de périphériques : Android TV, Android ADB

Android TV permet d'afficher des notifications avec l'appli Pipup

Android ADB permet d'envoyer des commandes par ADB aux Android sur le réseau

## Version octobre 2019

Passage sur les API https qui nécessitent un token d'authentification
