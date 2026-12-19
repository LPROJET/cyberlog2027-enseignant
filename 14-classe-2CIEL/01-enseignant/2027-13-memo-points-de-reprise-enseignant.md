# Mémo complémentaire pour l'enseignante : les points de reprise

*Document enseignant · complète le mémo illustré des étudiants, le guide « Branches et points de reprise » et le mémo des commandes par dépôt. Toutes les commandes et tous les chiffres ci-dessous ont été essayés ou mesurés sur le dépôt étudiant, sous Linux et sur des dépôts locaux ; **rien n'a été essayé sur GitHub**.*

## 1. À quoi sert un point de reprise, et à quoi il ne sert pas

Les stories s'enchaînent : un binôme en retard ou dont la branche est cassée bloque la relecture du binôme précédent et le code dont les autres ont besoin. Un **point de reprise** est une branche du dépôt étudiant (`depart-seance-3`, `-3bis`, `-4`, `-5`) qui contient le **code corrigé de tout ce qui précède une séance**. Le binôme bloqué repart d'un état qui compile, sans arrêter le groupe.

Il ne sert **pas** à rendre le travail à la place du binôme : une story recopiée n'est pas comprise. La règle affichée aux étudiants est « dites-le au point de séance, et dites quelle branche vous avez utilisée ». C'est vous (ou le Scrum Master du jour) qui décidez, avec la règle du §5 : **le plus petit point qui débloque**.

![Les points de reprise sur la ligne de temps du projet](../../04-cours/images/git-points-de-reprise.png)

## 2. Ce que contient chaque point (mesuré)

| Branche | Début de | Contient en plus de `main` | Fichiers différents de `main` | Tests | Reste à faire pour l'étudiant |
|---|---|---|---|---|---|
| `main` (squelette) | S1 | rien | : | 47, **0 en échec**, **38 en attente** (CI verte) | tout le sprint 1 |
| `depart-seance-3` | S3 (19/01) | US-01 à US-04 corrigées (journal, force brute, règles et leurs tests) | 7 | 47, **0 en échec**, **14 en attente** : `HorsHoraires` 6, `Rapport` 5, `Analyser` 2, `Integration` 1 | US-05, US-06 ; intégrer US-11 |
| `depart-seance-3bis` | S3 bis (22/01) | + US-05, US-06 corrigées, US-11 intégrée, tests du rapport complets | 12 | 55, **0 en échec**, 0 en attente | US-13 (intégrer et expliquer) |
| `depart-seance-4` | S4 (26/01) | + US-13 : compteur à mutex, sémaphore, analyse parallèle, `demo_threads` | 23 | 64, 0 en échec, 0 en attente | US-14, revue R2, Doxygen, dossier de conception |
| `depart-seance-5` | S5 (29/01) | + US-14 : serveur, client, rafale | 30 | 71, 0 en échec, 0 en attente | soutenance |

Les différences entre deux points voisins : 8 fichiers de `depart-seance-3` à `-3bis`, 11 fichiers (tous nouveaux) de `-3bis` à `-4`, 7 fichiers (tous nouveaux) de `-4` à `-5`.

Deux choses à savoir :

- **Chaque point est un seul commit posé sur le squelette** (essayé avec `git log --graph`) : ce n'est pas un historique qui se prolonge. Fusionner un point dans une branche qui a déjà du travail est donc une vraie fusion de deux versions du même code, pas une avance rapide.
- **Les stories bonus (`bonus/US-09`, `bonus/US-12`) ne sont jamais incluses.** Les branches `fourni/…` (US-11, US-13, US-14) sont à part : ce sont des morceaux de code à fusionner quand la story arrive.

## 3. Quel point pour quelle story en retard ?

