# Mémo GitHub : commandes à copier, dépôt par dépôt, points de reprise et assistance

*Document enseignant · à suivre dans l'ordre. Organisation supposée : **LPROJET** (remplace-la si besoin). Le paquet `cyberlog2027-tout-LPROJET-17122026` contient chaque dépôt dans son dossier, avec son historique Git (auteur `lanaflon`, sans co-auteur). La **checklist avec les commandes** (`00-CHECKLIST-PUBLICATION-ET-PREPARATION`) reprend tout ce mémo dans l'ordre.*

## 0. Une seule fois

```bash
git config --global user.name "lanaflon"
git config --global user.email "lanaflon@users.noreply.github.com"
```

Connexion : la première commande `git push` ouvre la fenêtre du *Git Credential Manager* (ou `gh auth login` si tu utilises la CLI).

**Avant de publier : archiver 2026** (sections 4 A du récapitulatif). Pour chacun des quatre anciens dépôts, dans son dossier :

```bash
git switch main
git pull
git tag -a v2026 -m "CyberLog 2026 : version figée"
git push origin v2026
```

Puis sur GitHub : *Settings → General → Repository name* : ajouter `-2026`, et en bas de la page *Archive this repository*.

## Principe commun pour chaque nouveau dépôt

1. Sur GitHub : **New repository**, propriétaire `LPROJET`, **sans** README, sans `.gitignore`, sans licence (le dépôt doit être **vide**).
2. Dans un terminal, dans le dossier du dépôt (après avoir dézippé le paquet) :

```bash
cd cyberlog2027-XXXX
git status
git remote add origin https://github.com/LPROJET/cyberlog2027-XXXX.git
git push -u origin main
```

Si `git status` n'affiche pas `nothing to commit, working tree clean`, ne publie pas.

## 1. `cyberlog2027-correction` (privé)

Création : visibilité **Private**.

```bash
cd cyberlog2027-correction
git status
git remote add origin https://github.com/LPROJET/cyberlog2027-correction.git
git push -u origin main
git push origin --all
```

La dernière commande envoie aussi les trois autres branches : `evolution/poo-regles`, `bonus/docker-depart` et `bonus/docker-solution`.

Vérification : 19 commits sur `main`, onglet *Actions* : la CI démarre ; la liste des branches en contient 4.

## 2. `cyberlog2027-etudiant` (modèle)

