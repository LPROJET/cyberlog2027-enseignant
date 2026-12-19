# Guide enseignant pas à pas : séances, fichiers et commandes (5 janvier au 5 février 2027), version 5

*Document enseignant · version 5 du 17 décembre (après la reconstruction des dépôts) · lot 1 · tu découvres l'école, les étudiants, et tu débutes en C++, CMake, Visual Studio et Git : tout est donc écrit minute par minute, avec le résultat attendu à chaque étape et quoi faire si ça ne marche pas.*

## Comment lire ce guide

- Les durées sont indicatives. Si une étape prend plus de temps, **coupe la suivante, pas la fin de séance**. Chaque jour indique ce qui peut être supprimé sans conséquence.
- **« Tu dis »** : une phrase que tu peux prononcer telle quelle.
- **« Résultat attendu »** : ce que tu dois voir à l'écran. Les sorties du programme sont celles relevées sur Linux ; sous Windows, la présentation de Visual Studio change mais le texte du programme doit être le même.
- **« Si ça ne marche pas »** : la solution de secours.
- Les captures d'écran de Visual Studio ne sont pas fournies : tu les prendras toi-même pendant la répétition (checklist de préparation, étape 9).
- **Git se fait en console** (terminal de Visual Studio : *Affichage → Terminal*). Visual Studio sert à ouvrir le dossier, compiler et lancer.
- Le dépôt étudiant (`cyberlog2027-etudiant`) a 47 tests dont **38 échouent volontairement** (tests « à trous » et code à écrire). Les 5 et 8 janvier, on ne lance que les **4 tests de démonstration** : `tests_unitaires Demo`.

- **Les mercredis (6 et 13 janvier) sont hors projet** : une heure par groupe, avec ton PC pédagogique et le vidéoprojecteur, sans ordinateur étudiant. Internet n'est pas garanti : tous les supports s'ouvrent en local (PDF et quiz HTML).
- **Ce qui a changé depuis la version précédente** : les binômes sont choisis en fin de séance le 5/01 ; le premier test, la mini-leçon Doxygen et le rattrapage Git passent au 8/01 ; le 6/01 est le Scrum récapitulatif ; le 13/01 est la programmation concurrente ; l'organisation GitHub est `2027-2CIEL`.

## Récapitulatif : toutes les séances

| Date | Créneau | Contenu | Fichiers enseignant principaux | Commandes clés | Supports |
|---|---|---|---|---|---|
| Mar. 5/01 | Cours 1 h + séance 2 h | Présentation ; VS, Git, GitHub, TDD, **choix des binômes** | checklist, répétition à blanc, mémo CMake | `git push g23b --all`, `git clone`, `git switch -c` | prêts |
| Mer. 6/01 | Accomp. 1 h | Scrum récapitulatif | supports du 6/01 | aucune | prêts |
| Ven. 8/01 | S1 2 h | Lancement, stories, Doxygen, premier test | cahier S1, guides binômes | dossier de travail, branches `feature/` | prêts |
| Mer. 13/01 | Accomp. 1 h | Programmation concurrente | supports du 13/01 | aucune | prêts |
| Ven. 15/01 | S2 2 h | Sprint 1, revue R1, rétrospective | cahier S2, `grille-revue-R2`, rétrospectives | `git worktree`, `git fetch origin pull/N/head` | prêts (`grille-revue-R1` nouvelle) |
| Mar. 19/01 | Cours 1 h + S3 2 h | Threads, mutex, sémaphore en C++ ; US-05, 06, 11 | cours thread, cahier S3 | `git merge origin/fourni/US-11-…` | prêts (ancien nom du projet corrigé) |
| Mer. 20/01 | Accomp. 1 h | API REST, JWT, OWASP | à revoir | curl, `openssl` | prêts (nouveau lot) |
| Ven. 22/01 | S3 bis 2 h | US-13, `demo_threads`, ThreadSanitizer | cahier S3 bis, fiche d'expériences, fiche TSan | `git merge origin/fourni/US-13-…`, TSan | prêts |
| Mar. 26/01 | Cours 1 h + S4 2 h | Sockets ; US-14, rafale, revue R2 | cours sockets, cahier S4, grille R2, recette | `serveur`, `client`, `rafale` | prêts (`jeu-de-role-guichet-sockets` nouveau) |
| Mer. 27/01 | Accomp. 1 h | Docker en lecture | guide Docker, lot du 27/01 | aucune | prêts (nouveau lot) |
| Ven. 29/01 | S5 2 h | Soutenances | cahier S5, grilles, feuilles de passage | `main:corrige-complet` après les notes | prêts |
| Mar. 2/02 | Bonus 2 h | Récapitulatif, POO | mémo bonus 2/02 | `evolution/poo-regles` | prêts |
| Mer. 3/02 | Accomp. 1 h | IA, n8n | lot du 3/02 | `docker run` n8n (maison) | prêts (nouveau lot) |
| Ven. 5/02 | Bonus 2 h | Docker en autonomie | guides Docker | `docker …`, `bonus/docker-depart` | prêts |

**Règles qui valent pour toutes les séances**

1. Jamais de `git push --force`, de `--mirror`, ni d'étiquette poussée dans les dépôts des groupes.
2. `cyberlog2027-correction` et `cyberlog2027-enseignant` ne sont jamais publics, jamais donnés aux étudiants, et restent dans `LPROJET` (le dépôt `2027-2CIEL/cyberlog2027-etudiant-correction` est une copie privée, à ouvrir aux étudiants seulement après la séance du 5 février).
3. Le corrigé d'une story ne se donne qu'après discussion au point de séance. Le corrigé complet, `bonus/docker-solution` et le wiki enseignant ne sortent qu'à leur date.
4. Les documents de planning et de Gantt ne sont pas modifiés par ce guide.

## Jour 1 : mardi 5 janvier

**Fichiers enseignant à utiliser ce jour-là**

| Fichier | Où | Pour quoi |
|---|---|---|
| `2027-02-checklist-preparation` | 01-enseignant | tout ce qui est à faire avant le 5/01 |
| `2027-04-repetition-a-blanc` | 01-enseignant | se mettre à la place d'un étudiant, la veille (1 h 30) |
| `2027-09-memo-cmake-enseignant` | 01-enseignant | §9 Visual Studio, §10 erreurs fréquentes, §11 démonstration de 10 min |
| `guide-visual-studio`, `guide-poste-pret`, `fiche-survie-git-cmake` | 04-cours | si un étudiant bloque à l'installation |
| `guide-ecrire-des-tests` | 04-cours | contenu du cours TDD de 15 min |
| `2027-07-memo-github-commandes-etudiant`, `2027-12-memo-git-illustre-etudiant` | 04-cours | à donner aux étudiants |
| Questionnaire de présentation | annexe A de ce guide | à imprimer, une feuille par étudiant |
| Fiche Code::Blocks | annexe F de ce guide | pour les étudiants qui préfèrent Code::Blocks |

**Commandes, avant le 5/01 (une fois, depuis le dépôt `cyberlog2027-etudiant`)**

```bash
git remote add g23b https://github.com/2027-2CIEL/cyberlog2027-g23b.git
git remote add g14b https://github.com/2027-2CIEL/cyberlog2027-g14b.git
git push g23b --all
git push g14b --all
git ls-remote --heads g23b
git ls-remote --tags g23b
```

Les deux dépôts doivent être **vides** avant le premier `push`. On pousse seulement les branches : **jamais** `--tags`, `--mirror` ni `--force` (une étiquette `v…` lance la publication, qui échoue tant que des tests sont en attente). La dernière commande doit ne rien afficher. La liste des branches doit en contenir 10 : `main`, 3 `fourni/`, 2 `bonus/`, 4 `depart-seance-`.

**Commandes, pendant la séance** : celles des étudiants sont dans les étapes ci-dessous (`git clone`, `git switch -c`, `git add`, `git commit`, `git push -u origin`). Si un étudiant a l'erreur « Please tell me who you are » : `git config --global user.name "Prénom Nom"` puis `git config --global user.email "adresse"`.

**Commandes, après la séance** : fusionne toi-même une pull request d'entraînement sur GitHub (bouton **Merge pull request**), pour avoir vu le bouton une fois.


### Avant d'arriver (15 min)

- Arriver 20 minutes avant. Vérifier que la salle a des postes avec Visual Studio 2022 ouvrable, Git installé, et un accès à GitHub.
- Avoir imprimé le questionnaire de présentation (une feuille par étudiant) et la liste des étudiants de chaque groupe.
- Ouvrir sur ton poste : la page GitHub de l'organisation `2027-2CIEL`, les dépôts `cyberlog2027-g23b` et `cyberlog2027-g14b` (créés avant, voir la checklist), et le document « Description du projet ».

### Cours commun, 1 h, les deux groupes ensemble

