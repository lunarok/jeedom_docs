# Changelog

Important : en cas de mise à jour disponible pour laquelle il n'y a pas d'information dans cette section, c'est qu'elle n'intègre aucune nouveauté majeure. Cela peut être un ajout de documentation, une correction de documentation, des traductions ou bien de la correction de bugs mineurs.

## Décembre 2026

- Compatibilité avec PHP 8 : les capteurs supplémentaires sont de nouveau enregistrés
- La projection de tendance est calculée ; pour cela, la pression relative est historisée automatiquement
- Le confort extérieur a sa propre commande ; l'ancienne, qui donnait la valeur intérieure, est renommée
- Une mesure que la station n'envoie pas ne modifie plus la commande
- Sans pression absolue fournie, elle est calculée avec l'altitude configurée dans Jeedom
- Les capteurs de température Ecowitt sont lus
- Mots de passe et clés ne sont plus écrits dans les logs
- Les messages d'erreur s'affichent de nouveau dans l'interface avec Jeedom 4.4 et suivants

## Version septembre 2022

Ajout de capteurs extérieurs

## Juin 2020

Ajout d'informations : éclairement (illuminance, en lux) caclulée depuis la radiation solaire et index Humidex de confort en chaleur

Ajout du support de l'API Ecowitt (attention, pas de clef API dans ce mode)

## Avril 2020

Fix unité pluie

## Février 2020

Release Initiale