Création : visibilité **Public** (ou Private si l'organisation le permet pour un modèle). Ce dépôt a **10 branches** et une étiquette locale : on pousse les branches, pas l'étiquette.

```bash
cd cyberlog2027-etudiant
git status
git remote add origin https://github.com/LPROJET/cyberlog2027-etudiant.git
git push -u origin main
git push origin --all
```

**Ne poussez pas l'étiquette** `v0.0.0` (`--tags`) : toute étiquette `v…` lance `release.yml`, dont la publication stricte échoue tant qu'il reste des tests en attente.

Puis sur GitHub : *Settings → General* : cocher **Template repository**.

Vérification : la liste *Branches* contient `main`, 3 branches `fourni/`, 2 `bonus/` et 4 `depart-seance-…` ; l'étiquette `v0.0.0` n'est pas poussée (`git ls-remote --tags origin` n'affiche rien).

## 3. `cyberlog2027-ressources` (public)

Création : visibilité **Public**.

```bash
cd cyberlog2027-ressources
git status
git remote add origin https://github.com/LPROJET/cyberlog2027-ressources.git
git push -u origin main
```

Puis *Settings → Pages* : *Deploy from a branch*, branche `main`, dossier `/ (root)`. Le fichier `.nojekyll` est déjà présent. La publication des pages n'a pas été testée.

## 4. `cyberlog2027-enseignant` (privé : jamais public)

Création : visibilité **Private**. Ce dépôt contient les corrigés, les diagrammes complets, le dossier client et les cahiers de séance.

```bash
cd cyberlog2027-enseignant
git status
git remote add origin https://github.com/LPROJET/cyberlog2027-enseignant.git
git push -u origin main
```

Vérification : *Settings → General* en bas : la visibilité affiche **Private**. N'ajoute aucun collaborateur étudiant.

## 5. Dépôts des groupes (`git push gN --all`, sans étiquette)

Créer `cyberlog2027-g23b` et `cyberlog2027-g14b` dans `LPROJET`, **vides** (ni README, ni `.gitignore`, ni licence). Puis, depuis le dossier `cyberlog2027-etudiant` :

```bash
git remote add g23b https://github.com/2027-2CIEL/cyberlog2027-g23b.git
git remote add g14b https://github.com/2027-2CIEL/cyberlog2027-g14b.git
git push g23b --all
git push g14b --all
git ls-remote --heads g23b
git ls-remote --tags g23b
git ls-remote --tags g14b
```

Dix branches dans chaque dépôt ; les deux dernières commandes n'affichent **rien**. Jamais `--tags`, `--mirror` ni `--force`. Puis, pour chacun : *Settings → Collaborators* : ajouter les étudiants du groupe.

Contrôle en console (n'importe où) :

```bash
git clone https://github.com/2027-2CIEL/cyberlog2027-g23b.git
cd cyberlog2027-g23b
git branch -a
git log --oneline | head -3
```

La liste doit montrer les branches `remotes/origin/fourni/…`, `bonus/…` et `depart-seance-…`.

## 6. Protéger `main` dans chaque dépôt de groupe

*Settings → Branches* (ou *Rulesets*) : exiger une pull request avec **1 approbation**, et exiger les vérifications `construire-et-tester (ubuntu-latest)` et `construire-et-tester (windows-latest)`. Ces noms n'apparaissent qu'après une première exécution de la CI : pousse d'abord une petite pull request d'essai (voir la répétition à blanc).

## 7. Points de reprise : pas à pas (pour les étudiants)

Les branches `depart-seance-3`, `depart-seance-3bis`, `depart-seance-4` et `depart-seance-5` contiennent le projet **tel qu'il doit être au début** de la séance correspondante. Elles servent à ne pas bloquer le groupe, pas à recopier sans comprendre : dire au point de séance qu'on s'en sert.

| Branche | Début de | Contient en plus de la précédente |
|---|---|---|
| `depart-seance-3` | S3 (mar. 19/01) | sprint 1 terminé : US-01 à US-04 |
| `depart-seance-3bis` | S3 bis (ven. 22/01) | US-05, US-06, US-11 intégrées |
| `depart-seance-4` | S4 (mar. 26/01) | US-13 (threads, mutex, sémaphore) |
| `depart-seance-5` | S5 (ven. 29/01) | US-14 (serveur TCP) |

**Étape 0 : récupérer les branches (toujours)**

```bash
git status
git fetch origin
git branch -r
```

La liste doit contenir `origin/depart-seance-…`. Si elle est vide ou si ces branches manquent, le `git push gN --all` n'a pas été fait : le refaire depuis le dossier du dépôt modèle.

**Cas A : il manque un seul fichier** (le plus simple, à préférer)

```bash
git switch feature/us-05-hors-horaires
git restore --source origin/depart-seance-3bis -- src/regles.cpp
git status
git add src/regles.cpp
git commit -m "feat: reprise de regles.cpp du point de reprise (US-05)"
git push
```

**Cas B : repartir proprement d'une nouvelle branche** (rien d'important sur la branche actuelle)

```bash
git switch -c reprise/seance-3bis origin/depart-seance-3bis
git push -u origin reprise/seance-3bis
```

Puis ouvrir une pull request de `reprise/seance-3bis` vers `main`, relue comme les autres.

**Cas C : garder son travail et y ajouter le point de reprise**

```bash
git switch feature/us-05-hors-horaires
git fetch origin
git merge origin/depart-seance-3bis
```

Si Git répond `CONFLICT (content)` : voir le groupe 5 du guide de référence. Pour **chaque** fichier en conflit, on choisit une des deux versions :

```bash
git diff --name-only --diff-filter=U
git checkout --theirs src/regles.cpp
git add src/regles.cpp
git commit
```

Attention au sens, qui surprend : pendant un `merge`, `--theirs` est la version de la branche qu'on fusionne (**le point de reprise**), et `--ours` est celle de **sa propre branche**. Pour tout abandonner : `git merge --abort`.

**Vérifier ensuite**

```bash
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
git log --oneline -3
```

Résultat attendu : les tests du point de reprise passent (`depart-seance-3` échoue volontairement sur les tests à trous et sur US-05 et US-06 ; les trois autres passent tous leurs tests).

**Comparer avant de décider** (facultatif)

```bash
git diff --stat origin/main origin/depart-seance-3bis
git diff --name-only origin/main origin/depart-seance-3bis
git log --oneline origin/main..origin/depart-seance-3
```

## 8. Assistance aux étudiants : commandes de l'enseignante

**Voir où en est un groupe (sans rien toucher chez eux)**

```bash
git clone https://github.com/2027-2CIEL/cyberlog2027-g23b.git
cd cyberlog2027-g23b
git fetch --all
git branch -r
git log --oneline --graph --all -15
```

**Regarder le travail d'un binôme**

```bash
git log --oneline origin/main..origin/feature/us-05-hors-horaires
git diff --stat origin/main...origin/feature/us-05-hors-horaires
git worktree add ../g23b-us05 origin/feature/us-05-hors-horaires
cd ../g23b-us05
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
cd ..
git worktree remove --force g23b-us05
```

`git worktree` ouvre la branche dans un **second dossier** : ton dossier principal reste intact.

**Tester la pull request d'un binôme**

```bash
git fetch origin pull/12/head:pr-12
git switch pr-12
```

Remplace `12` par le numéro de la PR. Avec la CLI : `gh pr checkout 12`. Ces deux commandes dépendent de GitHub et n'ont pas été testées ici.

**Qui a modifié quoi**

```bash
git log --format='%h %an %s' origin/feature/us-05-hors-horaires | head
git blame -s src/regles.cpp | head -20
git shortlog -sn origin/main
```

**Cas d'assistance fréquents**

| L'étudiant dit | Tu demandes / tu tapes | Solution |
|---|---|---|
| « Mes fichiers ont disparu » | `git status` puis `git reflog` | `git switch -c sauvetage <numéro du commit>` (testé : un commit d'une branche supprimée est retrouvé) |
| « J'ai commité sur `main` » | `git log --oneline -3` | `git branch feature/us-NN-sujet`, puis `git reset --hard origin/main`, puis `git switch feature/us-NN-sujet` (si non poussé) |
| « Git refuse de changer de branche » | `git status` | `git stash`, changer de branche, `git stash pop` |
| « Push refusé » | `git status` | `git pull --rebase` puis `git push` |
| « Conflit, je suis perdu » | `git diff --name-only --diff-filter=U` | résoudre fichier par fichier, ou `git merge --abort` pour repartir |
| « Ça compile chez moi, pas en CI » | ouvrir le journal de l'étape rouge | exercice CI-7 du guide de l'intégration continue |
| « Il manque les branches `fourni/…` » | `git branch -r` | `git push gN --all` depuis le dépôt modèle |
| « J'ai poussé un mot de passe ou une clé » | **ne pas** se contenter de supprimer le fichier | révoquer le secret **tout de suite** côté service, puis voir le groupe 6 du guide de référence |

**Dernier recours pour remettre un groupe sur les rails** (à décider ensemble, au point de séance) : créer `reprise/seance-N` à partir du point de reprise (cas B), ouvrir une pull request vers `main`, la relire avec le binôme, puis *Squash and merge*. On ne force jamais `main` avec `git push --force` : la protection de branche l'interdit, et l'historique du groupe est lui aussi un livrable.

## 9. Corriger une user story : voir et comparer le corrigé

Le dépôt `cyberlog2027-correction` a **un commit par story** (le message se termine par `(US-xx)`). On peut donc voir exactement ce qu'une story ajoute.

**Trouver et lire le corrigé d'une story**

```bash
git clone https://github.com/LPROJET/cyberlog2027-correction.git
cd cyberlog2027-correction
git log --oneline --grep "US-03"
git show <numéro du commit>
git show --stat <numéro du commit>
git show <numéro du commit>:src/forcebrute.cpp
```

La dernière commande affiche **le fichier tel qu'il est** à ce commit. Les fichiers touchés par story :

| Story | Fichiers du corrigé |
|---|---|
| US-01, US-02 | `src/journal.cpp`, `tests/test_journal.cpp` |
| US-03 | `src/forcebrute.cpp`, `tests/test_forcebrute.cpp` |
| US-04, US-05 | `src/regles.cpp`, `tests/test_regles.cpp` |
| US-06, US-07, US-08 (un seul commit) | `src/analyse.cpp`, `src/rapport.cpp`, `src/rapport.h`, `app/main.cpp`, `tests/test_rapport.cpp`, `tests/test_regles.cpp`, `tests/test_integration.cpp` |
| US-09 (bonus) | `src/forcebrute_rapide.cpp`, `outils/banc_essai.cpp`, `outils/generateur.cpp`, `tests/test_performance.cpp` |
| US-11 | `src/compromission.cpp`, `src/analyse.cpp`, `tests/test_compromission.cpp` |
| US-12 (bonus) | `src/arguments.cpp`, `src/arguments.h`, `app/main.cpp`, `tests/test_arguments.cpp` |
| US-13 | `src/compteur.*`, `src/semaphore.*`, `src/parallele.*`, `src/fichiers.cpp`, `outils/demo_threads.cpp`, trois fichiers de tests |
| US-14 | `app/serveur.cpp`, `outils/client.cpp`, `outils/rafale.cpp`, `src/protocole.h`, `src/reseau.h`, `src/ecoute.h`, `tests/test_protocole.cpp` |

US-10 (la CI) est dans le premier commit, le squelette.

**Faire tourner le projet tel qu'il est après une story** (le projet entier, à ce commit)

```bash
git switch --detach <numéro du commit>
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
git switch main
```

(Testé sur US-03 : tous les tests passent.)

**Comparer le travail d'un binôme au corrigé**

Dans un dossier cloné du dépôt du **groupe** (côté enseignante seulement : le dépôt de correction est privé) :

```bash
git remote add correction https://github.com/LPROJET/cyberlog2027-correction.git
git fetch correction
git diff --stat origin/feature/us-03-force-brute correction/main -- src/forcebrute.cpp tests/test_forcebrute.cpp
git diff origin/feature/us-03-force-brute correction/main -- src/forcebrute.cpp
```

Les deux historiques n'ont aucun ancêtre commun (Git affiche `no common commits` au `fetch`) : c'est normal. `git diff` entre deux versions de fichiers fonctionne quand même ; seules les commandes d'historique (`merge`, `log A..B`) n'ont pas de sens entre ces deux dépôts.

Ne donne pas l'adresse de `cyberlog2027-correction` aux étudiants ; **ne laisse pas** le remote `correction` dans un dépôt que les étudiants peuvent cloner (un remote n'est pas copié par `git clone`, mais vérifie avec `git remote -v` avant de partager un dossier).

**Donner le corrigé d'une story à un binôme bloqué** (après discussion ; une story comprise vaut mieux qu'une story recopiée)

```bash
git switch -c reprise/us-03 origin/main
git restore --source correction/main -- src/forcebrute.cpp tests/test_forcebrute.cpp
git add src/forcebrute.cpp tests/test_forcebrute.cpp
git commit -m "feat: détecter la force brute (US-03)"
git push -u origin reprise/us-03
```

`git restore` seul ne prépare **pas** le commit : le `git add` est nécessaire. N'utilise pas `git cherry-pick` : les historiques sont différents et la commande échoue. Pour les stories qui touchent un fichier déjà modifié par le binôme (par exemple `src/regles.cpp`, partagé entre US-04 et US-05), compare d'abord avec `git diff` pour ne pas écraser son travail.

**Grille rapide pour corriger une story d'un binôme**

1. La pull request est liée à l'issue (`Closes #N`) et la CI est verte (deux coches).
2. `git diff --stat origin/main...origin/feature/us-NN-…` : les fichiers attendus (tableau ci-dessus) sont touchés, et rien d'autre (pas de `build/`).
3. Les tests de la story existent et passent : `ctest --test-dir build -C Release --output-on-failure` dans `git worktree` (section 8).
4. Le code est commenté en Doxygen pour les fonctions publiques.
5. Le binôme sait expliquer **un** cas limite testé (par exemple la borne des 60 secondes pour US-03).

## 10. Les règles

**Règles de l'équipe (pour les étudiants, issues du guide Git)**

1. `main` compile toujours et passe `ctest`.
2. **Aucun commit direct sur `main`** : une branche par story, `feature/us-NN-sujet` (minuscules).
3. Message de commit : `type: ce que ça fait (US-NN)`, par exemple `feat: détecter la force brute (US-03)`.
4. Une pull request, liée à l'issue (`Closes #N`), relue par **le binôme suivant** (relecture en anneau).
5. Fusion seulement si la relecture est approuvée **et** si la CI est verte (deux coches) : *Squash and merge*, puis *Delete branch*.
6. Compiler et lancer `ctest` **avant** de pousser.
7. Aucun secret dans le dépôt (mot de passe, jeton, `.key`, `.env`) ; pas de `git add .` sans avoir lu `git status`.
8. Un fichier partagé (`src/regles.cpp`, `CMakeLists.txt`) modifié : on prévient au point de séance.
9. On n'utilise un point de reprise ou un corrigé qu'**après** l'avoir dit au point de séance.

**Règles de correction d'une story (pour toi)**

1. **Définition de terminé** (modèle de pull request du projet) : le projet compile sans avertissement ; les tests passent en local **et** dans la CI ; les fonctions et classes écrites sont commentées en Doxygen ; les critères d'acceptation de la story sont vérifiés ; une autre personne que l'auteur a relu la PR. Une case non cochée = story non terminée.
2. **Une story = une branche = une pull request** ; un commit utile par idée, message au bon format.
3. Les fichiers modifiés sont **ceux attendus** (tableau de la section 9) ; ni `build/`, ni fichier personnel, ni secret.
4. Les tests de la story **existent et prouvent quelque chose** : un test qui passe sans rien vérifier ne compte pas.
5. **Comprendre prime sur recopier** : le binôme explique un cas limite testé. Un code identique au corrigé mais que personne ne sait expliquer n'est pas validé.
6. **Reprise ou corrigé donné** : la story est notée comme *reprise*, pas comme *terminée par le binôme* ; elle reste intégrée pour ne pas bloquer le groupe.
7. **Relecture** : la PR du binôme précédent a été relue avec la grille de revue ; une CI rouge se corrige avant toute nouvelle story.
8. **Historique** : on ne force jamais `main` (`git push --force`) ; une erreur se corrige par un nouveau commit ou une PR de reprise.
9. Les points du barème (C01, C03, C08, C10) se jugent sur les livrables listés au récapitulatif de chaque séance, pas sur le nombre de lignes de code.

*Ces règles reprennent le guide Git, le modèle de pull request et le récapitulatif des livrables du projet ; les règles 5 et 6 (explication, reprise) sont l'application de la consigne « une story comprise vaut mieux qu'une story recopiée ». Dis-moi si tu veux un seuil chiffré par story.*

## 11. Publier la branche d'évolution POO (séance bonus du 2 février)

À faire **après les soutenances du 29/01** : la branche contient tout l'historique du dépôt corrigé, donc le code complet de toutes les stories. Depuis le dossier du dépôt corrigé, où la branche existe en local :

```bash
git switch evolution/poo-regles
git push https://github.com/2027-2CIEL/cyberlog2027-g23b.git evolution/poo-regles
git push https://github.com/2027-2CIEL/cyberlog2027-g14b.git evolution/poo-regles
git switch main
```

Vérification (n'importe où) :

```bash
git ls-remote https://github.com/2027-2CIEL/cyberlog2027-g23b.git evolution/poo-regles
```

Une ligne avec un numéro de commit doit s'afficher. Les étudiants suivent ensuite la section 10 du mémo étudiant. Seule `main` est protégée dans les dépôts des groupes : la nouvelle branche n'est pas bloquée.

## Si `git push` est refusé

| Message | Cause | Solution |
|---|---|---|
| `Repository not found` | nom ou propriétaire faux, ou dépôt non créé | vérifier l'adresse avec `git remote -v` ; `git remote set-url origin <bonne adresse>` |
| `remote: Permission denied` / `403` | pas de droit d'écriture, ou mauvaise session | se reconnecter (`gh auth login`), vérifier ton rôle dans LPROJET |
| `fetch first` / `rejected` | le dépôt GitHub n'est **pas** vide (README coché à la création) | supprimer le dépôt et le recréer vide |
| `remote origin already exists` | la commande a déjà été tapée | `git remote set-url origin <adresse>` |

*Les commandes `git` ont la forme testée dans le guide de référence ; les écrans de GitHub (noms de menus) n'ont pas pu être vérifiés ici : si un intitulé diffère, cherche le mot voisin dans la même page.*
