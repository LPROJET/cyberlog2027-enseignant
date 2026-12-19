# Guide pas à pas : du mardi 5 au vendredi 15 janvier 2027

> **Remplacé le 17/12 par le guide pas à pas v5** (`guide-enseignante-pas-a-pas-v5`), qui couvre du 5/01 au 5/02, avec les mercredis, les fichiers à ouvrir et des commandes copiables. Ce guide reste pour mémoire : le déroulé de S1 y est ancien.


*Document enseignant · lot 1 · tu découvres l'école, les étudiants, et tu débutes en C++, CMake, Visual Studio et Git : tout est donc écrit minute par minute, avec le résultat attendu à chaque étape et quoi faire si ça ne marche pas.*

## Comment lire ce guide

- Les durées sont indicatives. Si une étape prend plus de temps, **coupe la suivante, pas la fin de séance**. Chaque jour indique ce qui peut être supprimé sans conséquence.
- **« Tu dis »** : une phrase que tu peux prononcer telle quelle.
- **« Résultat attendu »** : ce que tu dois voir à l'écran. Les sorties du programme sont celles relevées sur Linux ; sous Windows, la présentation de Visual Studio change mais le texte du programme doit être le même.
- **« Si ça ne marche pas »** : la solution de secours.
- Les captures d'écran de Visual Studio ne sont pas fournies : tu les prendras toi-même pendant la répétition (checklist de préparation, étape 9).
- **Git se fait en console** (terminal de Visual Studio : *Affichage → Terminal*). Visual Studio sert à ouvrir le dossier, compiler et lancer.
- Le dépôt étudiant (`cyberlog2027-etudiant`) a 47 tests dont **38 échouent volontairement** (tests « à trous » et code à écrire). Pour les jours 1 et 2, on ne lance que les **4 tests de démonstration** : `tests_unitaires Demo`.

## Jour 1 : mardi 5 janvier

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
| 0:55 | 5 min | Questions | Réponds, puis annonce : « Cet après-midi, on installe tout et on fait un premier commit. » |

**Tu dis, pour le projet, trois messages simples** : (1) on ne vous demande pas d'écrire beaucoup de code ; (2) on évalue votre manière de travailler en équipe et ce que vous savez expliquer ; (3) vous ne serez jamais seuls : chaque étape a une fiche pas à pas.

**Pour lancer la discussion**, demande : « Qui a déjà utilisé un navigateur, SSH ou un jeu en ligne ? » Tout le monde lève la main : ils ont tous déjà utilisé un réseau, c'est ce que le projet leur fera comprendre.

**Pendant le tour de table, note** : qui est à l'aise, qui n'ose pas parler, qui aide les autres. Cela servira à constituer les binômes demain.

Si tu manques de temps : supprime « La méthode » et dis que tu la présenteras vendredi.

### Pause de 15 minutes entre le cours et la séance

Pendant la pause, ouvre l'organisation `2027-2CIEL` sur GitHub et envoie les invitations aux identifiants que les étudiants ont écrits sur le questionnaire. Si un identifiant est illisible, demande-le à l'oral au début de la séance.

### Séance de 2 h par groupe

Objectif : à la fin, chaque étudiant a cloné le dépôt, compilé, lancé les tests, et fait un premier commit qui a atteint GitHub.

| Heure | Durée | Étape | Détail |
|---|---|---|---|
| 0:00 | 10 min | Accueil | Chacun s'installe. Binômes **provisoires**, au choix : tu les refais mercredi. Rappelle que personne n'est jugé. |
| 0:10 | 15 min | Compte GitHub | Chacun accepte l'invitation à l'organisation `2027-2CIEL` (mail ou page github.com/2027-2CIEL). |
| 0:25 | 30 min | Visual Studio | Cloner, ouvrir, compiler, lancer les tests (étapes ci-dessous). |
| 0:55 | 10 min | Pause | |
| 1:05 | 35 min | Git | Créer une branche, un fichier, un commit, pousser, ouvrir une Pull Request (étapes ci-dessous). |
| 1:40 | 15 min | Cours TDD | Le cycle rouge, vert, refactor, en 15 minutes avec le résumé du cours TDD. |
| 1:55 | 5 min | Bilan | Chacun dit une chose apprise. Annonce mercredi. |

**Si le temps manque** : si l’accès à GitHub ou le clonage prend plus de 25 minutes, saute l'étape Git et fais-la mercredi.

#### Étape Visual Studio (0:25)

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
| Le clonage échoue (authentification) | L'étudiant n'a pas accepté l'invitation. Revérifier l'étape « Compte GitHub ». |
| Visual Studio ne reconnaît pas CMake | Ouvrir *Visual Studio Installer*, charge de travail **Développement Desktop en C++**, composant **Outils CMake C++ pour Windows**. Il faut parfois 10 minutes : passe au binôme suivant. |
| Les tests n'apparaissent pas dans la liste | *Projet → Supprimer le cache et reconfigurer*. |
| Ça ne marche toujours pas | Le binôme regarde l'écran d'un voisin pendant que tu aides : l'objectif du jour est que le groupe avance, pas que chaque poste marche. |

