# Changelog

Important : en cas de mise à jour disponible pour laquelle il n'y a pas d'information dans cette section, c'est qu'elle n'intègre aucune nouveauté majeure. Cela peut être un ajout de documentation, une correction de documentation, des traductions ou bien de la correction de bugs mineurs.

## Décembre 2026

- Compatibilité avec PHP 8
- Ajouter, consommer ou fixer un stock fonctionne et l'état est actualisé aussitôt
- Un produit épuisé passe à 0 et apparaît dans la liste des produits épuisés
- Ajouter un produit à une liste n'ajoute plus tous les produits sous le minimum
- Si Grocy est injoignable, les dernières valeurs sont conservées et la purge ne supprime plus rien
- Les codes-barres sont lus avec Grocy 3 et suivants
- Mots de passe et clés ne sont plus écrits dans les logs
- Les messages d'erreur s'affichent de nouveau dans l'interface avec Jeedom 4.4 et suivants

## 30 Mai 2020

Ajout d'une commande de purge des équipements de produits supprimés

Ajout d'une commande mettant à jour les produits avec des infos de OpenFoodFacts

## 25 Mai 2020

Ajout de l'info membre d'un groupe de produit

Ajout de les infos sur la présence dans une liste de course et la quantité

Ajout des listes de courses en équipement

Ajout de commandes pour l'ajout en liste de courses

## 23 Mai 2020

Ajout des commandes infos et actions pour gérer la date d'expiration et prix par défaut pour les ajouts

Ajout de la gestion d'une alerte binaire de seuil minimum

Ajout d'une alerte de produits périmés + une seconde alerte pour les produits bientot périmés
