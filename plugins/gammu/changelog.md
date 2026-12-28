# Changelog

Important : en cas de mise à jour disponible pour laquelle il n'y a pas d'information dans cette section, c'est qu'elle n'intègre aucune nouveauté majeure. Cela peut être un ajout de documentation, une correction de documentation, des traductions ou bien de la correction de bugs mineurs.

## Décembre 2026

- Les accents et symboles sont transmis correctement, à l'envoi et à la réception, même si la langue française n'est pas installée sur le système
- Les SMS longs reçus en plusieurs parties arrivent en entier
- Si Jeedom ne répond pas, le SMS reçu est conservé dans `/var/spool/gammu/inbox`
- Guillemets, apostrophes, `$` et accents sont envoyés correctement dans les SMS
- Si la clé USB n'est pas trouvée, le PIN n'est plus pris pour le port
- Le code PIN et la clé API ne sont plus écrits dans les logs
- Les messages d'erreur s'affichent de nouveau dans l'interface avec Jeedom 4.4 et suivants

## Version mai 2021

Passage sur le moteur de dépendances du core 4.2

## Mars 2018

Refonte de la doc
