#### Présentation

Ce type affiche l'[indice pollen](https://www.data.gouv.fr/datasets/indice-pollen) du jour pour votre commune. Il remplace pollens.fr, qui a fermé.

Source des données : Atmo France et les associations agréées de surveillance de la qualité de l'air, sous licence ODbL. Aucune clé n'est nécessaire.

#### Configuration du type

Choisir la localisation à utiliser : la configuration de Jeedom ou un équipement geotrav. Sa **latitude et sa longitude** doivent être renseignées, elles servent à trouver la commune.

Seules la métropole et la Corse sont couvertes.

#### Informations disponibles

* un niveau général, celui de l'espèce la plus présente
* un niveau pour chacune des six espèces suivies : aulne, bouleau, olivier, graminées, armoise et ambroisie

Les commandes des 13 autres espèces existent toujours mais restent à -1 : l'indice ne les couvre pas.

Les niveaux vont de -1 à 3 :

| Niveau | Indice d'Atmo France | Couleur |
|---|---|---|
| -1 | indisponible | noir |
| 0 | très faible | noir |
| 1 | faible | vert |
| 2 | modéré | jaune |
| 3 | élevé, très élevé ou extrêmement élevé | rouge |

L'indice est publié chaque jour vers 13 h et le plugin l'actualise toutes les heures. Si le service ne répond pas, les derniers niveaux connus sont gardés.
