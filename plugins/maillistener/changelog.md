# Changelog

Important : en cas de mise à jour disponible pour laquelle il n'y a pas d'information dans cette section, c'est qu'elle n'intègre aucune nouveauté majeure. Cela peut être un ajout de documentation, une correction de documentation, des traductions ou bien de la correction de bugs mineurs.

## Décembre 2026

- **Node.js 20 ou plus récent est nécessaire**, et les dépendances sont à réinstaller après la mise à jour
- Un mail n'est marqué comme lu qu'une fois reçu par Jeedom. En cas d'échec, il est renvoyé et l'erreur est écrite dans le log
- Le démon se reconnecte seul après une coupure
- Nouvelle commande « Connecté » : état réel de la connexion à la boîte mail
- Les sujets contenant `&`, `#` ou `+` arrivent entiers
- Une pièce jointe ou un mail sans expéditeur n'arrête plus le démon
- Un mail sans version texte remplit « Texte » à partir du HTML
- Le mot de passe n'est plus écrit dans les logs et accepte tous les caractères
- Les pièces jointes exécutables par un serveur web sont enregistrées sous un nom neutre, par exemple `x_php.txt`

## Janvier 2024 ##

Modification du json d'installation pour prendre en compte un changement dans les dépendances

## Février 2018

Refonte de la doc
