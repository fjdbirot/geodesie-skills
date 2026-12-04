# geodesie-skills

Skills `SKILL.md` (licence MIT) et entrée du registre MCP de [geodesie.fr](https://geodesie.fr), site de référence sur la géodésie française (métropole, Corse, DROM).

Ce dépôt est une copie publiée du dossier `skills/` du site. Le site reste la source : en cas d'écart, la version servie sur `https://geodesie.fr/skills/<nom>` fait foi.

## Skills

| Skill | Sert à |
|---|---|
| [`geodesie-coordonnees`](skills/geodesie-coordonnees/SKILL.md) | convertir des coordonnées sans se tromper de système, de territoire ou d'époque |
| [`geodesie-altitude`](skills/geodesie-altitude/SKILL.md) | passer d'une hauteur ellipsoïdale à une altitude, avec la bonne grille |
| [`geodesie-sources`](skills/geodesie-sources/SKILL.md) | chercher dans les articles du site, citer, et dire quand il n'y a pas de réponse |

Les skills ne contiennent aucune valeur de calcul : tout chiffre vient d'un outil du serveur MCP.

## Serveur MCP

- Adresse : `https://geodesie.fr/mcp` (Streamable HTTP, sans authentification, neuf outils en lecture seule)
- Entrée du registre officiel : [`server.json`](server.json), nom `fr.geodesie/mcp`
- Documentation et guides par assistant : https://geodesie.fr/metropole/developpeurs
- Limites : 200 appels par jour et par adresse IP sans clé ; clé d'API sur demande par la page Contact.

Chaque réponse porte sa valeur et ses unités, la version de la grille, ses limites et l'adresse d'une page à citer. Hors de l'emprise d'une grille, le serveur refuse de répondre.

## Installation

```bash
npx skills add fjdbirot/geodesie-skills
```

Ou déposer un dossier de `skills/` dans le répertoire de skills de votre assistant.

## Licence

MIT, voir [LICENSE](LICENSE). Les articles et les données du site ont leurs propres conditions : https://geodesie.fr/conditions-utilisation
