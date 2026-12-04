---
name: geodesie-coordonnees
description: Convertir des coordonnées géodésiques en France (métropole, Corse, DROM) avec les outils de geodesie.fr, sans se tromper de territoire, de système, d'époque ni d'ordre latitude/longitude. À utiliser dès qu'une question porte sur RGF93, Lambert-93, CC9 zones, UTM, WGS84, ITRF ou ETRS89.
license: MIT
---

# Convertir des coordonnées en France

Utiliser l'outil `convertir_coordonnees` du serveur MCP geodesie.fr. Ne jamais calculer une
conversion de tête, ni avec une formule approchée : seul le résultat de l'outil fait foi.

## Avant d'appeler l'outil

1. **Fixer le territoire.** Il est obligatoire : `metropole`, `corse`, `reunion`,
   `guadeloupe`, `martinique`, `guyane` ou `mayotte`. Il décide du système légal, de la grille
   de géoïde et du référentiel altimétrique. La Corse n'est pas la métropole. Si l'utilisateur
   ne le dit pas et que les coordonnées ne permettent pas de le déduire, le lui demander.
2. **Connaître les codes de systèmes.** Appeler l'outil sans `source` ni `cible` : il renvoie les
   codes du territoire. Ne pas en deviner.
3. **Identifier le système d'entrée.** Si l'utilisateur ne le connaît pas, utiliser
   `detecter_systeme` sur ses coordonnées et lui présenter les hypothèses avec leurs raisons.
   Ne pas trancher en silence entre plusieurs hypothèses vraisemblables.

## Pièges à vérifier à chaque fois

- **Ordre des axes.** `x` est la longitude (ou l'Est), `y` la latitude (ou le Nord). Beaucoup de
  sources donnent latitude puis longitude. Une latitude française est entre 41 et 51 degrés ;
  si `x` vaut 48 et `y` vaut 2, l'ordre est inversé.
- **Unités.** Degrés décimaux pour un système géographique, mètres pour un système projeté.
  Convertir des degrés-minutes-secondes avant l'appel.
- **Lambert-93 ou CC9 zones.** Le Lambert-93 couvre toute la métropole ; les zones CC42 à CC50
  limitent l'altération linéaire pour les travaux de précision. Une coordonnée en CC n'est pas
  une coordonnée en Lambert-93, même si les ordres de grandeur se ressemblent. Pour comparer les
  altérations, utiliser `facteur_echelle`.
- **RGF93 et WGS84.** Ils ne diffèrent que par l'époque et la réalisation : au-delà du mètre, ne
  pas les confondre. Un référentiel dynamique (ITRF) exige une **époque** en année décimale ;
  la demander, ne pas la supposer.
- **Version de grille.** La conversion verticale dépend de la grille de géoïde (RAF20 en
  métropole). La version employée figure dans la réponse ; la reporter.

## Après l'appel

- Donner les valeurs avec leurs unités, le territoire et les deux systèmes (codes EPSG).
- Citer l'URL `a_citer` de la réponse et la grille utilisée avec sa version.
- Reprendre les `avertissements` de la réponse mot pour mot.
- Si l'outil refuse (point hors de l'emprise d'une grille, système inconnu), le dire tel quel. Ne
  pas proposer de valeur approchée à la place.