#### Étape Git (1:05)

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

#### Cours TDD de 15 minutes (1:40)

Au tableau, dessine trois cases : **rouge** (j'écris un test qui échoue), **vert** (j'écris le minimum de code pour qu'il passe), **refactor** (je nettoie sans changer le comportement). Explique un test de démonstration du dépôt : ouvre `tests/test_demo.cpp` et lis le test `HeureUtcDeMinuit`. Tu dis : « Le test dit ce qu'on veut avant de coder. C'est tout. »

Détail complet : document « Cours : concevoir et écrire des tests unitaires, la méthode TDD ».

### Après la séance (10 min)

- Pour chaque étudiant : écris sur la liste le niveau et une remarque (« à l'aise », « hésite »).
- Note les problèmes techniques rencontrés : ils alimenteront la checklist de vendredi.

## Jour 2 : mercredi 6 janvier (accompagnement, 1 h par groupe)

Objectif : binômes définitifs, premier test écrit par chaque binôme.

| Heure | Durée | Étape | Détail |
|---|---|---|---|
| 0:00 | 10 min | Binômes définitifs | Annonce les binômes (annexe B). Un binôme = deux étudiants d'un niveau voisin, ou un à l'aise et un moins à l'aise s'ils s'entendent. |
| 0:10 | 10 min | Rappel | Chacun relit sa Pull Request d'hier ; fusionne celles qui ne sont pas fusionnées. |
| 0:20 | 30 min | Premier test | Voir ci-dessous. |
| 0:50 | 10 min | Bilan | Chaque binôme dit : « Notre test est rouge, ou vert, parce que... » |

**Premier test (30 min), fiche pas à pas** :

1. Chaque binôme ouvre `tests/test_demo.cpp`.
2. Il recopie un des tests existants (par exemple `NomsDesNiveaux`) sous un nouveau nom, et change l'attendu pour que le test **échoue** volontairement.
3. Il génère et lance `tests_unitaires.exe` : il voit une ligne `[ECHEC ]` et la ligne finale `... 1 en echec`.
4. Il corrige l'attendu : le test passe, `0 en echec`.
5. Il fait un commit sur sa branche : `git commit -m "test: premier test du binôme"`.

Tu dis : « Vous venez de faire un cycle rouge, vert. C'est tout ce qu'il faut comprendre aujourd'hui. »

Si le binôme est en avance : il ajoute un deuxième test avec un cas limite.

## Jour 3 : vendredi 8 janvier, séance 1

*Cette séance utilise le dépôt étudiant livré au lot 2 : fiches `docs/stories/US-xx.md`, guide `docs/guides/guide-branches-et-todo.md`, tests « à trous » (`A_COMPLETER();`).*

Objectif : chaque binôme a sa story, sa branche et son premier test rouge. Le Scrum Master du jour : B1.

| Heure | Durée | Étape | Détail |
|---|---|---|---|
| 0:00 | 10 min | Accueil | Rappelle les règles : Scrum Master = B1 aujourd'hui, le suivant demain. |
| 0:10 | 20 min | Le backlog | Présente les stories du sprint 1 (US-01 à US-04, US-10) et annonce le sprint 2 (`docs/04-backlog.md`). Tu es le Product Owner : explique en une phrase pourquoi chaque story a de la valeur. |
| 0:30 | 10 min | Distribution des stories | **Selon le niveau** observé (voir le récapitulatif, section 3) : le binôme le plus à l'aise prend US-03. Chaque binôme crée l'issue correspondante, au nom d'un étudiant du binôme. |
| 0:40 | 10 min | Conception | Chaque binôme lit la fiche de sa story ; **tous ensemble**, complétez les quatre diagrammes de cadrage (cas d'utilisation, exigences, déploiement de la CI, blocs : fichiers `-a-completer.png`, papier ou Visual Paradigm facultatif). |
| 0:50 | 10 min | Pause | |
| 1:00 | 50 min | Premier test, puis premier code | Chaque binôme complète ses tests « à trous » en premier (un cas normal, un cas limite, un cas d'erreur), sur une branche `feature/US-xx-...`. |
| 1:50 | 10 min | Bilan | Chaque binôme montre son test rouge, ou vert. Le Scrum Master dit ce qui bloque. |

Si une partie ne tient pas : coupe « Conception » et passe directement au test.

## Jour 4 : mercredi 13 janvier (accompagnement, 1 h par groupe)

Objectif : un test et un commentaire Doxygen par binôme.

La fiche guidée est le guide Doxygen (`docs/guides/guide-doxygen.md`) ; **demande aux étudiants de le lire avant**. Déroulé :

| Heure | Durée | Étape |
|---|---|---|
| 0:00 | 10 min | Point d'avancement : chaque binôme dit où il en est (tableau d'avancement, annexe C). |
| 0:10 | 20 min | TDD : chaque binôme termine le test de sa story. |
| 0:30 | 25 min | Doxygen : `guide-doxygen.md` (un commentaire `@brief`, `@param`, `@return` sur une fonction). |
| 0:55 | 5 min | Bilan. |

## Jour 5 : vendredi 15 janvier, séance 2 (fin du sprint 1)

Objectif : toutes les Pull Requests du sprint 1 sont relues et fusionnées, la revue R1 est faite, la rétrospective est faite. Le Scrum Master du jour : B2.

| Heure | Durée | Étape | Détail |
|---|---|---|---|
| 0:00 | 5 min | Accueil | Annonce le plan : codage, revue, rétrospective. |
| 0:05 | 45 min | Codage | Chaque binôme finit sa story. B2 (G14B) écrit le code de US-02, ses tests étant déjà écrits. |
| 0:50 | 10 min | Pause | |
| 1:00 | 30 à 40 min | **Revue R1** | Un binôme à la fois : 5 min pour présenter sa Pull Request, 5 min pour le retour du binôme relecteur (anneau). Tu remplis la grille R1 (document à imprimer). G23B : 30 min ; G14B : 40 min. |
| 1:40 | 15 min | Rétrospective du sprint 1 | Trois colonnes : ce qui a bien marché, ce qui a moins bien marché, ce qu'on change. Tu remplis la grille de rétrospective. |
| 1:55 | 5 min | Bilan | Annonce mardi 19/01 : cours commun sur threads, mutex et sémaphore, puis la séance S3. |

**Rappel de l'anneau (qui relit qui)** :

| Groupe | Relectures |
|---|---|
| G23B | B1 relu par B2, B2 relu par B3, B3 relu par B1 |
| G14B | B1 relu par B2, B2 relu par B3, B3 relu par B4, B4 relu par B1 |

**Tu dis, au début de la revue** : « Ce n'est pas une note. C'est un entraînement à la soutenance : montrer ce qu'on a fait et expliquer pourquoi. »

Pour la grille R1, tu n'écris qu'un niveau de 1 à 4 par critère et une phrase. Les niveaux : 1 = à reprendre, 2 = partiel, 3 = satisfaisant, 4 = très satisfaisant.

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

## Annexe B : constituer les binômes

1. Classe les étudiants en trois niveaux avec le questionnaire et ton observation du mardi.
2. Forme d'abord les binômes évidents (deux étudiants qui travaillent déjà ensemble et ont un niveau voisin).
3. Pour les autres, associe un niveau 3 ou 4 avec un niveau 2, jamais un niveau 1 avec un niveau 4.
4. Si le nombre d'étudiants est impair, forme un trinôme et préviens-moi : les rôles de pilote et de copilote devront être adaptés.
5. Écris la composition sur la feuille de rotation du Scrum Master (document à imprimer).

## Annexe C : si un étudiant demande...

| Question | Réponse |
|---|---|
| Pourquoi on n'écrit pas plus de code ? | « On évalue comment vous travaillez et ce que vous comprenez. Vous écrirez moins de code, mais il sera testé et documenté. » |
| C'est quoi une branche ? | Une copie de travail qui ne touche pas `main`. On la fusionne quand elle est relue. |
| Pourquoi mon commit n'apparaît pas sur GitHub ? | Il manque `git push`. Le commit est local tant qu'on ne l'a pas poussé. |
| La CI est rouge, qu'est-ce que je fais ? | Cliquer sur **Details** à côté de la croix rouge, lire la dernière ligne en rouge : c'est l'erreur. Si l'étudiant ne comprend pas, demande-lui de te la lire à voix haute. |
| Je dois utiliser Code::Blocks ? | Non : on utilise Visual Studio 2022 dans ce projet. |
| Je ne comprends pas le C++ | Normal : le dépôt contient le code déjà écrit autour de votre story. Lis les tests, ils disent ce qu'il faut faire. |
| Qu'est-ce que je dois faire si je suis en retard ? | Le mercredi sert au rattrapage. Prends rendez-vous avec le Scrum Master du binôme. |
| Est-ce que je serai noté sur le code des autres ? | Non : à la soutenance, la démonstration porte sur le code que tu as écrit. Pour le code fourni (sockets, threads), on te demande de l'expliquer. |

Si tu ne sais pas répondre : « Bonne question, je regarde et je te réponds mercredi. » C'est une réponse professionnelle.
