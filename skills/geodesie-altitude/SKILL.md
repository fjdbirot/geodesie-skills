---
name: geodesie-altitude
description: Passer d'une hauteur ellipsoïdale GNSS à une altitude (NGF-IGN69 et autres référentiels des territoires français) avec la grille de géoïde officielle, via les outils de geodesie.fr. À utiliser pour toute question sur l'altitude, le géoïde, l'ondulation, RAF20 ou la différence entre hauteur et altitude.
license: MIT
---

# Hauteur ellipsoïdale et altitude

La hauteur **ellipsoïdale** *h* (ce que mesure un récepteur GNSS) et l'**altitude** *H*
(rapportée au champ de pesanteur, celle des nivellements) sont deux grandeurs différentes. En
France métropolitaine, l'écart atteint 45 à 55 m. Ne jamais donner l'une pour l'autre.

## Méthode

1. Fixer le **territoire** (`metropole`, `corse`, `reunion`, `guadeloupe`, `martinique`,
   `guyane`, `mayotte`) : chacun a sa grille et son référentiel altimétrique (NGF-IGN69 en
   métropole, IGN78 en Corse, un référentiel propre à chaque DROM).
2. Appeler `altitude_depuis_hauteur` avec la latitude et la longitude en degrés décimaux. Elle
   renvoie l'ondulation *N* et la grille utilisée.
3. Calculer **H = h − N** à partir de la valeur renvoyée, ou appeler `convertir_coordonnees` pour
   que l'outil le fasse. Ne pas utiliser d'ondulation mémorisée ou approchée.
4. Annoncer le référentiel altimétrique de la réponse (par exemple NGF-IGN69), pas seulement
   « altitude ».

## À savoir

- **Quasi-géoïde.** En métropole, RAF20 est au sens strict une grille de quasi-géoïde : elle
  donne une anomalie d'altitude, adaptée au NGF-IGN69 (altitudes normales). La réponse de l'outil
  le signale ; le reporter.
- **Version de la grille.** Utiliser la version de coordonnées d'une époque avec la grille d'une
  autre introduit une erreur. Reporter le fichier de grille et son empreinte tels que renvoyés.
- **Hors emprise.** Un point hors de l'emprise de la grille est refusé par l'outil : dire que
  l'ondulation n'est pas disponible, et ne pas la remplacer par une estimation.
- **Précision.** La précision d'une altitude calculée est celle de la grille, pas celle du GNSS
  seul. Pour un levé réglementaire, renvoyer vers les repères NGF (`rechercher_points`).

## Réponse

Donner *h*, *N*, *H* avec leurs unités (mètres), le territoire, le référentiel altimétrique, la
grille et sa version, l'URL `a_citer`, et les avertissements de la réponse.
