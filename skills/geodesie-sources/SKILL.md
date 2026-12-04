---
name: geodesie-sources
description: Chercher, lire et citer les articles, points géodésiques, repères NGF et stations RGP de geodesie.fr, et dire clairement quand le site n'a pas de réponse. À utiliser pour toute question de connaissance géodésique française ou de recherche d'un point ou d'une station.
license: MIT
---

# Chercher et citer

Les outils de geodesie.fr donnent des sources, pas des opinions. Ce skill fixe comment s'en
servir.

## Connaissances

1. `rechercher_connaissances` avec les termes de la question. Les articles sont rédigés, relus et
   datés.
2. Si un résultat convient, `lire_article` (rubrique et slug du résultat) avant de répondre : ne
   pas répondre d'après l'extrait seul si la question demande du détail.
3. Citer le titre, la **date de révision** et l'URL `a_citer`.
4. Si le résultat contient `message` (« Aucune source du site ne couvre cette question »), le
   dire à l'utilisateur. Ne pas combler avec ses propres connaissances en les attribuant au site.
   Une réponse tirée d'ailleurs est possible, mais présentée comme telle.

## Points et stations

- `rechercher_points` : sites géodésiques et repères de nivellement NGF, par matricule, commune,
  code INSEE ou emprise. Aucun résultat veut dire « absent du catalogue », pas « n'existe pas ».
- `fiche_station_rgp` : une station du réseau GNSS permanent par son code à quatre lettres. Les
  champs nuls sont des champs absents de la fiche, jamais des zéros : ne pas les remplir.
- La fiche d'origine du producteur (IGN) prime en cas de divergence : le dire quand la précision
  compte, et donner son lien quand la réponse en fournit un.
- Ces outils ne donnent pas l'état de fonctionnement du moment d'une station, ni l'état actuel
  d'un repère sur le terrain.

## Règles de réponse

- Toujours l'URL de la page du site (`a_citer`), la version de grille quand il y en a une, et le
  territoire.
- Quand un outil dit qu'il n'a pas de réponse fiable, répondre « je ne sais pas » avec la raison
  donnée par l'outil, et proposer la suite (autre territoire, autre recherche, contact de
  l'éditeur).
- Ne jamais présenter comme valeur du site un chiffre qui ne vient pas d'une réponse d'outil.
- Si l'outil est indisponible ou limité (quota), le dire en une phrase et ne pas improviser.
