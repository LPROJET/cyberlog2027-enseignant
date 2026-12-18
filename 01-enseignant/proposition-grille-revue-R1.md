# Grille de revue R1 (non notée) : G... · B...

La revue R1 a lieu en **S2 (vendredi 15/01)**, à la fin du sprint 1, **5 minutes par binôme**. Elle **n'est pas notée** : elle situe chaque binôme (niveaux 1 à 4) et prépare la revue R2 du 26/01 et la soutenance du 29/01. Imprimer **une grille par binôme**, plus une pour le groupe.

*Cette grille suit la trame de la grille R2 ; les critères sont ceux du sprint 1 (pas de réseau ni de threads à ce stade). Elle est proposée : à valider avant impression.*

| Compétence | Ce qu'on regarde (code, Git, tests) | Niveau (1 à 4) | Remarque orale à donner |
|---|---|---|---|
| C01 Communiquer | point de séance clair (fait / à faire / blocages), explication de la story à voix haute | | |
| C03 Gérer un projet | Kanban à jour, issue liée, PR ouverte et relue par le bon binôme, CI verte (2 coches), compte rendu du Scrum Master | | |
| C08 Coder | tests écrits d'abord, story finie selon la Definition of Done, Doxygen sur les fonctions de la story, pas de `git add .` aveugle | | |
| Git | branche `feature/us-NN-sujet`, messages `type: ... (US-NN)`, aucun commit direct sur `main`, fusion par Squash and merge | | |

**Niveaux** : 1 = pas encore, 2 = en cours, 3 = acquis, 4 = maîtrisé et sait l'expliquer à un autre binôme.

## Déroulé des 5 minutes

1. **1 min** : le binôme montre sa story sur GitHub (la PR fusionnée ou ouverte, la CI).
2. **2 min** : il fait tourner les tests et lit un test à voix haute.
3. **1 min** : une question à chaque membre (voir ci-dessous).
4. **1 min** : tu notes les niveaux et tu dis **une phrase** à retenir.

## Questions possibles (une par personne, choisir selon la story)

- Pourquoi ce test a-t-il été écrit avant le code ?
- Que se passe-t-il si le fichier de logs est vide, ou si une ligne est invalide ?
- À quoi sert la relecture d'une PR ? Qu'as-tu relevé dans celle de ton voisin ?
- Que montrent les deux coches de la CI que tes tests locaux ne montrent pas ?
- Peux-tu m'expliquer ce que fait cette fonction, ligne par ligne ?

## À dire à chaque binôme (une phrase)

Un point fort observé + une chose à faire avant le 19/01.

| Binôme | Niveaux C01 / C03 / C08 / Git | Phrase donnée | Story à reprendre avant le 19/01 |
|---|---|---|---|
| B1 | | | |
| B2 | | | |
| B3 | | | |
| B4 (G14B seulement) | | | |

## Après la revue

- Si une story du sprint 1 n'est pas fusionnée : voir le point de reprise `depart-seance-3` (mémo `2027-13-memo-points-de-reprise-enseignant`).
- Reporter la vélocité du sprint 1 dans `docs/08-retrospectives.md` (points terminés / engagés : 13 points engagés).
