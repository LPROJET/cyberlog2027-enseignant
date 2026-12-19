# Séance bonus : récapitulatif et ouverture POO (mardi 2 février 2027, 2 h)

*Document enseignant · **séance bonus**, après les soutenances du 29/01 : **présence facultative, non notée**, animée par l'enseignante, **sans codage des étudiants**.*

**Statut.** Cette séance n'est pas dans le planning noté du projet (S1 à S5) : elle ne change aucune évaluation. Annoncer clairement qu'elle est facultative.

**Objectif.** Clore le mini-projet Cyber : revoir ce qui a été construit, tirer les leçons (méthode, outils, code), puis montrer en démonstration comment le projet pourrait évoluer vers une conception par classes.

**Matériel.** Un poste relié au vidéoprojecteur avec le dépôt corrigé ; la branche `evolution/poo-regles` (voir `docs/evolution-poo-regles.md`) ; le diagramme `uml-classes-evolution` ; la fiche de rétrospective vierge. Les étudiants n'ont **pas** besoin de leur poste : ils lisent et posent des questions.

## Déroulé

| Durée | Moment | Contenu |
|---|---|---|
| 10 min | Accueil | Retour global sur les soutenances (points forts communs, deux axes d'amélioration). Rappel : aujourd'hui, on regarde, on ne code pas. |
| 25 min | Récapitulatif du projet | Les 14 stories (10 obligatoires, 4 bonus) et ce que fait CyberLog, lancé en direct : `cyberlog data/exemple.log`, puis `serveur` avec `rafale 4 20000` (`STATS requetes=80005`). Les chiffres : 79 tests, 100 160 lignes en 34,6 ms. |
| 15 min | Récapitulatif de la méthode | Scrum : sprints, Scrum Master tournant, point de séance de 10 minutes. Git : une branche par story, pull request relue en anneau, CI verte. Un exemple vu pendant le projet (CI rouge, conflit) tiré des retours des groupes. |
| 5 min | Pause | |
| 40 min | Démonstration : évolution POO | Voir `docs/evolution-poo-regles.md` : diagramme, classe `Regle`, sous-classe, `Analyseur`, ajout d'une règle sans le modifier, tests, comparaison de performance. |
| 15 min | Rétrospective finale | Chaque binôme dit une chose qui a bien marché, une chose à changer, une chose apprise (fiche vierge, 2 minutes par binôme). |
| 10 min | Clôture | Questions ; rappel des ressources (`cyberlog2027-ressources`) ; suites possibles (voir ci-dessous). |

## Questions de révision à poser à l'oral

1. Pourquoi une règle est-elle testée à sa **borne** (59 s oui, 60 s non) ?
2. Que fait `Squash and merge` et pourquoi l'a-t-on choisi ?
3. À quoi sert le `mutex` du compteur partagé ? Que se passe-t-il sans lui ? (`serveur_sans_mutex`)
4. Pourquoi la CI compile-t-elle sous Ubuntu **et** sous Windows ?
5. Quelle story avez-vous le mieux comprise, et laquelle vous a résisté ?
6. Pour ajouter une cinquième règle dans la version actuelle, quel fichier doit-on modifier ? Et dans la version à classes ?

## Réponses aux questions de révision

**1. Pourquoi tester une règle à sa borne (59 s oui, 60 s non) ?**
La fenêtre est un intervalle **semi-ouvert** `[début, début + fenêtre[` : la seconde 60 est **exclue**. Les erreurs « d'un cran » (écrire `<=` au lieu de `<`) ne se voient qu'aux bornes ; un test à 59 s (`LimiteA59Secondes` : alerte) et un à 60 s (`LimiteA60SecondesExclue` : pas d'alerte) les attrapent. Un test au milieu de la plage ne prouve rien sur la frontière.

**2. Que fait *Squash and merge* et pourquoi l'a-t-on choisi ?**
Il regroupe **tous les commits de la branche en un seul** sur `main`. Résultat : `main` contient **un commit par story**, lisible et facile à annuler (`git revert`). Les commits intermédiaires (essais, corrections de dernière minute) restent visibles dans la pull request mais n'encombrent pas l'historique.

**3. À quoi sert le mutex du compteur ? Que se passe-t-il sans lui ?**
Incrémenter un compteur, c'est **lire, ajouter 1, écrire**. Deux threads peuvent lire la même valeur et écrire le même résultat : une incrémentation est **perdue**. Le mutex n'autorise qu'un seul thread à la fois dans cette section critique. Avec lui : `STATS requetes=80005` pour `rafale 4 20000`. Sans lui (`serveur_sans_mutex`) : une valeur **inférieure** à 80005 (environ 79 967 dans nos essais, variable d'une exécution à l'autre).

**4. Pourquoi la CI compile-t-elle sous Ubuntu **et** sous Windows ?**
Les étudiants travaillent sous Windows (Visual Studio) mais le même code doit marcher ailleurs. Les deux compilations détectent les problèmes de **portabilité** : chemins de fichiers, fins de ligne Windows (`crlf.log`), sockets (Winsock sous Windows, avec `ws2_32`), compilateurs plus ou moins stricts. Une seule machine donne « chez moi ça marche ».

**5. Quelle story avez-vous le mieux comprise, et laquelle vous a résisté ?**
Pas de réponse unique : on attend une story **nommée**, une phrase qui explique pourquoi, et **un test** qui le prouve. Si la réponse reste vague, relancer : « Quel test le montre ? » ou « Qu'est-ce qui casse si je retire cette ligne ? ».

**6. Pour ajouter une cinquième règle, quel fichier modifier ?**
- **Version actuelle (procédurale)** : `src/detection.h` (déclarer la nouvelle fonction `detecter…`), son `.cpp`, **et** `src/analyse.cpp` (ajouter l'appel et la fusion des alertes dans `analyser()`).
- **Version à classes** : une **nouvelle sous-classe de `Regle`**, plus une ligne `an.ajouter(...)` à l'endroit où l'on construit l'analyseur (par exemple dans `analyseurStandard`). La classe **`Analyseur` n'est pas modifiée**.

## Commandes Git de la séance

Essayées dans un clone neuf du dépôt corrigé (Linux).

**Avant la séance (une fois)**

```bash
git clone https://github.com/LPROJET/cyberlog2027-correction.git
cd cyberlog2027-correction
git fetch origin
git branch -r
```

La liste doit contenir `origin/main` et `origin/evolution/poo-regles`.

**Si la branche n'est pas encore sur GitHub** (depuis le dossier du dépôt corrigé, après le premier `push` de `main`) :

```bash
git push -u origin evolution/poo-regles
```

**Publier la branche dans les dépôts des groupes** (avant la séance, depuis le dossier du dépôt corrigé, où la branche existe en local) :

```bash
git switch evolution/poo-regles
git push https://github.com/2027-2CIEL/cyberlog2027-g23b.git evolution/poo-regles
git push https://github.com/2027-2CIEL/cyberlog2027-g14b.git evolution/poo-regles
git switch main
```

Ce parcours a été essayé en local (dépôt de groupe simulé, élève avec travail non commité, récupération, compilation, 83 tests, retour à son travail). Deux points à savoir :
- **La branche contient tout l'historique du dépôt corrigé**, donc le code complet de toutes les stories. C'est sans conséquence **après** les soutenances du 29/01 ; ne la publie pas avant.
- Les groupes qui ont protégé `main` ne sont pas gênés : seule `main` est protégée, la nouvelle branche est libre.

Les étudiants n'ont qu'à suivre la **section 10 du mémo Git** (`04-cours/2027-07-memo-github-commandes-etudiant`).

**Pendant la démonstration**

```bash
git switch evolution/poo-regles
git log --oneline main..evolution/poo-regles
git diff --stat main evolution/poo-regles
git show --stat HEAD
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
build/tests_unitaires
build/demo_regles data/exemple.log
```

Résultats attendus : **un seul commit** de plus que `main`, **5 fichiers** ajoutés (aucun fichier existant modifié), `83 tests, 0 en echec`, puis 4 alertes. Sous Windows et Visual Studio, l'exécutable `demo_regles` est dans le dossier de build de la configuration choisie (par exemple `build/Release/demo_regles.exe`).

**Montrer un fichier de la branche sans quitter `main`**

```bash
git show evolution/poo-regles:src/regles_poo.h
git diff main evolution/poo-regles -- src/regles_poo.h
```

**Revenir à `main` à la fin**

```bash
git switch main
git status
```

`git status` doit afficher `nothing to commit, working tree clean`.

**Rappel Git pour la partie « méthode »** (à projeter si besoin)

```bash
git log --oneline --graph --all -15
git log --oneline --grep "US-03"
git show --stat <numéro du commit>
```

## Ce que la démonstration doit faire comprendre

- Le choix procédural n'était pas une faiblesse : il était adapté à l'apprentissage.
- La version à classes **ajoute** de la structure : une règle = une classe, `Analyseur` ne connaît plus les règles.
- Les tests existants restent verts : on a fait évoluer sans casser.
- La performance ne change pas (29 à 30 ms contre 28 à 34 ms sur 100 000 lignes, Linux).

## Suites possibles

Le journal de l'enseignante (retours à saisir), les stories bonus non faites, une règle supplémentaire en TP facultatif, la même démarche en Java/Spring pour les étudiants qui poursuivent.

## À faire avant la séance

- [ ] Compiler et lancer la démonstration sur le poste de la salle (Windows et Visual Studio si c'est ce poste : la branche n'a été compilée que sous Linux).
- [ ] Vérifier `git switch evolution/poo-regles` puis `ctest` : 83 tests, 0 en échec attendus.
- [ ] Préparer la fiche de rétrospective (une page) et la liste des retours de soutenance.
- [ ] Mettre à jour le planning (les documents de planning décrivent encore **six** séances, S1 à S5 plus S3 bis ; cette séance n'y figure pas).
