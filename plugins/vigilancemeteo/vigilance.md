# Présentation

Ce plugin permet d'obtenir des informations de vigilance météo fournis par Météo France

Sur le widget un clique sur le bouton information, vous permet d'accéder au site Vigilance Météo pour votre département


## Configuration du type

Il faut choisir son équipement de localisation.

Il est possible aussi pour ce type de choisir une commande d'alerte qui servira à notifier automatiquement par Jeedom des alertes Météo France

## Informations disponibles

Ce plugin permet d'obtenir le niveau de vigilance de Météo France pour :

* vigilance (vert, jaune, orange, rouge)

* crue (vert, jaune, orange, rouge)

* risque (vent, pluie-inondation, orages, inondations, neige-verglas, grand-froid)

* information spécifique au bord de mer pour les départements concernés

## Outre-mer

La Réunion, la Guadeloupe, la Martinique, la Guyane, Mayotte, Saint-Martin et Saint-Barthélemy sont pris en charge. Le territoire est trouvé avec le code postal de la localisation.

Les bulletins y sont différents de ceux de la métropole :

* les risques possibles sont : vent, pluie-orages, canicule, vagues-submersion et cyclone, selon le territoire
* `vigilance` est le niveau le plus élevé, vagues-submersion comprises. En métropole, celles-ci ne comptent que dans `mer`
* `crue` n'est pas renseignée, ces bulletins n'ont pas de phénomène inondation

Les niveaux propres aux cyclones sont ramenés aux quatre couleurs. La commande `risque` garde le nom d'origine.

| Niveau d'origine | `vigilance` |
|---|---|
| violet | rouge |
| pré-alerte (La Réunion, Mayotte) | jaune |
| bleu-gris (La Réunion, Mayotte), gris (Antilles) : après le cyclone | jaune |

Si le service ne répond pas, ou si le bulletin a plus de 48 h, les dernières valeurs connues sont gardées et un avertissement est écrit dans le log.
