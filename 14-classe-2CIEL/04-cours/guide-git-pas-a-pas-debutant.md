# Git et GitHub pas à pas, pour débutant complet : de votre premier commit à la livraison

*Mini-projet Cyber (CyberLog 2027) · BTS CIEL option IR · ce guide suppose que vous n'avez **jamais** utilisé Git. Il dit tout : quoi taper, ce que vous devez voir à l'écran, ce que ça veut dire, et quoi faire si l'écran est différent.*

## Comment lire ce guide

- Un **bloc gris** est une commande à taper dans un terminal, **une ligne à la fois**, puis la touche Entrée.
- **Vous voyez** montre ce que Git répond. Vos numéros de commit (les lettres et chiffres comme `1474fc0`) seront différents : c'est normal.
- **Contrôle** : une vérification à faire avant de continuer. Si le contrôle ne passe pas, **arrêtez-vous** et relisez l'étape ; ne tapez pas la suite.
- **Si ça ne marche pas** donne le remède des problèmes les plus fréquents.
- Les mots `<entre chevrons>` sont à remplacer par votre valeur, **sans** les chevrons.
- Tout Git se tape **dans un terminal**. Visual Studio sert à ouvrir le projet, le compiler et lancer les tests.

**Où taper ?** Au choix : *Git Bash* (installé avec Git pour Windows), ou le terminal de Visual Studio (menu *Affichage → Terminal*). Les commandes de ce guide sont les mêmes dans les deux.

**Règle d'or** : si vous hésitez, tapez `git status`. Cette commande **ne modifie rien** : elle dit seulement où vous en êtes. Tapez-la avant et après chaque autre commande, comme on regarde dans le rétroviseur.

## 1. Les idées, en 5 minutes

Git est un logiciel qui **prend des photos** de votre projet, à la demande, et les range dans l'ordre. Vous pouvez revenir à n'importe quelle photo, et plusieurs personnes peuvent travailler sans s'écraser.

| Mot | Ce que c'est | Image |
|---|---|---|
| **Dépôt** (*repository*) | Le dossier du projet **et** toutes ses photos | un classeur avec toutes les versions |
| **Commit** | Une photo du projet, avec un message qui dit ce qu'elle contient | une photo datée et légendée |
| **Branche** | Une ligne de photos à vous, parallèle aux autres | une feuille de brouillon posée sur le cahier commun |
| `main` | La branche principale : la version qui **compile toujours** et dont les **tests passent** | le cahier commun, propre |
| **GitHub** | Le site qui héberge la copie partagée du dépôt | l'entrepôt commun |
| `origin` | Le nom que Git donne à la copie GitHub | l'adresse de l'entrepôt |
| **Clone** | Copier tout le dépôt GitHub sur votre poste | photocopier tout le classeur |
| **Push** / **Pull** | Envoyer vos commits vers GitHub / récupérer ceux des autres | poster / recevoir |
| **Pull request** (PR) | Sur GitHub : « merci de relire mon travail avant de l'ajouter à `main` » | une demande de relecture |
| **Fusion** (*merge*) | Ajouter le travail d'une branche à une autre | recopier le brouillon au propre |

Il y a **quatre endroits**. Retenez le trajet d'un fichier :

```
Dossier de travail --git add--> Zone de préparation --git commit--> Dépôt local --git push--> GitHub
(vos fichiers)                  (ce qui partira dans                  (l'historique, sur        (origin, copie
                                 le prochain commit)                   votre poste)              de l'équipe)
```

`git pull` fait le chemin inverse : il rapporte de GitHub ce que les autres ont publié.

**Les quatre interdits** de l'équipe :

1. **Jamais de commit directement sur `main`** : tout passe par une branche et une pull request relue.
2. **Jamais de mot de passe, de jeton ou de clé** dans un fichier du dépôt.
3. **Jamais `git add .` sans avoir lu `git status`** : on y glisse des fichiers inutiles (`build/`, fichiers personnels).
4. **Jamais de fusion si la CI est rouge** (la CI est le robot de GitHub qui compile et teste votre code).

## 2. Préparer votre poste (une seule fois)

### Étape 2.1 : vérifier que Git est installé

```bash
git --version
```

**Vous voyez** : `git version 2.4x.x` (ou un numéro proche).

