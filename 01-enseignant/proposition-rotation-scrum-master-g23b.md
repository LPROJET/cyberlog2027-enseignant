# Feuille de rotation du Scrum Master : groupe G23B

Le **Scrum Master du jour** mène le point de séance (10 minutes : fait / à faire / blocages), veille au minutage, et écrit le compte rendu dans `docs/08-retrospectives.md` en fin de séance. Il code comme les autres. Le rôle change à chaque séance : **chaque binôme l'a au moins une fois** (B3 l'a deux fois de suite, car la séance 3 bis prolonge la séance 3).

| Séance | Date | Scrum Master du jour (binôme) | Noms | Point de séance fait | Compte rendu écrit |
|---|---|---|---|---|---|
| S1 | ven. 8/01 | B1 | | ☐ | ☐ |
| S2 | ven. 15/01 | B2 | | ☐ | ☐ |
| S3 | mar. 19/01 | B3 | | ☐ | ☐ |
| S3 bis | ven. 22/01 | B3 | | ☐ | ☐ |
| S4 | mar. 26/01 | B1 | | ☐ | ☐ |
| S5 | ven. 29/01 | soutenances : pas de Scrum Master | | | |

## Rappel du rôle (à lire à voix haute au début de chaque séance)

1. **Début** : le Scrum Master ouvre le point de séance. Chaque binôme dit en une minute : ce qui est fait, ce qui reste, ce qui bloque.
2. **Pendant** : il note les blocages au tableau ou dans le Kanban, et prévient l'enseignante.
3. **Fin (20 dernières minutes)** : il vérifie la liste de fin de séance (fusions faites, CI verte, Kanban à jour, diagrammes à jour, `git status` propre).
4. **Après** : il écrit le compte rendu (3 lignes) dans `docs/08-retrospectives.md` et ouvre une PR.

Commandes pour le compte rendu :

```bash
git switch main
git pull
git switch -c docs/compte-rendu-sm-seance-N
git add docs/08-retrospectives.md
git commit -m "docs: compte rendu du Scrum Master, séance N"
git push -u origin docs/compte-rendu-sm-seance-N
```

(Remplacer `N` par le numéro de la séance. Le 5/01 et le 6/01 sont avant le projet : pas de Scrum Master.)
