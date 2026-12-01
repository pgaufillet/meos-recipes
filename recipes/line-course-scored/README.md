# Line course scored by points

*[Version française](README.fr.md)*

**MeOS version tested:** 5.0 (5.0.1851, 64-bit).

## What it does

On beginner courses (French "circuits verts", family courses, "Rand'O"…), a novice who misses a control should not be disqualified. With this recipe the course remains a normal line course, but runners are ranked:

1. by the **number of course controls punched in the right order** (1 point per control);
2. then by **time** when points are equal.

Runners with missing controls stay in the results, behind those who found everything.

## Files

| File | Content |
| --- | --- |
| `result-modules/ligne-score.xml` | Result module "Ligne au score (postes dans l'ordre)" — ranking per class |
| `result-modules/ligne-score-circuit.xml` | Result module "Ligne au score - classement par circuit" — ranking per course, all classes together |
| `lists/ligne-score-par-categorie.xml` | Custom list "Résultats ligne au score - par catégorie" (embeds the `ligne-score` module) |
| `lists/ligne-score-par-circuit.xml` | Custom list "Résultats ligne au score - par circuit" (embeds the `ligne-score-circuit` module) |

Each list embeds its module: **importing the list is enough**. The standalone modules are useful if you want to build your own lists.

## Setup

Menu names below are those of the English MeOS interface.

1. **Import the list**: *Lists* › *Manage Custom Lists…* › *Browse…*, pick `lists/ligne-score-par-categorie.xml`, then click *Add* next to it. Do the same with the per-course list if needed.
   *(Module only: Lists › Result Modules… › Import from File.)*
2. **Create the course** as a normal line course (no "score course" setting on the course).
3. **Set the class**: *Classes* › your class › *Result calculation* = "Ligne au score (postes dans l'ordre)" › *Save*.
   For a free start, tick *Free start time*.
4. **Show / print the results**: *Lists* › *Custom Lists* › "Résultats ligne au score - par catégorie".
   The *Points* column shows the number of validated controls.

## How it works

The module redefines three rules:

- **Points (`RunnerPoints`)**: card punches are sorted by time, then compared with the course's control list. The score is the longest sequence of course controls punched in the right order (longest common subsequence). Punches not on the course are ignored; a control punched out of order may not count.
  Example: course 31-32-33-34-35, punches 31-33-32-34-35 → 4 points.
  The `valeur = 1;` variable at the top of the rule sets the number of points per control.
- **Status (`RunnerStatus`)**: a mispunch (MP) status becomes OK, so the runner stays ranked. DNF, DNS, DQ… keep their status.
- **Ranking (`RunnerScore`)**: points descending, then time ascending. The per-course variant first groups by course (`CourseId`), giving one ranking per course whatever the classes (list type *RunnerGlobal*).

## Pitfalls and lessons learned

- **Swedish texts in list files.** Texts such as "Poäng", "Tid" or "Resultat - X" in the list XML are MeOS translation keys; they are displayed as "Points", "Time", "Results" in the English or French UI. Do not translate them in the XML.

## Changelog

- 2026-12-01: first version.
