# Changelog

Important : en cas de mise à jour disponible pour laquelle il n'y a pas d'information dans cette section, c'est qu'elle n'intègre aucune nouveauté majeure. Cela peut être un ajout de documentation, une correction de documentation, des traductions ou bien de la correction de bugs mineurs.

## Décembre 2026

- Un groupe devenu supergroupe est suivi automatiquement : son contact garde son nom et ses réglages
- Les photos reçues sont enregistrées, sous le nom `<utilisateur>.jpg`
- Un nouveau contact doit d'abord envoyer un message texte, avec l'acceptation des nouveaux contacts activée, avant de pouvoir envoyer un fichier
- Une URL contenant `&` fonctionne avec ou sans guillemets dans les options
- `curl_opts` n'accepte plus les variables ni les commandes shell
- Les fichiers exécutables par le serveur web sont refusés à la réception
- Un échec de téléchargement est signalé dans le log
- Le token du bot et la clé API ne sont plus écrits dans les logs

## Janvier 2022

Ajout des options url, snapshot, rtspVideo et rtspSnapshot pour envoyer des images directement (et vidéo de 10s)

## Mars 2021

Intégration des interactions google via le plugin ghlocal (Google Devices)

## Mars 2018

Refonte de la doc