**Si ça ne marche pas** : si le terminal répond « commande introuvable » ou « n'est pas reconnu », Git n'est pas installé. Installez *Git pour Windows*, fermez le terminal, ouvrez-en un nouveau, et recommencez.

### Étape 2.2 : vous présenter à Git

Git écrit votre nom et votre e-mail dans chaque commit. Utilisez **le même e-mail que sur votre compte GitHub**.

```bash
git config --global user.name "Prénom Nom"
git config --global user.email "prenom.nom@exemple.fr"
git config --global init.defaultBranch main
git config --global core.autocrlf true
```

- Les guillemets sont obligatoires autour du nom.
- `core.autocrlf true` évite les messages « LF will be replaced by CRLF » sous Windows.

Contrôle :

```bash
git config --global user.name
git config --global user.email
```

**Vous voyez** : exactement votre nom, puis votre e-mail.

### Étape 2.3 : votre compte GitHub et l'invitation

1. Vous avez un compte sur github.com (sinon, créez-le).
2. L'enseignante vous invite dans l'organisation et dans le dépôt de votre groupe. Vous recevez un **e-mail** (ou une notification sur github.com) : **acceptez l'invitation**.
3. Ouvrez la page du dépôt de votre groupe (`cyberlog2027-g23b` ou `cyberlog2027-g14b`, dans l'organisation `2027-2CIEL`). Si vous voyez la page, tout va bien.

**Si ça ne marche pas** : si GitHub répond « 404 » ou « page introuvable », l'invitation n'est pas acceptée, ou elle n'a pas été envoyée. Prévenez l'enseignante. **Personne ne recrée le dépôt.**

### Étape 2.4 : la première connexion

La première fois que Git contacte GitHub (au `git clone`), une **fenêtre de connexion** s'ouvre : connectez-vous avec votre compte GitHub. Windows retient votre connexion ensuite (*Git Credential Manager*).

**Ne tapez jamais** votre mot de passe dans une commande, et ne le copiez dans aucun fichier du projet.

## 3. Récupérer le projet sur votre poste

### Étape 3.1 : choisir et ouvrir le bon dossier

Choisissez un dossier **sans espace ni accent** dans son chemin, par exemple `D:\projets`. Ouvrez-y un terminal (*Git Bash Here* avec un clic droit dans l'explorateur, ou le terminal de Visual Studio).

```bash
pwd
```

**Vous voyez** le chemin où vous êtes. Si ce n'est pas le bon dossier, changez avec `cd` :

```bash
cd /d/projets
```

(Dans Git Bash, `D:\projets` s'écrit `/d/projets`.)

### Étape 3.2 : cloner le dépôt de votre groupe

Remplacez `g23b` par `g14b` si vous êtes dans l'autre groupe.

```bash
git clone https://github.com/2027-2CIEL/cyberlog2027-g23b.git
```

**Vous voyez** :

```
Cloning into 'cyberlog2027-g23b'...
remote: Enumerating objects: 472, done.
remote: Counting objects: 100% (472/472), done.
Receiving objects: 100% (472/472), 2.81 MiB | 1.64 MiB/s, done.
Resolving deltas: 100% (297/297), done.
```

(Les nombres seront un peu différents.) Git a créé un dossier `cyberlog2027-g23b`. **Entrez-y** :

```bash
cd cyberlog2027-g23b
```

**Important** : toutes les commandes suivantes se tapent **dans ce dossier**. Si Git répond `fatal: not a git repository`, vous n'êtes pas dans le bon dossier : refaites `cd cyberlog2027-g23b`.

### Étape 3.3 : regarder ce que vous avez

```bash
git status
```

**Vous voyez** :

```
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

Traduction : vous êtes sur la branche `main`, elle est identique à celle de GitHub, et vous n'avez rien modifié. **C'est l'état normal de départ.**

```bash
git log --oneline -3
```

**Vous voyez** les trois derniers commits, un par ligne : le début du numéro, puis le message.

```bash
git branch -a
```

**Vous voyez** la branche `main` (marquée d'une étoile) et, en dessous, les branches de GitHub (`remotes/origin/...`) : les branches `fourni/…`, `bonus/…` et `depart-seance-…` préparées par l'enseignante. Vous n'y touchez pas pour l'instant.

### Étape 3.4 : vérifier que le projet compile et que les tests s'exécutent

Dans Visual Studio : *Fichier → Ouvrir → Dossier…*, choisissez le dossier cloné. Ou en terminal, dans le dossier du projet :

```bash
cmake -S . -B build
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
```

**Vous voyez** la compilation, puis le résultat des tests. Au départ, le projet compile **sans erreur** et les tests des stories pas encore faites sont **« en attente »** : ce n'est ni vert ni rouge, et ça ne fait pas échouer la CI.

**Si ça ne marche pas** : si `cmake` est « introuvable » dans le terminal, utilisez Visual Studio (il contient CMake) ou ouvrez le terminal de Visual Studio. Le dossier `build/` créé par ces commandes **ne doit jamais être envoyé sur GitHub** : il est déjà ignoré par le fichier `.gitignore`.

## 4. Votre tout premier commit (exercice TP1, 20 minutes)

On modifie le fichier `README.md` pour y présenter votre binôme. C'est un petit changement, mais c'est **exactement** le cycle que vous répéterez pour chaque story.

### Étape 4.1 : partir d'un `main` à jour

```bash
git switch main
git pull
```

**Vous voyez** `Already up to date.` (ou la liste des fichiers que les autres ont changés).

### Étape 4.2 : créer votre branche

Une branche porte un nom lisible : `type/sujet`. Ici : `feature/tp1-readme`.

```bash
git switch -c feature/tp1-readme
```

**Vous voyez** : `Switched to a new branch 'feature/tp1-readme'`.

`switch -c` fait deux choses : il **crée** la branche, et il **s'y place**.

Contrôle : `git status` commence maintenant par `On branch feature/tp1-readme`.

### Étape 4.3 : modifier un fichier

Ouvrez `README.md` avec Visual Studio (ou n'importe quel éditeur), ajoutez à la fin :

```
## Équipe

Binôme B1 : Camille Martin et Alex Durand.
```

Enregistrez (Ctrl + S).

### Étape 4.4 : voir ce que vous avez changé

```bash
git status
```

**Vous voyez** :

```
On branch feature/tp1-readme
Changes not staged for commit:
	modified:   README.md
```

Traduction : `README.md` est **modifié**, mais **pas encore préparé** pour un commit (il est en rouge).

```bash
git diff
```

**Vous voyez** les lignes que vous avez ajoutées, précédées de `+` (en vert). Pour sortir de l'affichage si Git attend, tapez `q`.

### Étape 4.5 : choisir ce qui entre dans le commit

```bash
git add README.md
```

Cette commande n'affiche rien : c'est normal. Contrôle :

```bash
git status
```

**Vous voyez** :

```
Changes to be committed:
	modified:   README.md
```

Le fichier est maintenant **dans le carton** (la zone de préparation). Il passe en vert.

### Étape 4.6 : le commit

```bash
git commit -m "docs: présente le binôme B1 dans le README (TP1)"
```

**Vous voyez** :

```
[feature/tp1-readme 1474fc0] docs: présente le binôme B1 dans le README (TP1)
 1 file changed, 4 insertions(+)
```

**Félicitations : c'est votre premier commit.** La photo est prise, elle est rangée dans votre dépôt **local**. GitHub ne le sait pas encore.

Le message suit la forme `type: phrase courte (US-xx)` :

| Type | Quand | Exemple |
|---|---|---|
| `feat` | une nouvelle fonction | `feat: détecter la force brute (US-03)` |
| `fix` | une correction | `fix: ignorer le retour chariot des fichiers Windows` |
| `test` | des tests | `test: cas limite de la fenêtre de 60 s` |
| `docs` | de la documentation | `docs: diagramme de classes` |
| `refactor` | réorganiser sans changer le comportement | `refactor: extraire la fonction estEchec` |
| `chore` | le reste (CMake, CI, `.gitignore`) | `chore: ignorer le dossier build` |

Mauvais messages : `modif`, `ok`, `fini`, `truc`, `final2`. Dans six mois, personne ne saura ce qu'ils veulent dire.

**Si ça ne marche pas** :

- `Please tell me who you are` : vous avez sauté l'étape 2.2. Refaites-la, puis retapez `git commit`.
- `nothing to commit` : vous avez oublié `git add`, ou vous n'avez pas enregistré le fichier.
- Un éditeur de texte étrange s'ouvre (Vim) : vous avez oublié `-m "…"`. Tapez `:q!` puis Entrée pour sortir, et recommencez avec le message.

### Étape 4.7 : relire votre historique

```bash
git log --oneline -3
```

**Vous voyez** votre commit en première ligne, au-dessus des commits précédents.

### Étape 4.8 : envoyer la branche sur GitHub

```bash
git push -u origin feature/tp1-readme
```

**Vous voyez** (la dernière ligne confirme que la branche est créée sur GitHub) :

```
 * [new branch]      feature/tp1-readme -> feature/tp1-readme
branch 'feature/tp1-readme' set up to track 'origin/feature/tp1-readme'.
```

`-u` ne sert que **la première fois** : il relie votre branche locale à celle de GitHub. Ensuite, un simple `git push` suffit.

**Si ça ne marche pas** : `Permission denied` ou `403` : votre connexion n'a pas les droits sur ce dépôt (invitation non acceptée, ou mauvais compte GitHub dans la fenêtre de connexion). Prévenez l'enseignante.

### Étape 4.9 : ouvrir la pull request sur GitHub

1. Ouvrez la page du dépôt de votre groupe sur github.com. Un bandeau jaune propose **Compare & pull request** : cliquez dessus. (Sinon : onglet *Pull requests → New pull request*, puis choisissez votre branche.)
2. Vérifiez que la **base** est `main` et que la **branche comparée** est la vôtre.
3. Écrivez un **titre** (le même que le message du commit convient) et une description : ce que vous avez fait, comment vérifier.
4. Pour une vraie story, écrivez dans la description `Closes #3` (le numéro de l'issue) : à la fusion, l'issue se ferme toute seule.
5. À droite, dans **Reviewers**, choisissez le **relecteur** : le binôme suivant dans la rotation de votre groupe.
6. Cliquez sur **Create pull request**.

**Contrôle** : sous la PR, la **CI** démarre (un cercle jaune). Après quelques minutes, elle devient une coche **verte** (tests passés) ou une croix **rouge** (un problème). Ne fusionnez jamais avec une croix rouge.

### Étape 4.10 : la relecture

Le relecteur ouvre l'onglet **Files changed**, lit, et conclut par *Review changes* :

- **Comment** : remarque sans décision ;
- **Approve** : c'est bon ;
- **Request changes** : il faut corriger.

S'il demande des corrections, **vous ne créez pas une nouvelle PR** : vous corrigez sur la **même branche**, puis :

```bash
git add <fichier corrigé>
git commit -m "fix: prend en compte la remarque de la relecture"
git push
```

La PR se met à jour toute seule, et la CI repart.

### Étape 4.11 : la fusion

Quand la PR est **approuvée** et la CI **verte**, cliquez sur **Squash and merge**, puis **Confirm**, puis **Delete branch**.

*Squash and merge* regroupe tous les commits de la branche en **un seul** sur `main` : l'historique reste lisible.

### Étape 4.12 : revenir sur `main` à jour et ranger

Sur votre poste, `main` ne connaît pas encore la fusion :

```bash
git switch main
git pull
```

**Vous voyez** :

```
Updating 16f610a..ebf1198
Fast-forward
 README.md | 4 ++++
 1 file changed, 4 insertions(+)
```

Votre `main` est à jour : il contient votre modification. Supprimez maintenant votre branche locale devenue inutile :

```bash
git branch -d feature/tp1-readme
```

Git répond `Deleted branch …`, parfois avec un avertissement (`warning: deleting branch … that has been merged to … but not yet merged to HEAD`) : c'est sans danger.

**Si Git refuse** avec `error: The branch 'feature/tp1-readme' is not fully merged` : c'est parce que *Squash and merge* a fabriqué un **nouveau** commit que Git ne reconnaît pas comme votre branche. Si, sur GitHub, la PR est bien **Merged**, vous pouvez supprimer de force :

```bash
git branch -D feature/tp1-readme
```

Ne faites `-D` que si la PR est fusionnée : sinon, vous perdez votre travail.

**Le cycle complet est fait.** Vous le répéterez pour chaque story.

## 5. Une vraie story, de l'issue à la fusion

Voici le cycle, avec l'exemple de la story US-03 (détecter la force brute). Remplacez `us-03-force-brute` par votre story.

| N° | Étape | Commande ou action |
|---|---|---|
| 1 | Prendre l'issue : vous l'assignez, vous la glissez dans *En cours* (Kanban) | GitHub |
| 2 | Partir d'un `main` à jour | `git switch main` puis `git pull` |
| 3 | Créer la branche | `git switch -c feature/us-03-force-brute` |
| 4 | Travailler : tests, code, compilation | Visual Studio, `ctest` |
| 5 | Regarder ce qui a changé | `git status` puis `git diff` |
| 6 | Choisir les fichiers du commit | `git add src/forcebrute.cpp tests/test_forcebrute.cpp` |
| 7 | Commiter | `git commit -m "feat: détecter la force brute (US-03)"` |
| 8 | Publier | `git push -u origin feature/us-03-force-brute` (la 1re fois) |
| 9 | Ouvrir la pull request, désigner le relecteur, issue en *En revue* | GitHub |
| 10 | Revue, CI verte, *Squash and merge*, *Delete branch* | GitHub |
| 11 | Revenir sur `main` à jour et ranger | `git switch main`, `git pull`, `git branch -d …` |

### Comment travailler une story (TDD), étape 4 en détail

1. **Test « à trous »** : un test contient la ligne `A_COMPLETER();`. Remplacez-la par vos vérifications `EXPECT_…`. Le test devient **actif** : il est **rouge** tant que le code n'existe pas. C'est normal.
2. **Test déjà écrit mais « en attente »** : **supprimez** la ligne `EN_ATTENTE(...)` au début du test. Il devient actif, donc rouge.
3. **Code** : écrivez le minimum pour que les tests de **votre** story passent au **vert**, **avant** de pousser.
4. Dans la pull request, **aucun test de votre story ne doit rester « en attente »**.

Compilez et testez à chaque petite avancée :

```bash
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
```

### Faire plusieurs petits commits

Un commit = **une idée**. Pour une story, vous ferez souvent trois commits : les tests, le code, la documentation. Entre deux commits, relisez `git status`.

```bash
git add tests/test_forcebrute.cpp
git commit -m "test: cas d'une fenêtre de 60 secondes (US-03)"
git add src/forcebrute.cpp
git commit -m "feat: détecter la force brute, version simple (US-03)"
git push
```

### Pourquoi pas `git add .` ?

`git add .` ajoute **tout** ce qui a changé, y compris des fichiers qui n'ont rien à faire dans le dépôt (`build/`, `.vs/`, rapports). Écrivez plutôt les **noms des fichiers** que vous voulez. Si vous voulez vraiment tout ajouter, lisez d'abord `git status` : tout ce qui est en rouge sera ajouté.

### Si la CI est rouge

1. Cliquez sur *Details* à côté de la croix rouge dans la PR, puis sur l'étape qui a échoué : le message dit quel test a échoué, ou quelle ligne ne compile pas.
2. Reproduisez l'erreur chez vous avec `cmake --build …` et `ctest …`.
3. Corrigez, commitez, `git push`. La CI repart.

## 6. Votre routine de chaque séance

Au **début** :

```bash
git status
git switch main
git pull
```

Pendant le travail, à chaque petite étape terminée : `git status`, `git add <fichiers>`, `git commit -m "…"`.

À la **fin** de la séance, **même si la story n'est pas finie** :

```bash
git status
git push
```

Pourquoi : si votre poste tombe en panne, ou si vous changez d'ordinateur, tout ce qui n'est pas **poussé** est perdu. Un travail poussé sur une branche ne gêne personne.

Pour reprendre votre branche sur un autre poste :

```bash
git fetch origin
git switch feature/us-03-force-brute
```

## 7. Recevoir du code déjà écrit

L'enseignante a préparé des branches dans le dépôt de votre groupe. Voici comment les utiliser. **Vous n'écrivez jamais dessus directement** : vous partez toujours d'une branche à vous.

### 7.1 Les branches `fourni/…` (code fourni à intégrer)

Exemple : la story US-11 fournit une règle déjà écrite sur `fourni/US-11-succes-apres-echecs`.

```bash
git fetch origin
git switch main
git pull
git switch -c feature/us-11-integration
git merge origin/fourni/US-11-succes-apres-echecs
```

**Vous voyez** la liste des fichiers ajoutés. Ensuite, vous faites ce que dit la fiche de la story : ajouter l'appel, compiler, tester, **commiter**, **pousser**, ouvrir la PR.

**Ordre conseillé** : US-11, puis US-13, puis US-14 (chacune utilise la précédente).

### 7.2 Un point de reprise (si vous êtes en retard)

Dites-le **au point de séance** : mieux vaut une story **comprise** qu'une story recopiée. Les points de reprise sont des branches `depart-seance-…`. Pour repartir de l'une d'elles sans perdre votre travail :

```bash
git fetch origin
git switch -c reprise/seance-3bis origin/depart-seance-3bis
```

Dites ensuite à l'enseignante ce que vous faites, avant de pousser.

### 7.3 Une branche `reprise/us-NN` envoyée par l'enseignante

Si l'enseignante vous donne le corrigé d'**une** story, elle l'envoie sur une branche `reprise/us-NN` de votre dépôt. Pour la lire :

```bash
git fetch origin
git switch reprise/us-01
git log --oneline -3
git show --stat HEAD
```

`git show --stat HEAD` liste les fichiers que le commit contient. **Lisez le code, comprenez-le, puis ouvrez une pull request** de `reprise/us-01` vers `main` (comme à l'étape 4.9), pour que votre binôme voisin la relise. Après la fusion : `git switch main`, `git pull`.

## 8. Les conflits : comprendre et résoudre

Un **conflit** apparaît quand deux personnes ont modifié **les mêmes lignes** du même fichier. Git ne peut pas deviner lequel garder : il vous demande de choisir. **Ce n'est pas une erreur grave.**

### Étape 8.1 : le conflit apparaît

Sur GitHub, une PR affiche *This branch has conflicts that must be resolved*. Chez vous, pour le résoudre, sur **votre** branche :

```bash
git switch feature/ma-story
git fetch origin
git merge origin/main
```

**Vous voyez** :

```
Auto-merging README.md
CONFLICT (content): Merge conflict in README.md
Automatic merge failed; fix conflicts and then commit the result.
```

### Étape 8.2 : ce que Git a écrit dans le fichier

```bash
git status
```

**Vous voyez** `You have unmerged paths` et `both modified: README.md`. Ouvrez le fichier : il contient

```
<<<<<<< HEAD
# CyberLog : version A
=======
# CyberLog : version B
>>>>>>> origin/main
```

- Entre `<<<<<<< HEAD` et `=======` : **votre** version.
- Entre `=======` et `>>>>>>>` : la version de **l'autre**.

### Étape 8.3 : choisir et nettoyer

1. **Décidez** : garder votre version, celle de l'autre, ou un mélange des deux.
2. **Supprimez les trois lignes de marqueurs** (`<<<<<<<`, `=======`, `>>>>>>>`) et la version que vous n'avez pas gardée. Il ne doit rester **que le texte final**.
3. Enregistrez, **compilez et testez** (`cmake --build …`, `ctest …`).
4. Terminez :

```bash
git add README.md
git commit
git push
```

Pour `git commit` sans `-m`, Git propose un message de fusion : il convient. Si un éditeur s'ouvre, enregistrez et fermez (dans Vim : `:wq` puis Entrée). La PR devient de nouveau fusionnable.

### Si vous voulez tout annuler

Avant d'avoir fait `git commit` :

```bash
git merge --abort
```

Vous revenez exactement à l'état d'avant la fusion.

### Pour limiter les conflits

Petites branches qui vivent peu de temps ; `git pull` sur `main` chaque matin ; ne pas se partager **le même fichier** au même moment sans se prévenir au point de séance.

## 9. Les revues R1 et R2 : quoi faire avec Git

Une **revue de sprint** (R1, R2) est une présentation à l'enseignante. Avant :

1. **Fusionnez** toutes les PR du sprint (il ne doit plus rester de PR ouverte « presque finie »).
2. Sur `main`, vérifiez que tout compile et que les tests passent :

```bash
git switch main
git pull
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
```

3. Gardez sous la main `git log --oneline --graph --all -15` : il montre l'historique dessiné, utile pour **expliquer** ce que l'équipe a fait.

## 10. La livraison finale

### Étape 10.1 : la vérification

Avant de livrer, **tout le groupe** s'assure que :

- toutes les stories prévues sont fusionnées dans `main` ;
- **aucun test n'est « en attente »** : à la livraison, le **mode strict** refuse tout test en attente ;
- la CI de `main` est **verte** ;
- `git status` sur `main` répond `nothing to commit, working tree clean`.

```bash
git switch main
git pull
git status
```

### Étape 10.2 : l'étiquette de version (`tag`)

Une **étiquette** marque un état précis du projet : `v1.0.0`. **Une seule personne** du groupe la crée (convenez à l'oral de qui), depuis un `main` à jour :

```bash
git switch main
git pull
git tag -a v1.0.0 -m "CyberLog 1.0.0"
git push origin v1.0.0
```

**Attention** : pousser une étiquette qui commence par `v` **lance la publication** automatique (GitHub compile le programme). Ne la poussez donc que quand le groupe est d'accord, et jamais deux fois.

Contrôle : `git tag` affiche `v1.0.0`.

Sur GitHub : *Releases → Draft a new release*, choisissez l'étiquette `v1.0.0`, cliquez sur *Generate release notes*, puis publiez. La publication joint le programme compilé.

### Étape 10.3 : après les soutenances

Quand l'enseignante a publié le corrigé complet sur une branche `corrige-complet` de votre dépôt, vous pouvez le lire :

```bash
git fetch origin
git switch corrige-complet
git log --oneline
git show --stat <numéro du commit de la story>
```

**Ne modifiez pas cette branche.** Pour revenir à votre travail : `git switch main`.

## 11. « J'ai fait une bêtise » : les remèdes

Avant tout : `git status`. Ensuite :

| Situation | Remède |
|---|---|
| J'ai modifié un fichier et je veux **annuler** (pas encore `add`) | `git restore <fichier>` |
| J'ai fait `git add` d'un fichier **par erreur** | `git restore --staged <fichier>` (le fichier sort du carton, ses modifications restent) |
| Le **message** de mon dernier commit est mauvais (pas encore poussé) | `git commit --amend -m "nouveau message"` |
| J'ai commité sur **`main`** au lieu d'une branche (pas encore poussé) | `git branch feature/ma-story`, puis `git reset --hard origin/main`, puis `git switch feature/ma-story` |
| Un commit **déjà fusionné** est mauvais | `git revert <numéro du commit>` : crée un commit qui l'annule. On **n'efface jamais** l'historique partagé. |
| Je dois changer de branche mais j'ai du **travail en cours** | `git stash` (mettre de côté), `git switch …`, plus tard `git stash pop` (reprendre) |
| Je ne retrouve plus un commit | `git reflog` liste tout ce qui s'est passé sur votre poste |
| J'ai ajouté `build/` ou `.vs/` | Ajoutez la ligne au `.gitignore`, puis `git rm -r --cached build/` et un commit |
| J'ai commité un **mot de passe** ou un **jeton** | **Changez-le immédiatement** (le retirer du dépôt ne suffit pas : l'historique le garde) et prévenez l'enseignante |

**`git reset --hard` détruit les modifications non commitées.** Ne l'utilisez que si ce guide vous le demande ou si l'enseignante vous le dit.

**Exemple : annuler un commit déjà fusionné.**

```bash
git switch main
git pull
git revert <numéro du commit>
git push
```

**Vous voyez** : `Revert "…"` en message, et `1 file changed, 4 deletions(-)` par exemple. Si `git push` est refusé parce que `main` est protégé, passez par une branche et une pull request, comme d'habitude.

## 12. Les messages de Git, expliqués

| Message | Ce que ça veut dire | Remède |
|---|---|---|
| `fatal: not a git repository` | Vous n'êtes pas dans le dossier du projet | `cd` vers le dossier cloné |
| `Please tell me who you are` | Git ne connaît pas votre nom et votre e-mail | Étape 2.2 |
| `nothing to commit, working tree clean` | Rien n'a changé depuis le dernier commit | Normal ; vérifiez que vous avez enregistré le fichier |
| `Changes not staged for commit` | Des fichiers modifiés **pas encore** préparés | `git add <fichier>` |
| `Changes to be committed` | Des fichiers préparés pour le prochain commit | `git commit -m "…"` |
| `Your branch is ahead of 'origin/…' by 2 commits` | Vous avez 2 commits **pas encore poussés** | `git push` |
| `Your branch is behind 'origin/…'` | Des commits sont sur GitHub, pas chez vous | `git pull` |
| `rejected … (non-fast-forward)` ou `fetch first` | GitHub contient des commits que vous n'avez pas | `git pull`, résolvez un éventuel conflit, puis `git push` |
| `CONFLICT (content): Merge conflict in …` | Deux modifications sur les mêmes lignes | Partie 8 |
| `Permission denied` ou `403` | Pas de droit sur ce dépôt | Invitation non acceptée, ou mauvais compte : prévenez l'enseignante |
| `You are in 'detached HEAD' state` | Vous avez regardé un commit ancien, hors d'une branche | `git switch main` (vos fichiers ne sont pas perdus) |
| `error: pathspec '…' did not match any file(s)` | Le nom donné n'existe pas (faute de frappe, ou branche pas récupérée) | Relisez le nom ; `git branch -a` ; `git fetch origin` |
| `LF will be replaced by CRLF` | Avertissement Windows sur les fins de ligne | Sans danger ; `git config --global core.autocrlf true` le supprime |
| `error: The branch '…' is not fully merged` | Git ne reconnaît pas votre branche comme fusionnée | Si la PR est *Merged* sur GitHub : `git branch -D <branche>` |

## 13. Aide-mémoire

| Je veux… | Commande |
|---|---|
| savoir où j'en suis | `git status` |
| voir mes modifications | `git diff` |
| voir ce qui partira dans le commit | `git diff --staged` |
| préparer un fichier | `git add <fichier>` |
| faire le commit | `git commit -m "type: message (US-xx)"` |
| voir l'historique | `git log --oneline` |
| l'historique dessiné | `git log --oneline --graph --all -15` |
| lister les branches | `git branch -a` |
| créer une branche et m'y placer | `git switch -c feature/us-NN-sujet` |
| changer de branche | `git switch <branche>` |
| envoyer ma branche (1re fois) | `git push -u origin <branche>` |
| envoyer ensuite | `git push` |
| récupérer les nouveautés sans rien changer | `git fetch origin` |
| mettre `main` à jour | `git switch main` puis `git pull` |
| ranger une branche fusionnée | `git branch -d <branche>` |
| annuler les modifications d'un fichier | `git restore <fichier>` |
| mettre de côté / reprendre | `git stash` / `git stash pop` |
| voir mes dépôts distants | `git remote -v` |
| voir ma configuration | `git config --list` |

## 14. Check-lists à imprimer

**Avant chaque `git commit`** :

- J'ai enregistré mes fichiers dans l'éditeur.
- Le projet **compile** et les tests de **ma** story passent.
- J'ai lu `git status` : je n'ajoute que les fichiers voulus.
- Mon message suit la forme `type: phrase courte (US-xx)`.

**Avant d'ouvrir la pull request** :

- Ma branche est poussée (`git push`).
- J'ai relu mes changements dans l'onglet *Files changed*.
- Aucun test de ma story n'est « en attente ».
- Il n'y a pas de `build/`, `.vs/`, mot de passe ou fichier personnel dans mes commits.
- J'ai désigné un relecteur et l'issue est en *En revue*.

**Avant de fusionner** :

- La PR est **approuvée**.
- La CI est **verte**.
- Je choisis **Squash and merge**, puis **Delete branch**.

**Après la fusion** :

- `git switch main`, `git pull`.
- `git branch -d <ma branche>`.
- L'issue est dans *Terminé* sur le Kanban.

## 15. Glossaire

| Mot | Définition |
|---|---|
| **Branche** | Une ligne de commits parallèle aux autres. |
| **Clone** | Copie complète d'un dépôt GitHub sur votre poste. |
| **CI** | « Intégration continue » : le robot de GitHub qui compile et teste à chaque envoi. |
| **Commit** | Une photo du projet avec un message et un auteur. |
| **Conflit** | Deux modifications des mêmes lignes ; il faut choisir à la main. |
| **Dépôt** (*repository*) | Le projet et tout son historique. |
| **Fusion** (*merge*) | Ajouter le travail d'une branche à une autre. |
| **`HEAD`** | « Vous êtes ici » : le commit sur lequel vous travaillez. |
| **Issue** | Une fiche de tâche sur GitHub (une par user story). |
| **`main`** | La branche principale : toujours verte. |
| **`origin`** | Le nom de la copie GitHub du dépôt. |
| **Pull request** (PR) | Demande de fusion sur GitHub, avec relecture. |
| **Push / Pull** | Envoyer vers GitHub / récupérer depuis GitHub. |
| **Squash and merge** | Fusionner tous les commits d'une PR en un seul sur `main`. |
| **Tag** (étiquette) | Une marque sur un commit important, par exemple `v1.0.0`. |
| **Zone de préparation** (*staging*) | Ce que `git add` a choisi pour le prochain commit. |