| Story en retard | Ce qui existe déjà | Choix le plus léger |
|---|---|---|
| US-01 à US-04 (sprint 1) | `depart-seance-3` | `depart-seance-3`, ou seulement les fichiers de la story manquante (§6, cas B) |
| US-05, US-06 | `depart-seance-3bis` (les contient, corrigées) | d'abord `depart-seance-3` : il ne contient pas les solutions de US-05 et US-06 |
| US-11 | `fourni/US-11-succes-apres-echecs` (et `depart-seance-3bis`) | la branche fournie : c'est elle que la story demande d'intégrer |
| US-13 | `fourni/US-13-threads-mutex-semaphore` (et `depart-seance-4`) | la branche fournie |
| US-14 | `fourni/US-14-serveur-tcp` (et `depart-seance-5`) | la branche fournie |
| US-10 (intégration continue) | déjà dans le squelette, fournie | rien à reprendre |

Qui est concerné (d'après la répartition du projet) :

| Groupe | Binôme | Stories du sprint 1 | Stories du sprint 2 |
|---|---|---|---|
| G23B | B1 | US-01, US-02 | US-06 |
| G23B | B2 | US-03 | US-11, US-13 |
| G23B | B3 | US-04, US-10 | US-05, US-14 |
| G14B | B1 | US-01 | US-06 |
| G14B | B2 | US-02 | US-05 |
| G14B | B3 | US-03 | US-11 |
| G14B | B4 | US-04, US-10 | US-13, US-14 |

Les stories du sprint 2 supposent celles du sprint 1 : le retard d'un binôme sur US-01 à US-04 touche d'abord le binôme qui doit en dépendre.

## 4. Au point de séance : les trois questions

1. **Quelle story est bloquée, et depuis quand ?** (si c'est une erreur de commande, voir le mémo des commandes et le guide de référence : un point de reprise n'est pas la solution à un `git push` refusé).
2. **Le binôme a-t-il déjà des commits sur cette story ?** Oui : on ne fusionne pas le point entier, on reprend des fichiers (§6, cas A et B).
3. **Le groupe a-t-il déjà fusionné dans `main` une autre version des mêmes fichiers ?** Oui : un point entier entrera en conflit (§6, cas D).

Puis une question d'écoute : **« peux-tu m'expliquer ce que fait cette fonction ? »**, posée sur le code repris. Le point de reprise doit avoir été lu, pas seulement copié.

## 5. Quel geste selon la situation

| Situation | Geste | Cas du §6 |
|---|---|---|
| Binôme sans rien sur la story, `main` du groupe sans les stories précédentes | branche neuve à partir du point | C |
| Binôme avec du travail en cours sur un fichier, il lui manque d'autres fichiers | reprendre **seulement** les fichiers manquants | B |
| Binôme avec du travail en cours sur le **même** fichier que le point | ne pas fusionner le point : décider du fichier à garder, ou reprendre le point entier sur une branche neuve et y recopier ses idées | A |
| Le groupe a déjà fusionné sa propre version de ces stories dans `main` | ne pas utiliser le point entier ; reprendre un fichier précis, ou fusionner `main` et résoudre le conflit avec le binôme | D |
| Story fournie (US-11, 13, 14) | fusionner la branche `fourni/…`, pas le point | : |

Règle de base : **le plus petit point, la plus petite quantité de fichiers**, et on note la branche utilisée au Kanban.

## 6. Les commandes essayées

Tout se fait depuis le dépôt du groupe, après `git fetch origin`.

**Voir ce qu'un point contient, sans rien modifier** (commande de l'enseignante) :

```bash
git fetch origin
git diff --stat main origin/depart-seance-3
git diff --name-only main origin/depart-seance-3
git log --oneline -1 origin/depart-seance-3
```

La première donne le résumé (`6 files changed, 141 insertions(+), 101 deletions(-)` pour `depart-seance-3`), la deuxième la liste des fichiers.

**Cas C : repartir d'un point sur une branche neuve.**

```bash
git switch -c reprise/seance-3 origin/depart-seance-3
```

La branche part directement du point. Pour la proposer ensuite à `main`, on ouvre une pull request depuis cette branche : elle contiendra **toutes** les stories du point en un seul bloc, donc à relire avec soin (c'est l'une des raisons de préférer le cas B).

**Cas B : reprendre seulement quelques fichiers.**

```bash
git restore --source origin/depart-seance-3 -- src/regles.cpp tests/test_regles.cpp
git add src/regles.cpp tests/test_regles.cpp
git commit -m "chore: reprend regles.cpp du point de reprise (US-05)"
```

