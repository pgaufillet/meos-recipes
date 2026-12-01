# Contributing / Contribuer

*English below — version française plus bas.*

## English

Thank you for sharing your MeOS know-how!

### Adding a recipe

1. Copy [`recipes/_template/`](recipes/_template/) to `recipes/<short-name-in-english>/` (lowercase, words separated by hyphens).
2. Put the MeOS files in sub-folders: `result-modules/`, `lists/`, `templates/` (competition templates), `scripts/`…
3. Fill in `README.md` (English) and `README.fr.md` (French). At least one of the two is required; the other can be a short summary.
4. Add a line to the recipe table in both root READMEs.
5. Open a pull request.

### Rules

- **No personal data.** Never commit competitions, entries or result files that contain real runners (names, licence numbers, birth years, SI card numbers). Export only modules, lists or empty templates, and check the files before committing.
- Remove test-specific text from exported files (e.g. the `<Origin>` element of result modules).
- State the MeOS version you tested with, and the context (type of event, number of runners) if possible.
- Keep MeOS files as exported: do not reformat XML.
- By contributing, you agree that your contribution is published under the [MIT license](LICENSE).

## Français

Merci de partager votre savoir-faire MeOS !

### Ajouter une recette

1. Copiez [`recipes/_template/`](recipes/_template/) vers `recipes/<nom-court-en-anglais>/` (minuscules, mots séparés par des tirets).
2. Rangez les fichiers MeOS dans des sous-dossiers : `result-modules/`, `lists/`, `templates/` (modèles de compétition), `scripts/`…
3. Remplissez `README.md` (anglais) et `README.fr.md` (français). Au moins l'un des deux est obligatoire ; l'autre peut être un court résumé.
4. Ajoutez une ligne au tableau des recettes dans les deux README à la racine.
5. Ouvrez une pull request.

### Règles

- **Aucune donnée personnelle.** Ne versionnez jamais de compétition, d'inscriptions ou de résultats contenant de vrais coureurs (noms, numéros de licence, années de naissance, numéros de puce). N'exportez que des modules, des listes ou des modèles vides, et vérifiez les fichiers avant de les ajouter.
- Retirez des fichiers exportés les textes propres à vos tests (par exemple l'élément `<Origin>` des modules de résultat).
- Indiquez la version de MeOS utilisée pour vos tests, et si possible le contexte (type de course, nombre de coureurs).
- Gardez les fichiers MeOS tels qu'exportés : ne reformatez pas le XML.
- En contribuant, vous acceptez que votre contribution soit publiée sous [licence MIT](LICENSE).
