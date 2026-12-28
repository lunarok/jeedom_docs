# Changelog

Important : en cas de mise à jour disponible pour laquelle il n'y a pas d'information dans cette section, c'est qu'elle n'intègre aucune nouveauté majeure. Cela peut être un ajout de documentation, une correction de documentation, des traductions ou bien de la correction de bugs mineurs.

## Décembre 2026

- **À vérifier** : une tâche avec condition se lance maintenant quand la condition est vraie. C'était l'inverse ; si vous aviez inversé une condition pour contourner, remettez-la à l'endroit
- Les tâches à heure fixe fonctionnent avec PHP 8 et ne se décalent plus au changement d'heure
- Un horaire issu d'une commande est recalculé chaque heure ; un horaire vide ou invalide est signalé
- Le délai du mode cumul est calculé correctement
- L'installation utilise le dépôt actuel de dkron
- Mots de passe et clés ne sont plus écrits dans les logs
- Les messages d'erreur s'affichent de nouveau dans l'interface avec Jeedom 4.4 et suivants

## Version mai 2021

Passage sur le moteur de dépendances du core 4.2