Essayé : les deux fichiers sont remplacés, le projet compile sans erreur. Attention : `git restore --source` **modifie les fichiers mais ne les indexe pas** ; sans `git add`, le commit ne contient rien.

**Cas A : fusionner un point dans une branche qui a déjà du travail sur le même fichier.**

```bash
git merge origin/depart-seance-3
```

Essayé avec un binôme qui avait commencé `src/forcebrute.cpp` : `CONFLICT (content): Merge conflict in src/forcebrute.cpp`, et c'est le **seul** fichier en conflit. Pour renoncer proprement :

```bash
git merge --abort
```

Essayé : le dossier de travail revient à son état d'avant la fusion, 0 fichier modifié.

**Cas D : le groupe a avancé sur `main`.** Essayé : une branche créée à partir de `depart-seance-3`, puis `git merge origin/main` alors que `main` contenait une autre version de `src/forcebrute.cpp` : conflit dans ce fichier. On l'abandonne avec `git merge --abort`, ou on le résout avec le binôme concerné comme un conflit ordinaire (guide de référence).

**Interdit :** `git cherry-pick` d'un commit du point (le commit contient tout le point, pas une story ; il échoue ou mélange tout), et `git merge` d'un point dans `main` du groupe sans l'avoir lu.

## 7. Mettre à jour un point de reprise

Les dépôts des groupes sont créés vides par l'enseignante, puis remplis par `git push gN --all` : ils reçoivent **une copie** des branches à cet instant. Si vous corrigez ensuite un point dans le dépôt étudiant, les dépôts des groupes **ne le reçoivent pas tout seuls**. Pour le republier dans un groupe :

```bash
git push https://github.com/2027-2CIEL/cyberlog2027-g23b.git depart-seance-3:depart-seance-3
```

Essayé sur un dépôt local : si la branche reconstruite n'est pas un descendant de l'ancienne (c'est le cas quand on refabrique le point), Git répond `! [rejected] … (non-fast-forward)`. Il faut alors **forcer, pour cette seule branche** :

```bash
git push --force https://github.com/2027-2CIEL/cyberlog2027-g23b.git depart-seance-3:depart-seance-3
```

À éviter une fois que des binômes ont déjà créé une branche à partir de l'ancien point : leur branche garderait l'ancien historique. En cas de doute, publiez le point corrigé sous un **nouveau nom** (`depart-seance-3-v2`) et prévenez les groupes.

## 8. Pièges

- **`git push gN --all` oublié** pour le dépôt du groupe : les branches `fourni/…`, `bonus/…` et `depart-seance-…` ne sont pas poussées. Vérification dans le dépôt du groupe : `git branch -r` doit lister, en plus de `main`, les branches `origin/depart-seance-…`, `origin/fourni/…` et `origin/bonus/…`. Le push a été essayé en local sur des dépôts nus ; pas sur GitHub.
- **Point donné trop tôt ou trop gros** : `depart-seance-3bis` contient les solutions de US-05 et US-06. Donné à un binôme qui n'a pas essayé, il fait perdre l'exercice.
- **Branche utilisée non notée** : le Scrum Master doit la noter, sinon la relecture ne sait pas ce qui est du binôme et ce qui vient du point.
- **Tests encore rouges après reprise** : normal si une story reste à faire (par exemple 36 tests en échec après un cas B sur un projet dont la force brute est fausse). Un test « en attente » n'est pas un échec : il ne rend pas la CI rouge, mais la livraison stricte (`v…`) le refuse. Un point corrigé est vert seulement pour ce qu'il contient.

## 9. Ce qui a été vérifié, ce qui ne l'a pas été

- **Vérifié, sur le dépôt étudiant et des dépôts locaux :** le contenu et les nombres de tests des quatre points, la structure (un commit posé sur le squelette), les cas A à D, la restauration de fichiers avec compilation, la republication d'une branche avec et sans `--force`.
- **Non vérifié :** tout ce qui se passe sur GitHub (le push vers GitHub, la protection de `main`, la visibilité des branches dans l'interface), les cas où plusieurs binômes reprennent un point en même temps, et l'usage sous Windows ou dans Visual Studio.