C'est de l'apport théorique, sans codage. Tu ne connais personne : la première moitié crée le contact, la seconde donne du contenu.

| Heure | Durée | Contenu | Ce que tu fais |
|---|---|---|---|
| 0:00 | 8 min | Ta présentation | Trois phrases : ton parcours (vingt ans d'ingénierie Java, formatrice), ce que tu attends d'eux, comment on travaille ici : on pose des questions, on se trompe, on corrige. |
| 0:08 | 10 min | Tour de table et questionnaire | Chacun donne son prénom et un mot sur le C++ ou Git. Distribue le questionnaire (annexe A) : il te donne le niveau de chacun et leur identifiant GitHub. |
| 0:18 | 15 min | Le projet CyberLog | Le scénario : un analyste SOC reçoit des journaux de connexions et veut des alertes. Quatre règles de détection, un rapport, et un serveur qui reçoit des lignes par le réseau. Montre un exemple de ligne de journal. |
| 0:33 | 12 min | Le mini-projet Cyber et la soutenance du 29/01 | Une soutenance individuelle de 10 minutes, sans anglais, sur une page personnelle. On évalue le travail en équipe et ce que chacun a compris, pas la quantité de code. |
| 0:45 | 10 min | La méthode | Un sprint 1 de deux séances et un sprint 2 de trois séances (la S3 bis du 22/01), des binômes, un Scrum Master qui change à chaque séance, deux revues (15/01 et 26/01), un quart d'heure de rétrospective à la fin de chaque sprint. |
| 0:55 | 5 min | Questions | Réponds, puis annonce : « Dans la séance qui suit, on installe tout, on fait un premier commit, et vous choisirez vos binômes. » |

**Tu dis, pour le projet, trois messages simples** : (1) on ne vous demande pas d'écrire beaucoup de code ; (2) on évalue votre manière de travailler en équipe et ce que vous savez expliquer ; (3) vous ne serez jamais seuls : chaque étape a une fiche pas à pas.

**Pour lancer la discussion**, demande : « Qui a déjà utilisé un navigateur, SSH ou un jeu en ligne ? » Tout le monde lève la main : ils ont tous déjà utilisé un réseau, c'est ce que le projet leur fera comprendre.

**Pendant le tour de table, note** : qui est à l'aise, qui n'ose pas parler, qui aide les autres. Cela servira à valider les binômes en fin de séance.

Si tu manques de temps : supprime « La méthode » et dis que tu la présenteras vendredi.

### Pause de 15 minutes entre le cours et la séance

Les étudiants sont déjà membres de l'organisation `2027-2CIEL`. Les invitations à leur **dépôt de groupe** ont été envoyées **avant le 5/01** (checklist). Pendant la pause, ouvre la liste des collaborateurs du dépôt et repère qui n'a pas encore accepté. Si un identifiant est illisible, demande-le à l'oral au début de la séance.

### Séance de 2 h par groupe

Objectif : à la fin, chaque étudiant a cloné le dépôt, compilé, lancé les tests, fait un premier commit qui a atteint GitHub, et **les binômes sont choisis**.

| Heure | Durée | Étape | Détail |
|---|---|---|---|
| 0:00 | 10 min | Accueil | Chacun s'installe, accepte l'invitation à son dépôt de groupe (tu vérifies à l'écran). Rappelle que personne n'est jugé. |
| 0:10 | 30 min | Visual Studio | Cloner, ouvrir, compiler, lancer les tests (étapes ci-dessous). |
| 0:40 | 10 min | Pause | |
| 0:50 | 35 min | Git | Créer une branche, un fichier, un commit, pousser, ouvrir une Pull Request (étapes ci-dessous). |
| 1:25 | 15 min | Cours TDD | Le cycle rouge, vert, refactor, en 15 minutes avec le résumé du cours TDD. |
| 1:40 | 10 min | **Choix des binômes** | Conseils, deux choix par étudiant avec une raison, validation par toi (annexe B). |
| 1:50 | 10 min | Bilan et marge | Chacun dit une chose apprise. Annonce mercredi : Scrum récapitulatif. |

**Si le temps manque** : si l'accès à GitHub ou le clonage prend plus de 25 minutes, saute l'étape Git : elle sera faite au début de la séance du vendredi 8/01 (rattrapage de 10 minutes). **Ne coupe jamais le choix des binômes** : tu en as besoin pour la distribution des stories le 8/01. Il n'y a pas de rattrapage possible le mercredi, la salle n'a pas d'ordinateurs.

#### Étape Visual Studio (0:10)

Tu dis : « On ouvre un dossier, pas un projet : Visual Studio comprend tout seul le fichier CMake. »

1. Ouvrir Visual Studio 2022.
2. Ouvrir un terminal (Git Bash ou terminal de Visual Studio), aller dans un dossier **local, hors OneDrive**, au chemin court (`cd C:\projets`), puis cloner : `git clone https://github.com/2027-2CIEL/cyberlog2027-g23b.git` (ou `g14b`).
3. Dans Visual Studio : *Fichier → Ouvrir → Dossier…* et choisir le dossier `cyberlog2027-g23b`.
4. Attendre : la fenêtre **Sortie**, liste *CMake*, montre la progression. La première fois, c'est long (2 à 3 minutes).
   - Résultat attendu : à la fin, la fenêtre indique que la génération CMake est terminée.
5. Choisir *x64-Release* dans la liste déroulante du haut.
6. *Générer → Tout générer*.
   - Résultat attendu : la compilation se termine sans erreur.
7. Ouvrir le terminal (*Affichage → Terminal*) et lancer les quatre tests de démonstration : `out\build\x64-Release\tests_unitaires.exe Demo` (si le chemin diffère, `dir out\build` aide à le trouver).
   - **Résultat attendu** : quatre tests passent, avec à la fin la ligne `4 tests, 0 en echec`. Sans accent : c'est voulu.
   - Lancé **sans** `Demo`, le programme affiche des tests en échec : c'est normal, c'est le travail à faire.

**Si ça ne marche pas** :

| Symptôme | Solution |
|---|---|
| Le clonage échoue (authentification) | L'étudiant n'a pas accepté l'invitation à son dépôt de groupe. Revérifier l'étape « Accueil ». |
| Visual Studio ne reconnaît pas CMake | Ouvrir *Visual Studio Installer*, charge de travail **Développement Desktop en C++**, composant **Outils CMake C++ pour Windows**. Il faut parfois 10 minutes : passe au binôme suivant. |
| Les tests n'apparaissent pas dans la liste | *Projet → Supprimer le cache et reconfigurer*. |
| Ça ne marche toujours pas | Le binôme regarde l'écran d'un voisin pendant que tu aides : l'objectif du jour est que le groupe avance, pas que chaque poste marche. |

#### Étape Git (0:50)

Tu dis : « Une branche, c'est une copie de travail à vous. On n'écrit jamais directement sur `main`. »

Chaque étudiant fait, dans le terminal, dans le dossier du dépôt :

```
git switch -c entrainement-<prenom>
```

Puis il crée le fichier `docs/equipe/<prenom>.md` avec son prénom et une phrase (par exemple « Je suis X, je suis à l'aise avec ... »), puis :

```
git add docs/equipe/<prenom>.md
git commit -m "docs: présentation de <prenom>"
git push -u origin entrainement-<prenom>
```

- Résultat attendu après le dernier `git push` : une ligne indiquant que la branche est créée sur `origin`, avec un lien pour ouvrir une Pull Request.
- Sur GitHub, ouvrir la page du dépôt : un bandeau jaune propose **Compare & pull request**. L'étudiant clique, décrit en une phrase, et crée la Pull Request.
- Résultat attendu : en bas de la Pull Request, deux contrôles de CI (Linux et Windows) apparaissent, puis passent au vert.

Chaque étudiant a son propre fichier : il n'y aura donc **aucun conflit**. Ne fusionne les Pull Requests qu'après le cours, toi-même, en cliquant **Merge pull request** : tu auras ainsi vu une fois le bouton.

**Si ça ne marche pas** :

| Symptôme | Solution |
|---|---|
| `git commit` demande « Please tell me who you are » | Il faut configurer l'identité. Chaque étudiant tape `git config --global user.name "Prénom Nom"` et `git config --global user.email "adresse"`. |
| `git push` demande un identifiant | La première fois, une fenêtre de connexion GitHub s'ouvre : l'étudiant s'y connecte. |
| `git push` refusé (droits) | L'étudiant n'est pas collaborateur du dépôt : ajoute-le dans *Settings → Collaborators*. |

#### Cours TDD de 15 minutes (1:25)

Au tableau, dessine trois cases : **rouge** (j'écris un test qui échoue), **vert** (j'écris le minimum de code pour qu'il passe), **refactor** (je nettoie sans changer le comportement). Explique un test de démonstration du dépôt : ouvre `tests/test_demo.cpp` et lis le test `HeureUtcDeMinuit`. Tu dis : « Le test dit ce qu'on veut avant de coder. C'est tout. »

Détail complet : document « Cours : concevoir et écrire des tests unitaires, la méthode TDD ».

#### Choix des binômes (1:40), 10 minutes

Tu dis : « Vous allez travailler en binôme pendant tout le projet. Voici six conseils, puis vous choisissez. »

1. **Niveaux voisins, ou un plus à l'aise avec un moins à l'aise** : l'un explique, l'autre apprend, et personne ne s'ennuie.
2. **Communication** : choisir quelqu'un à qui on ose dire « je n'ai pas compris ».
3. **Disponibilité** : mêmes horaires de travail et de transport, pour pouvoir avancer ensemble.
4. **Ami n'est pas toujours efficace** : un bon ami peut être un mauvais coéquipier, et inversement.
5. **Partager le clavier** : on alterne pilote et copilote, pour que les deux écrivent.
6. **Le Scrum Master tourne** : chaque binôme tient ce rôle à son tour.

Chaque étudiant note **deux choix avec une raison**. Tu valides et tu ajustes, selon le questionnaire et ton observation. Pas de trinôme : si un étudiant est absent, son partenaire reste en binôme en attente. Si le choix n'est pas fini, tu l'annonces le 8/01.

### Après la séance (10 min)

- Pour chaque étudiant : écris sur la liste le niveau et une remarque (« à l'aise », « hésite »).
- Note les problèmes techniques rencontrés : ils alimenteront la checklist de vendredi.
- Note la composition définitive des binômes sur la feuille de rotation du Scrum Master (`feuille-rotation-scrum-master-g23b` ou `g14b`).

## Jour 2 : mercredi 6 janvier (accompagnement, 1 h par groupe)

**Fichiers enseignant à utiliser ce jour-là** (supports livrés le 17/12)

| Fichier | Où | Pour quoi |
|---|---|---|
| `diapos-0601-scrum-recapitulatif.pdf` | supports du 6/01 | 19 diapos, plein écran |
| `quiz-scrum-recapitulatif.html` | supports du 6/01 | quiz de 8 questions, projeté ou imprimé |
| `fiche-enseignant-0601-scrum-recapitulatif.pdf` | supports du 6/01 | déroulé, questions à poser, points d'attention |
| `fiche-eleve-scrum-recapitulatif.pdf` | supports du 6/01 | à imprimer : 7 exemplaires par groupe |
| `docs/04-backlog.md`, `2027-00-recapitulatif-et-planning` §3 | dépôt et 01-enseignant | vérifier que le backlog projeté est le même |

**Commandes** : aucune. Pas d'ordinateur étudiant, pas d'Internet nécessaire : ouvre les PDF et le quiz **en local**, la veille, sur le PC de la salle.


Objectif : revoir la méthode Scrum avant le lancement : rôles, backlog, Gantt, rituels, Definition of Done. **Hors projet** : pas d'ordinateur étudiant, pas d'Internet nécessaire. Matériel : ton PC pédagogique, le vidéoprojecteur.

Supports prêts : diapos (19), quiz HTML (8 questions), fiche enseignant, fiche élève.

| Heure | Durée | Contenu | Diapos |
|---|---|---|---|
| 0:00 | 2 min | Accueil, programme | 1–2 |
| 0:02 | 8 min | Scrum en bref : trois rôles, ce qu'on produit, la user story | 3–5 |
| 0:10 | 12 min | Le backlog : sprint 1, sprint 2, bonus, fournie ou codée, les points | 6–9 |
| 0:22 | 8 min | Le Gantt du projet et le Gantt du binôme | 10–11 |
| 0:30 | 11 min | Les rituels : point de séance, fin de séance, revues, rétrospective, GitHub | 12–15 |
| 0:41 | 4 min | Definition of Done | 16 |
| 0:45 | 3 min | La soutenance du 29/01 | 17 |
| 0:48 | 8 min | Quiz de 8 questions, projeté, à main levée | 18 |
| 0:56 | 4 min | Bilan : une chose retenue par étudiant ; remise de la fiche | 19 |

Ouvre les diapos en plein écran et le quiz dans un onglet à part, la veille, sur le PC de la salle. Plan B : la fiche élève imprimée sert de support, et le quiz se fait à l'oral avec sa version imprimable.

Tu dis : « Rien n'est noté aujourd'hui. Vous gardez la fiche pendant tout le projet. »

## Jour 3 : vendredi 8 janvier, séance 1

**Fichiers enseignant à utiliser ce jour-là**

| Fichier | Où | Pour quoi |
|---|---|---|
| `cahier-g23b-s1` ou `cahier-g14b-s1` | 12-cahiers-de-seance | déroulé, tableau d'avancement, **missions et corrigés par binôme**, commandes pour donner un corrigé |
| `guide-g23b-b1` … `guide-g14b-b4` | 02-guides-binomes | ce que chaque binôme doit faire, sur quelle branche, qui relit |
| `suivi-g23b-b1` … `suivi-g14b-b4` | 02-guides-binomes | fiche de suivi de chaque binôme |
| `recapitulatif-livrables-g23b` ou `g14b` | 13-recapitulatifs | ce que tu dois trouver sur GitHub, dans le code, dans les documents |
| `guide-doxygen`, `guide-ecrire-des-tests`, `guide-branches-et-todo` | 04-cours | mini-leçon Doxygen, premier test, branches |
| `docs/stories/US-xx`, `docs/04-backlog.md` | dépôt du groupe | fiches des stories et backlog |
| `backlog-cyberlog-2027-timeperformance.xlsx` | 08-planification | suivi du backlog dans Time Performance |
| `2027-13-memo-points-de-reprise-enseignant` | 01-enseignant | si un binôme est déjà en retard |

**Commandes enseignante, une fois (dossier de travail du groupe)**

```bash
git clone https://github.com/2027-2CIEL/cyberlog2027-g23b.git
cd cyberlog2027-g23b
git config user.name "svetlanapoplavskaya-collab"
git config user.email "366960618+svetlanapoplavskaya-collab@users.noreply.github.com"
git remote add correction https://github.com/LPROJET/cyberlog2027-correction.git
git fetch correction
git remote -v
```

Remplace `g23b` par `g14b` pour l'autre groupe. Le dépôt de correction est **privé** et reste dans `LPROJET` (la copie `etudiant-correction` de `2027-2CIEL` est réservée à la lecture après le 5 février) : ne laisse pas ce dossier sur un poste que les étudiants utilisent. Pendant la séance, pour voir où en est le groupe : `git fetch --all`, `git log --oneline --graph --all -15`.

**Commandes des étudiants (une story, un binôme)**

```bash
git switch main
git pull
git switch -c feature/us-01-<sujet>
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
git add tests/test_journal.cpp
git commit -m "test: premier test de chargement (US-01)"
git push -u origin feature/us-01-<sujet>
```

Branche : `feature/us-NN-sujet` en minuscules, un message `type: ce que ça fait (US-NN)`, une pull request liée à l'issue (`Closes #N`).

**Donner le corrigé d'une story à un binôme bloqué** (après discussion au point de séance, jamais avant) : voir le cahier de séance du binôme, rubrique « Donner le corrigé », et l'annexe D de ce guide.


*Cette séance utilise le dépôt étudiant livré au lot 2 : fiches `docs/stories/US-xx.md`, guide `docs/guides/guide-branches-et-todo.md`, tests « à trous » (`A_COMPLETER();`).*

Objectif : chaque binôme a sa story, sa branche, son premier test rouge puis vert, et son premier commentaire Doxygen. Le Scrum Master du jour : B1.

**Avant la séance** : les étudiants ont lu le guide Doxygen (`docs/guides/guide-doxygen.md`). Rappelle-le par message la veille.

| Heure | Durée | Étape | Détail |
|---|---|---|---|
| 0:00 | 5 min | Accueil | Rappelle les règles : Scrum Master = B1 aujourd'hui, le suivant la séance suivante. |
| 0:05 | 10 min | Rattrapage | Étape Git ou Visual Studio non terminée le 5/01 (si besoin). Sinon : point de séance. |
| 0:15 | 15 min | Le backlog | Rappelle les stories du sprint 1 (US-01 à US-04, US-10), vues le 6/01. Tu es le Product Owner : explique en une phrase pourquoi chaque story a de la valeur. |
| 0:30 | 10 min | Distribution des stories | **Selon le niveau** observé (voir le récapitulatif, section 3) : le binôme le plus à l'aise prend US-03. Chaque binôme crée l'issue correspondante, au nom d'un étudiant du binôme. |
| 0:40 | 10 min | Conception | Chaque binôme lit la fiche de sa story ; **tous ensemble**, complétez les quatre diagrammes de cadrage (cas d'utilisation, exigences, déploiement de la CI, blocs : fichiers `-a-completer.png`). |
| 0:50 | 10 min | Pause | |
| 1:00 | 15 min | **Mini-leçon Doxygen** | `@brief`, `@param`, `@return` sur une fonction, sans générer la documentation. Tu fais un exemple au tableau. |
| 1:15 | 15 min | **Premier test** | Fiche pas à pas ci-dessous. |
| 1:30 | 20 min | Tests de la story | Chaque binôme complète ses tests « à trous » (un cas normal, un cas limite, un cas d'erreur), sur une branche `feature/US-xx-...`, avec un commentaire Doxygen par fonction. |
| 1:50 | 10 min | Bilan | Chaque binôme montre son test rouge, ou vert. Le Scrum Master dit ce qui bloque. |

**Premier test (15 min), fiche pas à pas** :

1. Chaque binôme ouvre `tests/test_demo.cpp`.
2. Il recopie un des tests existants (par exemple `NomsDesNiveaux`) sous un nouveau nom, et change l'attendu pour que le test **échoue** volontairement.
3. Il génère et lance `tests_unitaires.exe` : il voit une ligne `[ECHEC ]` et la ligne finale `... 1 en echec`.
4. Il corrige l'attendu : le test passe, `0 en echec`.
5. Il fait un commit sur sa branche : `git commit -m "test: premier test du binôme"`.

Tu dis : « Vous venez de faire un cycle rouge, vert. C'est tout ce qu'il faut comprendre aujourd'hui. »

Si une partie ne tient pas : coupe « Conception » (passe-la à la séance suivante), puis réduis « Tests de la story ». Ne coupe ni Doxygen ni le premier test.

## Jour 4 : mercredi 13 janvier (accompagnement, 1 h par groupe)

**Fichiers enseignant à utiliser ce jour-là** (supports livrés le 17/12)

| Fichier | Où | Pour quoi |
|---|---|---|
| `diapos-0113-programmation-concurrente.pdf` | supports du 13/01 | 21 diapos |
| `quiz-programmation-concurrente.html` | supports du 13/01 | quiz de 8 questions |
| `cours-programmation-concurrente-corrige.pdf` | supports du 13/01 | cours de 8 pages, déroulé minuté au §8 |
| `fiche-eleve-programmation-concurrente.pdf` | supports du 13/01 | à imprimer |

**Commandes** : aucune. Ouvre les fichiers en local, la veille. Le cours parle de `std::thread` et `std::mutex` : la mise en pratique en C++ est pour le mardi 19/01 et le vendredi 22/01.


Objectif : comprendre la programmation concurrente avant le cours commun du 19/01 et la séance S3 bis du 22/01. **Hors projet** : pas d'ordinateur étudiant, pas d'Internet nécessaire.

Supports prêts : diapos (21), quiz HTML (8 questions), cours corrigé (8 pages), fiche élève.

| Heure | Durée | Contenu | Diapos |
|---|---|---|---|
| 0:00 | 2 min | Accueil, programme | 1–2 |
| 0:02 | 6 min | Pourquoi la concurrence, processus et threads, Fork et Join | 3–5 |
| 0:08 | 8 min | La situation de concurrence (question : « à quel moment le problème apparaît-il ? ») | 6–7 |
| 0:16 | 10 min | Mutex, sémaphore, choisir entre les deux | 8–10 |
| 0:26 | 5 min | Cas CIEL et cybersécurité (TOCTOU) | 11–12 |
| 0:31 | 7 min | Schémas UML et SysML | 13–15 |
| 0:38 | 5 min | Interblocage, famine, attente passive | 16–17 |
| 0:43 | 6 min | Exercices 1 et 3, au tableau puis corrigés | 18–19 |
| 0:49 | 8 min | Quiz de 8 questions | 20 |
| 0:57 | 3 min | Bilan et remise de la fiche | 21 |

Si tu manques de temps : coupe l'exercice 3 (états du sémaphore) ou les schémas ; garde le quiz et le bilan.

Annonce : « Mardi 19/01, on retrouve ces notions dans le code, en C++. Vendredi 22/01, vous les observez avec `demo_threads`. »

## Jour 5 : vendredi 15 janvier, séance 2 (fin du sprint 1)

**Fichiers enseignant à utiliser ce jour-là**

| Fichier | Où | Pour quoi |
|---|---|---|
| `cahier-g23b-s2` ou `cahier-g14b-s2` | 12-cahiers-de-seance | déroulé, missions, corrigés, **commandes pour donner un corrigé** (US-01 à US-04, US-10) |
| `grille-revue-R1` | nouveaux fichiers | grille de revue du sprint 1, 5 min par binôme, avec questions (à valider avant impression) |
| `grille-revue-R2` | 11-soutenance | la grille du sprint 2, pour le 26/01 |
| `docs/08-retrospectives.md` | dépôt du groupe | compte rendu du Scrum Master et grille de rétrospective |
| `recapitulatif-livrables-g23b` ou `g14b` | 13-recapitulatifs | contrôle des livrables du sprint 1 |
| `2027-13-memo-points-de-reprise-enseignant` | 01-enseignant | si une story du sprint 1 n'est pas finie : point de reprise `depart-seance-3` |

**Commandes enseignante**

```bash
cd cyberlog2027-g23b
git fetch --all
git log --oneline --graph --all -15
git log --format='%h %an %s' origin/feature/us-03-force-brute | head
git diff --stat origin/main...origin/feature/us-03-force-brute
```

**Tester la pull request d'un binôme** (second dossier, ton dossier principal reste intact) :

```bash
git worktree add ../g23b-us03 origin/feature/us-03-force-brute
cd ../g23b-us03
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
cd ..
git worktree remove --force g23b-us03
```

Autre moyen : `git fetch origin pull/12/head:pr-12` puis `git switch pr-12` (remplace 12 par le numéro de la pull request), ou `gh pr checkout 12`. Ces deux dernières commandes dépendent de GitHub et n'ont pas été testées ici.

**Fin de séance** : fusion par *Squash and merge* sur GitHub, CI verte (deux coches), puis *Delete branch*. Ne force jamais `main`.


Objectif : toutes les Pull Requests du sprint 1 sont relues et fusionnées, la revue R1 est faite, la rétrospective est faite. Le Scrum Master du jour : B2.

| Heure | Durée | Étape | Détail |
|---|---|---|---|
| 0:00 | 5 min | Accueil | Annonce le plan : codage, revue, rétrospective. |
| 0:05 | 45 min | Codage | Chaque binôme finit sa story. B2 (G14B) écrit le code de US-02, ses tests étant déjà écrits. |
| 0:50 | 10 min | Pause | |
| 1:00 | 30 à 40 min | **Revue R1** | Un binôme à la fois : 5 min pour présenter sa Pull Request, 5 min pour le retour du binôme relecteur (anneau). Tu remplis la grille R1 (`grille-revue-R1`, à imprimer). G23B : 30 min ; G14B : 40 min. |
| 1:40 | 15 min | Rétrospective du sprint 1 | Trois colonnes : ce qui a bien marché, ce qui a moins bien marché, ce qu'on change. Tu remplis la grille de rétrospective. |
| 1:55 | 5 min | Bilan | Annonce mardi 19/01 : cours commun sur threads, mutex et sémaphore, puis la séance S3. Mercredi 20/01 : API REST, JWT, sécurité et OWASP. |

**Rappel de l'anneau (qui relit qui)** :

| Groupe | Relectures |
|---|---|
| G23B | B1 relu par B2, B2 relu par B3, B3 relu par B1 |
| G14B | B1 relu par B2, B2 relu par B3, B3 relu par B4, B4 relu par B1 |

**Tu dis, au début de la revue** : « Ce n'est pas une note. C'est un entraînement à la soutenance : montrer ce qu'on a fait et expliquer pourquoi. »

Pour la grille R1, tu n'écris qu'un niveau de 1 à 4 par critère et une phrase. Les niveaux : 1 = à reprendre, 2 = partiel, 3 = satisfaisant, 4 = très satisfaisant.

## Jour 6 : mardi 19 janvier, cours commun (1 h, G23B + G14B) puis séance S3 (2 h par groupe)

**Cours commun, 1 h : threads, mutex, sémaphore, dans le code en C++.** Le cours théorique a été fait le 13/01 : ici on passe au code.

*Proposition de déroulé, à valider avec toi :*

| Heure | Durée | Contenu |
|---|---|---|
| 0:00 | 5 min | Rappel du 13/01 : race condition, mutex, sémaphore |
| 0:05 | 10 min | `std::thread` et `join()` : lancer 4 threads |
| 0:15 | 10 min | Une data race en code : un compteur sans protection |
| 0:25 | 10 min | `std::mutex` et `std::lock_guard` |
| 0:35 | 10 min | Le sémaphore : en C++17, un compteur, un mutex et une `std::condition_variable` (le sémaphore standard n'existe qu'à partir de C++20) |
| 0:45 | 10 min | QCM |
| 0:55 | 5 min | Annonce : vendredi 22/01, on observe tout cela avec `demo_threads` |

**Fichiers enseignant pour le cours**

| Fichier | Où | Pour quoi |
|---|---|---|
| `cours-thread-mutex-semaphore` | 04-cours | support de cours avec le code (l'ancien nom du projet a été remplacé le 17/12 par « mini-projet Cyber ») |
| `feuille-rotation-scrum-master-g23b` / `g14b` | nouveaux fichiers | rotation du Scrum Master : B3 pour S3 et S3 bis |
| `qcm-sockets-threads.html` | 04-cours | QCM de fin de cours |
| supports du 13/01 | supports du 13/01 | rappel : diapos, fiche élève |

**Commandes** : vérifier la norme C++ du projet avant le cours :

```bash
grep -n "CMAKE_CXX_STANDARD" CMakeLists.txt
```

Le projet est en C++17 : n'utilise pas `std::counting_semaphore` dans le cours.

**Séance S3, 2 h par groupe : début du sprint 2 (US-05, US-06, US-11).**

**Fichiers enseignant**

| Fichier | Où | Pour quoi |
|---|---|---|
| `cahier-g23b-s3` ou `cahier-g14b-s3` | 12-cahiers-de-seance | déroulé, missions, corrigés US-05, US-06, US-11, commandes de corrigé |
| `guide-g23b-b1` … `guide-g14b-b4` | 02-guides-binomes | branche et relecture de chaque binôme |
| `2027-13-memo-points-de-reprise-enseignant` | 01-enseignant | point `depart-seance-3` si le sprint 1 n'est pas terminé |
| `recapitulatif-livrables-g23b` ou `g14b` | 13-recapitulatifs | contrôle de la séance |

**Commandes enseignante**

```bash
cd cyberlog2027-g23b
git fetch origin
git branch -r | grep fourni
git diff --stat main origin/depart-seance-3
git log --oneline -1 origin/depart-seance-3
```

La branche `origin/fourni/US-11-succes-apres-echecs` doit exister.

**Commandes des étudiants : intégrer la branche fournie (US-11)**

```bash
git fetch origin
git switch -c feature/us-11-integration origin/main
git merge origin/fourni/US-11-succes-apres-echecs
git push -u origin feature/us-11-integration
```

**Un binôme est en retard sur le sprint 1** (dis-le au point de séance, puis) :

```bash
git fetch origin
git switch -c reprise/seance-3 origin/depart-seance-3
git push -u origin reprise/seance-3
```

Ouvre ensuite une pull request vers `main`, relue par le binôme suivant. Si le binôme a déjà travaillé sur le fichier, reprends seulement les fichiers manquants, sans écraser son travail :

```bash
git restore --source origin/depart-seance-3 -- src/forcebrute.cpp tests/test_forcebrute.cpp
git add src/forcebrute.cpp tests/test_forcebrute.cpp
git commit -m "chore: reprend forcebrute.cpp du point de reprise (US-03)"
```

`git restore --source` modifie les fichiers **sans les indexer** : le `git add` est obligatoire. N'utilise pas `git cherry-pick`.

## Jour 7 : mercredi 20 janvier (accompagnement, 1 h par groupe)

**API REST, JWT, sécurité et OWASP.** *Hors projet, sans ordinateur étudiant, Internet non garanti. Sujet à faire confirmer par l'équipe pédagogique.*

**Fichiers enseignant**

| Fichier | Où | Pour quoi |
|---|---|---|
| `diapos-2001-api-rest-jwt-securite.pdf` | nouveaux fichiers | 23 diapositives |
| `quiz-2001-api-rest-jwt-securite.html` | nouveaux fichiers | 8 questions, hors ligne |
| `fiche-enseignant-2001-api-rest-jwt` (`.docx`, `.md`, `.pdf`) | nouveaux fichiers | déroulé minuté, démonstrations hors ligne, réponses |
| `fiche-eleve-2001-api-rest-jwt` (`.docx`, `.md`, `.pdf`) | nouveaux fichiers | à imprimer |
| ancien `cours-api-rest-jwt` et `quiz-api-rest-jwt` | supports précédents | **remplacés** par ce lot (Postman remplacé par curl, OWASP fusionné) |

**Commandes** (détail dans la fiche enseignante). Décoder la charge d'un jeton, hors ligne :

```bash
T="<coller le jeton>"
echo "$T" | cut -d. -f2 | tr '_-' '/+' | base64 -d
```

Recalculer la signature d'un jeton (secret d'exemple) :

```bash
printf '%s' "$(echo $T | cut -d. -f1,2)" | openssl dgst -sha256 -hmac 'secret-de-cours' -binary | base64 | tr '+/' '-_' | tr -d '='
```

À essayer à la maison avec le service d'essai DummyJSON (identifiants de test à lire sur `dummyjson.com/docs/auth`) :

```bash
curl -i https://dummyjson.com/products/1
curl -X POST https://dummyjson.com/auth/login -H "Content-Type: application/json" -d '{"username":"<identifiant>","password":"<mot de passe>"}'
curl https://dummyjson.com/auth/me -H "Authorization: Bearer <accessToken>"
```

**À contrôler par toi** : DummyJSON n'a pas pu être ouvert depuis mon environnement ; OWASP A05 à A07 viennent de ma connaissance de la liste 2025.

## Jour 8 : vendredi 22 janvier, séance S3 bis (2 h par groupe)

Objectif : US-13 intégrée, fiche d'expériences remplie (prédire puis observer), ThreadSanitizer lu, diagramme des threads. **À vérifier : JPO VIP ce jour-là.**

| Heure | Durée | Étape |
|---|---|---|
| 0:00 | 10 min | Point de séance |
| 0:10 | 40 min | US-13 : intégrer la branche fournie, `demo_threads`, **prédire puis observer** |
| 0:50 | 30 min | **ThreadSanitizer** : lire la sortie, avec et sans mutex (annexe G) |
| 1:20 | 20 min | Les autres binômes : fiche d'expériences, Doxygen, diagramme |
| 1:40 | 20 min | Fusions, Kanban, compte rendu |

**Fichiers enseignant**

| Fichier | Où | Pour quoi |
|---|---|---|
| `cahier-g23b-s3bis` ou `cahier-g14b-s3bis` | 12-cahiers-de-seance | déroulé, missions, corrigés, commandes |
| `guide-threads-mutex-semaphore` | 04-cours | **fiche d'expériences** (à imprimer) : compteur sans et avec mutex, parking à 2 places, section ThreadSanitizer |
| `fiche-threadsanitizer-enseignant.pdf`, `sortie-tsan-demo_threads.txt` | supports du 17/12 | option A et option B, voir l'annexe G |
| `2027-13-memo-points-de-reprise-enseignant` | 01-enseignant | point `depart-seance-3bis` |

**Commandes des étudiants : intégrer US-13 et lancer la démonstration**

```bash
git fetch origin
git switch -c feature/us-13-integration origin/main
git merge origin/fourni/US-13-threads-mutex-semaphore
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
build\demo_threads.exe
```

Avec Visual Studio, l'exécutable est dans `out\build\x64-Release\`. Résultat attendu : « Avec mutex » vaut toujours 400000, « Sans protection » est souvent plus petit, le parking dure environ 600 ms.

**Commandes enseignante** : intégrer US-13 pour une démonstration, ou donner le point de reprise.

```bash
git fetch origin
git switch -c reprise/seance-3bis origin/depart-seance-3bis
git push -u origin reprise/seance-3bis
```

ThreadSanitizer : annexe G (option A : sortie préparée ; option B : en direct sous Linux ou WSL).

## Jour 9 : mardi 26 janvier, cours commun (1 h, G23B + G14B) puis séance S4 (2 h par groupe)

**Cours commun, 1 h : les sockets.** *Le jeu de rôle « guichet » (20 minutes, sans ordinateur) est décrit dans le fichier ci-dessous.*

**Fichiers enseignant pour le cours**

| Fichier | Où | Pour quoi |
|---|---|---|
| `cours-sockets-complet` | 04-cours | cours général, sans programmation |
| `cours-sockets-resume` | 04-cours | cours C++ de 25 min avant de découvrir le serveur fourni |
| `qcm-sockets-threads.html` | 04-cours | QCM |
| `jeu-de-role-guichet-sockets` (`.docx`, `.md`, `.pdf`) | nouveaux fichiers | déroulé, correspondance salle/réseau, cartes de rôle à découper |

**Séance S4, 2 h par groupe : fin du sprint 2.**

| Heure | Durée | Étape |
|---|---|---|
| 0:00 | 10 min | Point de séance |
| 0:10 | 40 min | US-14 : serveur, client, `rafale 4 20000` ; `serveur` contre `serveur_sans_mutex` |
| 0:50 | 20 min | **Revue R2** (non notée) : 5 min par binôme |
| 1:10 | 20 min | Doxygen sans avertissement ; dossier de conception |
| 1:30 | 30 min | Recette en Release, rétrospective du sprint 2, début de la page personnelle ; **annonce l'ordre de passage du 29/01** |

**Fichiers enseignant**

| Fichier | Où | Pour quoi |
|---|---|---|
| `cahier-g23b-s4` ou `cahier-g14b-s4` | 12-cahiers-de-seance | déroulé, missions, corrigés US-14, commandes |
| `grille-revue-R2` | 11-soutenance | à imprimer, une par binôme |
| `fiche-exploitation-serveur` | 11-soutenance | à imprimer |
| `06-cahier-recette` et `06-cahier-recette-corrige` | 07-recette | la recette à jouer en Release, et son corrigé |
| `page-personnelle-modele` | 11-soutenance | modèle de la page personnelle |
| `feuille-de-passage-g23b` ou `g14b` | 11-soutenance | à remplir avec l'ordre de passage |
| `guide-serveur-tcp` | 04-cours | fiches d'expériences du serveur |

**Commandes des étudiants : intégrer US-14 et lancer le serveur**

```bash
git fetch origin
git switch -c feature/us-14-integration origin/main
git merge origin/fourni/US-14-serveur-tcp
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
```

Terminal 1 : `build\serveur.exe 5000 4`. Terminal 2 : `build\client.exe` (adresse `127.0.0.1`, port 5000). Rafale : `build\rafale.exe 4 20000 5000`. Résultat attendu avec le mutex : `STATS requetes=80005`. Avec `serveur_sans_mutex` : un total inférieur, variable.

Pare-feu Windows : autoriser `serveur.exe` pour les réseaux privés, tester avec `127.0.0.1`. Si le port est occupé : `serveur 5001`.

**Commandes enseignante** : point de reprise et corrigé.

```bash
git fetch origin
git switch -c reprise/seance-4 origin/depart-seance-4
git push -u origin reprise/seance-4
```

Fin de séance : fusions, CI verte, puis vérifie que les pages personnelles sont commencées. Ne publie pas `corrige-complet` avant le 29/01.

## Jour 10 : mercredi 27 janvier (accompagnement, 1 h par groupe)

**Docker, en lecture.** *Hors projet, sans ordinateur étudiant. Prépare la séance bonus autonome du 5/02.*

**Fichiers enseignant**

| Fichier | Où | Pour quoi |
|---|---|---|
| `2027-15-seance-docker-guide-enseignant` | 01-enseignant | guide de la séance bonus : ce qui est préparé, essayé, les risques |
| `2027-14-seance-docker-guide-etudiant` | 04-cours | guide pas à pas des étudiants (pour le 5/02) |
| `diapos-2701-docker.pdf` | nouveaux fichiers | 20 diapositives |
| `quiz-2701-docker.html` | nouveaux fichiers | 8 questions, hors ligne |
| `fiche-enseignant-2701-docker`, `fiche-eleve-2701-docker` (`.docx`, `.md`, `.pdf`) | nouveaux fichiers | déroulé ; fiche élève avec toutes les commandes |

**Commandes** : aucune ce jour-là. Pour la séance du 5/02, voir le jour 14.

## Jour 11 : vendredi 29 janvier, séance S5 : soutenances (2 h par groupe)

Soutenances individuelles de 10 minutes, en français, sans anglais. G23B : 6 étudiants, 60 min. G14B : 8 étudiants, 80 min.

**Fichiers enseignant**

| Fichier | Où | Pour quoi |
|---|---|---|
| `cahier-s5-soutenances` | 12-cahiers-de-seance | déroulé d'un passage, banque de questions par story, questions transversales |
| `feuille-de-passage-g23b`, `feuille-de-passage-g14b` | 11-soutenance | à afficher |
| `grille-soutenance` | 11-soutenance | une par étudiant |
| `page-personnelle-modele` | 11-soutenance | pages personnelles |
| `recapitulatif-livrables-g23b` ou `g14b` | 13-recapitulatifs | contrôle des livrables |

**Avant le premier passage** : poste prêt (`cyberlog`, `serveur`, `client`, `rafale`, dépôt du groupe ouvert), chronomètre, pages personnelles accessibles.

**Commandes pour lancer les démonstrations**

```bash
cd cyberlog2027-g23b
git fetch origin
git switch main
git pull
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
build\cyberlog.exe <fichier de logs>
```

**Après la dernière soutenance et les notes (jamais avant)** : publier le corrigé complet.

```bash
cd cyberlog2027-correction
git push https://github.com/2027-2CIEL/cyberlog2027-g23b.git main:corrige-complet
git push https://github.com/2027-2CIEL/cyberlog2027-g14b.git main:corrige-complet
git ls-remote https://github.com/2027-2CIEL/cyberlog2027-g23b.git corrige-complet
```

**Attention : l'historique du dépôt de correction est signé du compte personnel.** Le publier dans `2027-2CIEL` y ferait apparaître cette identité. Avant de pousser, réécris l'historique avec l'identité du compte professionnel (comme pour les autres dépôts), ou renonce à ce commit. Voir l'annexe H.

## Jour 12 : mardi 2 février, séance bonus : récapitulatif et ouverture POO (2 h, facultatif)

Séance facultative, non notée, animée par toi, sans codage des étudiants. **À vérifier : évaluation STI du 1er au 3/02.**

**Fichiers enseignant**

| Fichier | Où | Pour quoi |
|---|---|---|
| `2027-08-seance-bonus-recapitulatif-2-fevrier` | 01-enseignant | déroulé, questions de révision et réponses, commandes Git, démonstration |

**Commandes avant la séance**

```bash
cd cyberlog2027-correction
git fetch origin
git branch -r
git switch evolution/poo-regles
ctest --test-dir build -C Release --output-on-failure
git switch main
```

Résultat attendu : 83 tests, 0 en échec. Compile d'abord sur le poste de la salle : la branche n'a été compilée que sous Linux.

**Publier la branche dans les dépôts des groupes (après les soutenances)**

```bash
git switch evolution/poo-regles
git push https://github.com/2027-2CIEL/cyberlog2027-g23b.git evolution/poo-regles
git push https://github.com/2027-2CIEL/cyberlog2027-g14b.git evolution/poo-regles
git switch main
git ls-remote https://github.com/2027-2CIEL/cyberlog2027-g23b.git evolution/poo-regles
```

Même avertissement d'identité que le jour 11 (annexe H).

## Jour 13 : mercredi 3 février (accompagnement, 1 h par groupe)

**IA, IA agentique, orchestration, outils gratuits, n8n.** *Hors projet, sans ordinateur étudiant. Pendant la semaine d'évaluation STI : à vérifier.*

**Fichiers enseignant**

| Fichier | Où | Pour quoi |
|---|---|---|
| `diapos-0302-ia-agentique-n8n.pdf` | nouveaux fichiers | 19 diapositives |
| `quiz-0302-ia-agentique-n8n.html` | nouveaux fichiers | 8 questions, hors ligne |
| `fiche-enseignant-0302-ia-agentique-n8n`, `fiche-eleve-0302-ia-agentique-n8n` (`.docx`, `.md`, `.pdf`) | nouveaux fichiers | déroulé, ce qui a été vérifié sur le web, commandes |

**Commandes** (à essayer chez toi, avec Docker installé) :

```bash
docker volume create n8n_data
docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

Puis `http://localhost:5678`. Arrêt : `Ctrl+C`. Effacer les données : `docker volume rm n8n_data`.

## Jour 14 : vendredi 5 février, séance bonus Docker (2 h, en autonomie)

**Fichiers enseignant**

| Fichier | Où | Pour quoi |
|---|---|---|
| `2027-15-seance-docker-guide-enseignant` | 01-enseignant | avant, pendant, après la séance |
| `2027-14-seance-docker-guide-etudiant` | 04-cours | guide pas à pas des étudiants |

**Avant la séance, sur un poste du lycée, avec un compte étudiant**

```bash
docker --version
docker compose version
docker run --rm hello-world
docker pull ubuntu:24.04
```

Les droits d'administrateur, WSL2 et le pare-feu sont les trois risques. Teste aussi l'installation du compilateur pendant `docker build` : un proxy peut la bloquer.

**Publier la branche de départ (après le 2/02)**

```bash
cd cyberlog2027-correction
git push https://github.com/2027-2CIEL/cyberlog2027-g23b.git bonus/docker-depart
git push https://github.com/2027-2CIEL/cyberlog2027-g14b.git bonus/docker-depart
git ls-remote https://github.com/2027-2CIEL/cyberlog2027-g23b.git bonus/docker-depart
```

Même avertissement d'identité (annexe H). **Ne publie pas** `bonus/docker-solution` avant la fin de la séance. Chaque binôme crée sa branche `feature/docker-g23b-b2` (groupe et binôme).

**Nettoyage après la séance, sur les postes**

```bash
docker compose down
docker rm -f serveur sm
docker image prune
docker system df
```

## Annexe A : questionnaire de présentation (à imprimer)

| Question | Réponse |
|---|---|
| Prénom | |
| Identifiant GitHub (obligatoire) | |
| Niveau en C++ | 1 jamais vu · 2 quelques exercices · 3 je sais écrire une classe · 4 à l'aise |
| Git et GitHub | jamais vu · vu en cours · utilisé sur un projet |
| Visual Studio | jamais · un peu · j'utilise souvent |
| Dans un groupe, je suis plutôt | à l'écoute · je propose des idées · j'aime organiser |
| Une chose que je voudrais savoir faire à la fin | |

## Annexe B : constituer les binômes (fin de la séance du 5/01)

1. Classe les étudiants en trois niveaux avec le questionnaire et ton observation du matin.
2. Donne les six conseils (étape « Choix des binômes ») et laisse chacun noter deux choix avec une raison.
3. Valide d'abord les binômes évidents (deux étudiants qui travaillent déjà ensemble et ont un niveau voisin).
4. Pour les autres, associe un niveau 3 ou 4 avec un niveau 2, jamais un niveau 1 avec un niveau 4.
5. Pas de trinôme : G23B a 6 étudiants (3 binômes), G14B en a 8 (4 binômes). Si un étudiant est absent, son partenaire reste en binôme en attente.
6. Écris la composition sur la feuille de rotation du Scrum Master (`feuille-rotation-scrum-master-g23b` ou `g14b`, à imprimer).
7. Si le choix n'est pas terminé, annonce les binômes le vendredi 8/01.

## Annexe C : si un étudiant demande...

| Question | Réponse |
|---|---|
| Pourquoi on n'écrit pas plus de code ? | « On évalue comment vous travaillez et ce que vous comprenez. Vous écrirez moins de code, mais il sera testé et documenté. » |
| C'est quoi une branche ? | Une copie de travail qui ne touche pas `main`. On la fusionne quand elle est relue. |
| Pourquoi mon commit n'apparaît pas sur GitHub ? | Il manque `git push`. Le commit est local tant qu'on ne l'a pas poussé. |
| La CI est rouge, qu'est-ce que je fais ? | Cliquer sur **Details** à côté de la croix rouge, lire la dernière ligne en rouge : c'est l'erreur. Si l'étudiant ne comprend pas, demande-lui de te la lire à voix haute. |
| Je dois utiliser Code::Blocks ? | Non : on utilise Visual Studio 2022 dans ce projet. |
| Je ne comprends pas le C++ | Normal : le dépôt contient le code déjà écrit autour de votre story. Lis les tests, ils disent ce qu'il faut faire. |
| Qu'est-ce que je dois faire si je suis en retard ? | Le rattrapage se fait au début de la séance suivante (rattrapage de 10 minutes) ou en S3 bis. Préviens le Scrum Master du binôme. |
| Est-ce que je serai noté sur le code des autres ? | Non : à la soutenance, la démonstration porte sur le code que tu as écrit. Pour le code fourni (sockets, threads), on te demande de l'expliquer. |

Si tu ne sais pas répondre : « Bonne question, je regarde et je te réponds à la prochaine séance. » C'est une réponse professionnelle.

## Annexe D : commandes de l'enseignante, référence

**Dossier de travail d'un groupe** (une fois ; voir le jour 3). **Voir où en est un groupe** :

```bash
git fetch --all
git branch -r
git log --oneline --graph --all -15
```

**Regarder le travail d'un binôme, qui a modifié quoi** :

```bash
git log --oneline origin/main..origin/feature/us-05-hors-horaires
git diff --stat origin/main...origin/feature/us-05-hors-horaires
git log --format='%h %an %s' origin/feature/us-05-hors-horaires | head
git blame -s src/regles.cpp | head -20
git shortlog -sn origin/main
```

**Trouver et lire le corrigé d'une story** (dans un clone du dépôt de correction) :

```bash
git log --oneline --grep "US-03"
git show --stat <numéro du commit>
git show <numéro du commit>:src/forcebrute.cpp
```

**Comparer le travail d'un binôme au corrigé** (dans le dossier de travail du groupe, remote `correction` ajouté) :

```bash
git diff --stat origin/feature/us-03-force-brute correction/main -- src/forcebrute.cpp tests/test_forcebrute.cpp
git diff origin/feature/us-03-force-brute correction/main -- src/forcebrute.cpp
```

Les deux historiques n'ont aucun ancêtre commun : Git le signale au `fetch`, c'est normal. Seul `git diff` entre fichiers a un sens.

**Donner le corrigé d'une story à un binôme bloqué** (US-03 en exemple) :

```bash
git log --oneline -1 "correction/main^{/US-03}"
git switch -c reprise/us-03 origin/main
git restore --source "correction/main^{/US-03}" -- src/forcebrute.cpp tests/test_forcebrute.cpp
git add src/forcebrute.cpp tests/test_forcebrute.cpp
git commit -m "feat: détecter la force brute, version simple (US-03)"
git push -u origin reprise/us-03
```

Fichiers par story : US-01 et US-02 `journal`, US-03 `forcebrute`, US-04 et US-05 `regles`, US-06 à US-08 `analyse` et `rapport`, US-13 `compteur`, `semaphore`, `parallele`, US-14 `serveur`, `client`, `rafale`. La liste complète est au §9 du mémo `2027-06-memo-github-commandes-par-depot`. Pour US-06, le commit du corrigé contient aussi US-07 et US-08.

**Cas d'assistance fréquents**

| L'étudiant dit | Tu tapes | Solution |
|---|---|---|
| « Mes fichiers ont disparu » | `git status`, `git reflog` | `git switch -c sauvetage <commit>` |
| « J'ai commité sur `main` » | `git log --oneline -3` | `git branch feature/us-NN-sujet`, `git reset --hard origin/main`, `git switch feature/us-NN-sujet` (si non poussé) |
| « Git refuse de changer de branche » | `git status` | `git stash`, changer de branche, `git stash pop` |
| « Push refusé » | `git status` | `git pull --rebase`, puis `git push` |
| « Conflit, je suis perdu » | `git diff --name-only --diff-filter=U` | résoudre fichier par fichier, ou `git merge --abort` |
| « J'ai poussé un mot de passe » | — | révoquer le secret **tout de suite** côté service |

**Où est le détail** : mémo `2027-06-memo-github-commandes-par-depot` (§8 assistance, §9 corrigé), mémo `2027-13-memo-points-de-reprise-enseignant` (points de reprise).

## Annexe E : commandes des étudiants, référence

Dans l'ordre d'une story :

```bash
git switch main
git pull
git switch -c feature/us-NN-sujet
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
git status
git add <les fichiers de la story>
git commit -m "type: ce que ça fait (US-NN)"
git push -u origin feature/us-NN-sujet
```

Puis une pull request liée à l'issue (`Closes #N`), relue par le binôme suivant. Fusion par *Squash and merge* si la relecture est approuvée et si la CI est verte (deux coches).

**Point de reprise** (seulement après l'avoir dit au point de séance) :

```bash
git fetch origin
git switch -c reprise/seance-3bis origin/depart-seance-3bis
git push -u origin reprise/seance-3bis
```

**Règles** : aucun commit direct sur `main` ; pas de `git add .` sans avoir lu `git status` ; aucun secret dans le dépôt ; un fichier partagé (`src/regles.cpp`, `CMakeLists.txt`) modifié : on prévient au point de séance. Détail : `2027-07-memo-github-commandes-etudiant`.

## Annexe F : Code::Blocks (enseignante et étudiants)

Visual Studio 2022 reste l'outil de référence. Code::Blocks est toléré pour ceux qui le préfèrent. La fiche d'une page à donner aux étudiants est `fiche-codeblocks-cyberlog.pdf`.

**Ce que tu dois savoir (enseignante)**

1. Le `CMakeLists.txt` accepte MinGW : `-Wall -Wextra` hors MSVC, Winsock lié par `ws2_32` sous Windows, `find_package(Threads)`.
2. Code::Blocks n'ouvre pas un `CMakeLists.txt` : on génère le projet dans `build/`.
3. Le compilateur doit être en mode posix, sinon `std::thread` et `std::mutex` ne compilent pas (US-13, US-14).
4. La CI Windows utilise MSVC (`/W4`) : un code sans avertissement chez l'étudiant peut en avoir sur GitHub. La CI fait foi.
5. ThreadSanitizer n'existe pas avec MinGW (annexe G).
6. Le `.gitignore` actuel ne protège pas les fichiers Code::Blocks : le patch `proposition-gitignore-codeblocks.patch` ajoute `*.cbp`, `*.layout`, `*.depend`, `*.workspace`, `bin/`, `obj/`. Il n'est pas appliqué.

**Commandes, enseignante : vérifier un poste de la salle avant le 5/01**

```bash
cmake --version
g++ -v
git --version
cmake -S . -B build -G "CodeBlocks - MinGW Makefiles" -DCMAKE_BUILD_TYPE=Release
cmake --build build
build\tests_unitaires.exe Demo
```

Attendus : `g++ -v` affiche `Thread model: posix` ; la dernière commande affiche `4 tests, 0 en echec`. Je n'ai pas pu les essayer sous Windows.

**Appliquer le patch du `.gitignore`** (si tu valides ; dans le dépôt étudiant, sur une branche) :

```bash
git apply proposition-gitignore-codeblocks.patch
git add .gitignore
git commit -m "chore: ignorer les fichiers Code::Blocks"
```

**Commandes, étudiants** :

```bash
cd C:\projets
git clone https://github.com/2027-2CIEL/cyberlog2027-g23b.git
cd cyberlog2027-g23b
cmake -S . -B build -G "CodeBlocks - MinGW Makefiles" -DCMAKE_BUILD_TYPE=Release
```

Puis *File → Open*, `build\CyberLog.cbp`, *Build → Build*, et `build\tests_unitaires.exe Demo`. Ne jamais créer le projet à la racine du dépôt. Si un nouveau `.cpp` n'apparaît pas, relancer la commande `cmake -S . -B build ...`.

## Annexe G : ThreadSanitizer, option A et option B (enseignante et étudiants)

ThreadSanitizer (TSan) surveille les accès mémoire d'un programme compilé avec `-fsanitize=thread -g`. Il signale une **data race** : deux threads, une même variable, au moins une écriture, aucun mutex. Il la détecte même quand le résultat est juste par chance. Le moment prévu : S3 bis, de 0:50 à 1:20. La fiche complète est `fiche-threadsanitizer-enseignant.pdf`.

**Résultat obtenu ici (Linux, g++ 13.3, branche `fourni/US-13`, `demo_threads`)** : sans protection, 309 979 au lieu de 400 000 et 2 alertes à la ligne 27 ; avec mutex, 400 000 et aucune alerte ; parking à 2 places, 601 ms, aucune alerte.

### Option A : sortie préparée (aucun réseau, aucun Linux)

**Enseignante**

1. Ouvre `sortie-tsan-demo_threads.txt` sur le PC de la salle, la veille, et vérifie qu'il s'affiche bien au vidéoprojecteur.
2. Projette-le, ou imprime-le : un exemplaire par binôme.
3. Montre les quatre repères : `WARNING: ThreadSanitizer: data race`, `Read of size 4 … by thread T2`, `Previous write … by thread T1`, la ligne `demo_threads.cpp:27`.

**Étudiants** : ils lisent la sortie imprimée. Questions : quelle ligne est en cause ? Quels threads se battent ? Pourquoi la démonstration avec mutex ne produit-elle aucune alerte ? La CI GitHub montre le côté « avec mutex » : onglet *Checks* de la pull request, job `threads-sanitizer`, étape « Tests des threads » (elle reste verte).

### Option B : en direct sous Linux ou WSL

**Enseignante**

```bash
git clone https://github.com/2027-2CIEL/cyberlog2027-g23b.git
cd cyberlog2027-g23b
git fetch origin
git switch -c essai-tsan origin/fourni/US-13-threads-mutex-semaphore
cmake -S . -B build-tsan -DCMAKE_BUILD_TYPE=Debug -DCMAKE_CXX_FLAGS="-fsanitize=thread -g"
cmake --build build-tsan --target demo_threads
./build-tsan/demo_threads
```

Le code de sortie est 66 si TSan a trouvé des data races : `echo $?`. Pour les tests de threads sur une branche où US-13 est intégrée, comme le fait la CI :

```bash
cmake --build build-tsan
./build-tsan/tests_unitaires Parallele
./build-tsan/tests_unitaires Mutex
./build-tsan/tests_unitaires Semaphore
./build-tsan/tests_unitaires Protocole
```

Pas de Linux ? Sous Windows 10 ou 11, installe WSL (`wsl --install` dans un terminal administrateur), puis dans Ubuntu : `sudo apt update` et `sudo apt install -y g++ cmake git`. Cette installation n'a pas été essayée ici.

**Étudiants (facultatif, chez eux, Linux ou WSL)** : sur la branche de leur story, avec le même `cmake -S . -B build-tsan …` puis `cmake --build build-tsan` et `./build-tsan/tests_unitaires Mutex`. Ils doivent obtenir **aucun avertissement** avec `CompteurProtege`.

**Pièges** : TSan ralentit le programme, donc jamais pour les mesures de performance ; `-g` est nécessaire pour avoir les lignes ; sur certains noyaux, si TSan affiche « unexpected memory mapping », `sudo sysctl vm.mmap_rnd_bits=28` règle le plus souvent le problème (non rencontré ici). Sous Visual Studio et MinGW, TSan n'est pas disponible à ma connaissance : d'où l'option A pour la salle.

**Ce qui est vérifié** : `demo_threads` compilé avec TSan et lancé sous Linux. **Ce qui ne l'est pas** : les tests `tests_unitaires` avec TSan (la branche `fourni/US-13` seule ne se lie pas, car elle n'a pas le reste du projet), WSL, et un poste Windows.

## Annexe H : points à régler avant d'utiliser ce guide

1. **Identité de l'historique du dépôt de correction.** Les commits de `cyberlog2027-correction` sont signés du compte personnel. Les publier dans `2027-2CIEL` (`corrige-complet`, `evolution/poo-regles`, `bonus/docker-depart`) y ferait apparaître ce compte privé. À décider : réécrire l'historique avec l'identité du compte professionnel avant publication (comme pour les dépôts étudiants), ou ne pas publier.
2. **Nom de l'organisation.** Dans la version classe (`14-classe-2CIEL`), les dépôts de groupe sont dans `2027-2CIEL` ; le dépôt de correction reste dans `LPROJET`.
3. **Cahier S1 et guide** : alignés le 17/12 (accueil 5, rattrapage 10, backlog 15, distribution 10, conception 10, pause 10, Doxygen 15, premier test 15, tests de la story 20, bilan 10).
4. **Fichiers fabriqués le 17/12, à valider** : `grille-revue-R1`, `jeu-de-role-guichet-sockets`, `feuille-rotation-scrum-master-g23b` et `g14b`, et les lots des 20/01, 27/01, 3/02. Aucun n'a été essayé en salle. Les grilles et feuilles ne remplacent aucun document officiel.
5. **Cours thread** : corrigé le 17/12 (ancien nom du projet remplacé). Les durées du tableau de résultats viennent d'un programme de démonstration : à remesurer en salle.
6. **Lettres des cas de reprise.** Les mémos `2027-06` et `2027-13` n'appellent pas « cas A » la même situation : ce guide décrit les gestes par leur action.
7. **Rien n'a été essayé sur GitHub** ni sous Windows depuis cet environnement.

## Annexe I : liste des fichiers fabriqués le 17 décembre

| Fichier | Formats | Séance |
|---|---|---|
| `grille-revue-R1` | docx, md, pdf | 15/01 |
| `feuille-rotation-scrum-master-g23b`, `-g14b` | docx, md, pdf | 8/01 à 26/01 |
| `jeu-de-role-guichet-sockets` | docx, md, pdf | 26/01 |
| `diapos-2001-api-rest-jwt-securite` | pdf | 20/01 |
| `quiz-2001-api-rest-jwt-securite` | html | 20/01 |
| `fiche-enseignant-2001-api-rest-jwt`, `fiche-eleve-2001-api-rest-jwt` | docx, md, pdf | 20/01 |
| `diapos-2701-docker`, `quiz-2701-docker` | pdf, html | 27/01 |
| `fiche-enseignant-2701-docker`, `fiche-eleve-2701-docker` | docx, md, pdf | 27/01 |
| `diapos-0302-ia-agentique-n8n`, `quiz-0302-ia-agentique-n8n` | pdf, html | 3/02 |
| `fiche-enseignant-0302-ia-agentique-n8n`, `fiche-eleve-0302-ia-agentique-n8n` | docx, md, pdf | 3/02 |
| `fiche-codeblocks-cyberlog` | docx, md, pdf | 5/01 et après |
| `fiche-threadsanitizer-enseignante` | docx, md, pdf | 22/01 |
| `guide-enseignante-pas-a-pas-v5` | docx, md, pdf | tout |

Les **commandes** de tous ces documents sont dans des blocs de code : elles se copient depuis le Word ou le Markdown (le PDF est pour l'impression).
