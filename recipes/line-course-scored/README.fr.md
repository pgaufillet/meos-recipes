# Circuit en ligne compté au score

*[English version](README.md)*

**Version de MeOS testée :** 5.0 (5.0.1851, 64 bits).

## Ce qu'elle fait

Sur les circuits découverte (verts, Rand'O, circuits familles…), un débutant qui oublie un poste ne devrait pas être déclaré PM. Avec cette recette, le circuit reste un circuit en ligne, mais le classement se fait :

1. au **nombre de postes du circuit pointés dans l'ordre** (1 point par poste) ;
2. puis au **temps**, à points égaux.

Les coureurs auxquels il manque des postes restent classés, derrière ceux qui ont tout trouvé.

## Fichiers

| Fichier | Contenu |
| --- | --- |
| `result-modules/ligne-score.xml` | Module de résultat « Ligne au score (postes dans l'ordre) » — classement par catégorie |
| `result-modules/ligne-score-circuit.xml` | Module de résultat « Ligne au score - classement par circuit » — classement par circuit, toutes catégories confondues |
| `lists/ligne-score-par-categorie.xml` | Liste personnalisée « Résultats ligne au score - par catégorie » (contient le module `ligne-score`) |
| `lists/ligne-score-par-circuit.xml` | Liste personnalisée « Résultats ligne au score - par circuit » (contient le module `ligne-score-circuit`) |

Chaque liste embarque son module : **importer la liste suffit**. Les modules seuls servent si vous voulez les utiliser dans vos propres listes.

## Mise en place

1. **Importer la liste** : *Listes* › *Gérer les listes personnalisées…* › *Parcourir…*, choisissez `lists/ligne-score-par-categorie.xml`, puis *Ajouter* en face de la liste. Faites de même avec la liste par circuit si besoin.
   *(Pour le module seul : Listes › Modules de résultat… › Importer depuis un fichier.)*
2. **Créer le circuit** normalement, comme un circuit en ligne (pas de réglage « Course au score » sur le circuit).
3. **Régler la catégorie** : *Catégorie* › la catégorie concernée › *Calcul des résultats* = « Ligne au score (postes dans l'ordre) » › *Enregistrer*.
   Pour un départ libre, cochez *Départ au boîtier*.
4. **Afficher / imprimer les résultats** : *Listes* › *Listes personnalisées* › « Résultats ligne au score - par catégorie ».
   La colonne *Points* donne le nombre de postes validés.

## Fonctionnement

Le module redéfinit trois règles :

- **Points (`RunnerPoints`)** : les poinçons de la puce sont triés par heure, puis comparés à la liste des postes du circuit. Le nombre de points est la plus longue suite de postes du circuit pointés dans le bon ordre (plus longue sous-séquence commune). Les poinçons hors circuit sont ignorés ; un poste pointé hors ordre peut ne pas compter.
  Exemple : circuit 31-32-33-34-35, poinçons 31-33-32-34-35 → 4 points.
  La variable `valeur = 1;` en tête de la règle fixe le nombre de points par poste.
- **Statut (`RunnerStatus`)** : un statut PM est transformé en OK, pour que le coureur reste classé. Les abandons, non partants, disqualifiés… gardent leur statut.
- **Classement (`RunnerScore`)** : points décroissants, puis temps croissant. La variante « par circuit » regroupe d'abord par circuit (`CourseId`), ce qui donne un classement par circuit quelles que soient les catégories (liste de type *RunnerGlobal*).

## Pièges et retours d'expérience

- **Textes en suédois dans les listes.** Les textes « Poäng », « Tid » ou « Resultat - X » visibles dans les fichiers de liste sont des clés de traduction de MeOS : ils s'affichent « Points », « Temps », « Résultats » dans MeOS en français. Ne les traduisez pas dans le XML.

## Historique

- 2026-12-01 : première version.
