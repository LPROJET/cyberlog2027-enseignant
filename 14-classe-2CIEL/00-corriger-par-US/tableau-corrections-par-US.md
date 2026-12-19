# Corrections par story : commandes prêtes à copier

*Document enseignant, **ne pas donner aux étudiants** · tableau généré à partir de l'historique réel de `LPROJET/cyberlog2027-correction` (branche `main`) · à taper dans **Git Bash***

Le dépôt de correction a **un commit par story** ; son message se termine par `(US-xx)`. Les adresses des commits (`d25d0a4`…) peuvent changer si l'historique est réécrit : les commandes ci-dessous cherchent donc le commit **par son message**.

## Vue d'ensemble

| Story | Commit | Fichiers à restaurer | Modifie un fichier créé par |
|---|---|---|---|
| US-10 | `73277cb` | aucun : voir ci-dessous | rien |
| US-01 | `d25d0a4` | `src/journal.cpp`, `tests/test_journal.cpp` | rien |
| US-02 | `25df5b0` | `src/journal.cpp`, `tests/test_journal.cpp` | US-01 |
| US-03 | `94ff327` | `src/forcebrute.cpp`, `tests/test_forcebrute.cpp` | rien |
| US-04 | `5bc3127` | `src/regles.cpp`, `tests/test_regles.cpp` | rien |
| US-05 | `3a23b69` | `src/regles.cpp`, `tests/test_regles.cpp` | US-04 |
| US-06, US-07, US-08 | `33698d8` | `app/main.cpp`, `src/analyse.cpp`, `src/rapport.cpp`, `src/rapport.h`, `tests/test_integration.cpp`, `tests/test_rapport.cpp`, `tests/test_regles.cpp` | US-05 |
| US-09 | `9e942e2` | `outils/banc_essai.cpp`, `outils/generateur.cpp`, `src/forcebrute.cpp`, `src/forcebrute_rapide.cpp`, `tests/test_performance.cpp` | US-03 |
| US-11 | `d891aa9` | `src/analyse.cpp`, `src/compromission.cpp`, `tests/test_compromission.cpp`, `tests/test_integration.cpp` | US-06 |
| US-13 | `3afcf6f` | `outils/demo_threads.cpp`, `src/compteur.cpp`, `src/compteur.h`, `src/fichiers.cpp`, `src/parallele.cpp`, `src/parallele.h`, `src/semaphore.cpp`, `src/semaphore.h`, `tests/test_mutex.cpp`, `tests/test_parallele.cpp`, `tests/test_semaphore.cpp` | rien |
| US-14 | `65dc20e` | `app/serveur.cpp`, `outils/client.cpp`, `outils/rafale.cpp`, `src/ecoute.h`, `src/protocole.h`, `src/reseau.h`, `tests/test_protocole.cpp` | rien |
| US-12 | `dec4973` | `app/main.cpp`, `src/arguments.cpp`, `src/arguments.h`, `tests/test_arguments.cpp` | US-06 |

- **US-10** : le commit est le squelette complet du projet (CI, CMake, données). La CI est déjà fournie au groupe : **ne restaure pas ce commit** (il écraserait presque tout). La story consiste à lire la CI et à provoquer un test rouge.
- **US-06, US-07, US-08** : un seul commit pour les trois stories. Utilise `US-06` pour le chercher.
- **US-09 et US-12** (bonus) et **US-11, US-13, US-14** : le groupe a déjà le code « fourni » sur les branches `fourni/…` et `bonus/…` de son dépôt ; le corrigé complète ce code.
- Règle de sécurité : donne une story seulement si **toutes les stories précédentes** sont déjà dans `main` du groupe. Sinon, le projet ne compile pas ou les tests échouent. Dans le doute, lance `ctest` après la restauration.

## US-01

Commit : `d25d0a4` · message : *feat: charger un fichier de logs avec lireFlux (US-01)*

```bash
git log --oneline -1 "correction/main^{/US-01}"
git switch -c reprise/us-01 origin/main
git restore --source "correction/main^{/US-01}" -- src/journal.cpp tests/test_journal.cpp
git add src/journal.cpp tests/test_journal.cpp
git commit -m "feat: charger un fichier de logs avec lireFlux (US-01)"
git push -u origin reprise/us-01
```

- [ ] `git log` affiche le commit `d25d0a4` (ou un autre hash si l'historique a été réécrit, mais le même message)
- [ ] la branche `reprise/us-01` apparaît dans le dépôt du groupe, **pas** dans le dépôt de correction

## US-02

Commit : `25df5b0` · message : *feat: valider chaque ligne et compter les lignes invalides (US-02)*

```bash
git log --oneline -1 "correction/main^{/US-02}"
git switch -c reprise/us-02 origin/main
git restore --source "correction/main^{/US-02}" -- src/journal.cpp tests/test_journal.cpp
git add src/journal.cpp tests/test_journal.cpp
git commit -m "feat: valider chaque ligne et compter les lignes invalides (US-02)"
git push -u origin reprise/us-02
```

- [ ] `git log` affiche le commit `25df5b0` (ou un autre hash si l'historique a été réécrit, mais le même message)
- [ ] la branche `reprise/us-02` apparaît dans le dépôt du groupe, **pas** dans le dépôt de correction

## US-03

Commit : `94ff327` · message : *feat: détecter la force brute, version simple (US-03)*

```bash
git log --oneline -1 "correction/main^{/US-03}"
git switch -c reprise/us-03 origin/main
git restore --source "correction/main^{/US-03}" -- src/forcebrute.cpp tests/test_forcebrute.cpp
git add src/forcebrute.cpp tests/test_forcebrute.cpp
git commit -m "feat: détecter la force brute, version simple (US-03)"
git push -u origin reprise/us-03
```

- [ ] `git log` affiche le commit `94ff327` (ou un autre hash si l'historique a été réécrit, mais le même message)
- [ ] la branche `reprise/us-03` apparaît dans le dépôt du groupe, **pas** dans le dépôt de correction

## US-04

Commit : `5bc3127` · message : *feat: détecter les adresses IP de la liste noire (US-04)*

```bash
git log --oneline -1 "correction/main^{/US-04}"
git switch -c reprise/us-04 origin/main
git restore --source "correction/main^{/US-04}" -- src/regles.cpp tests/test_regles.cpp
git add src/regles.cpp tests/test_regles.cpp
git commit -m "feat: détecter les adresses IP de la liste noire (US-04)"
git push -u origin reprise/us-04
```

- [ ] `git log` affiche le commit `5bc3127` (ou un autre hash si l'historique a été réécrit, mais le même message)
- [ ] la branche `reprise/us-04` apparaît dans le dépôt du groupe, **pas** dans le dépôt de correction

## US-05

Commit : `3a23b69` · message : *feat: détecter les connexions hors horaires (US-05)*

```bash
git log --oneline -1 "correction/main^{/US-05}"
git switch -c reprise/us-05 origin/main
git restore --source "correction/main^{/US-05}" -- src/regles.cpp tests/test_regles.cpp
git add src/regles.cpp tests/test_regles.cpp
git commit -m "feat: détecter les connexions hors horaires (US-05)"
git push -u origin reprise/us-05
```

- [ ] `git log` affiche le commit `3a23b69` (ou un autre hash si l'historique a été réécrit, mais le même message)
- [ ] la branche `reprise/us-05` apparaît dans le dépôt du groupe, **pas** dans le dépôt de correction

## US-06, US-07, US-08

Commit : `33698d8` · message : *feat: assembler les règles, trier les alertes et écrire le rapport (US-06, US-07, US-08)*

```bash
git log --oneline -1 "correction/main^{/US-06}"
git switch -c reprise/us-06 origin/main
git restore --source "correction/main^{/US-06}" -- app/main.cpp src/analyse.cpp src/rapport.cpp src/rapport.h tests/test_integration.cpp tests/test_rapport.cpp tests/test_regles.cpp
git add app/main.cpp src/analyse.cpp src/rapport.cpp src/rapport.h tests/test_integration.cpp tests/test_rapport.cpp tests/test_regles.cpp
git commit -m "feat: assembler les règles, trier les alertes et écrire le rapport (US-06, US-07, US-08)"
git push -u origin reprise/us-06
```

- [ ] `git log` affiche le commit `33698d8` (ou un autre hash si l'historique a été réécrit, mais le même message)
- [ ] la branche `reprise/us-06` apparaît dans le dépôt du groupe, **pas** dans le dépôt de correction

## US-09

Commit : `9e942e2` · message : *perf: détecter la force brute plus vite en regroupant les échecs par IP (US-09)*

```bash
git log --oneline -1 "correction/main^{/US-09}"
git switch -c reprise/us-09 origin/main
git restore --source "correction/main^{/US-09}" -- outils/banc_essai.cpp outils/generateur.cpp src/forcebrute.cpp src/forcebrute_rapide.cpp tests/test_performance.cpp
git add outils/banc_essai.cpp outils/generateur.cpp src/forcebrute.cpp src/forcebrute_rapide.cpp tests/test_performance.cpp
git commit -m "perf: détecter la force brute plus vite en regroupant les échecs par IP (US-09)"
git push -u origin reprise/us-09
```

- [ ] `git log` affiche le commit `9e942e2` (ou un autre hash si l'historique a été réécrit, mais le même message)
- [ ] la branche `reprise/us-09` apparaît dans le dépôt du groupe, **pas** dans le dépôt de correction

## US-11

Commit : `d891aa9` · message : *feat: détecter une connexion réussie juste après une force brute (US-11)*

```bash
git log --oneline -1 "correction/main^{/US-11}"
git switch -c reprise/us-11 origin/main
git restore --source "correction/main^{/US-11}" -- src/analyse.cpp src/compromission.cpp tests/test_compromission.cpp tests/test_integration.cpp
git add src/analyse.cpp src/compromission.cpp tests/test_compromission.cpp tests/test_integration.cpp
git commit -m "feat: détecter une connexion réussie juste après une force brute (US-11)"
git push -u origin reprise/us-11
```

- [ ] `git log` affiche le commit `d891aa9` (ou un autre hash si l'historique a été réécrit, mais le même message)
- [ ] la branche `reprise/us-11` apparaît dans le dépôt du groupe, **pas** dans le dépôt de correction

## US-13

Commit : `3afcf6f` · message : *feat: analyser en parallèle avec des threads, un mutex et un sémaphore (US-13)*

```bash
git log --oneline -1 "correction/main^{/US-13}"
git switch -c reprise/us-13 origin/main
git restore --source "correction/main^{/US-13}" -- outils/demo_threads.cpp src/compteur.cpp src/compteur.h src/fichiers.cpp src/parallele.cpp src/parallele.h src/semaphore.cpp src/semaphore.h tests/test_mutex.cpp tests/test_parallele.cpp tests/test_semaphore.cpp
git add outils/demo_threads.cpp src/compteur.cpp src/compteur.h src/fichiers.cpp src/parallele.cpp src/parallele.h src/semaphore.cpp src/semaphore.h tests/test_mutex.cpp tests/test_parallele.cpp tests/test_semaphore.cpp
git commit -m "feat: analyser en parallèle avec des threads, un mutex et un sémaphore (US-13)"
git push -u origin reprise/us-13
```

- [ ] `git log` affiche le commit `3afcf6f` (ou un autre hash si l'historique a été réécrit, mais le même message)
- [ ] la branche `reprise/us-13` apparaît dans le dépôt du groupe, **pas** dans le dépôt de correction

## US-14

Commit : `65dc20e` · message : *feat: serveur TCP avec un thread par client, un mutex et un sémaphore (US-14)*

```bash
git log --oneline -1 "correction/main^{/US-14}"
git switch -c reprise/us-14 origin/main
git restore --source "correction/main^{/US-14}" -- app/serveur.cpp outils/client.cpp outils/rafale.cpp src/ecoute.h src/protocole.h src/reseau.h tests/test_protocole.cpp
git add app/serveur.cpp outils/client.cpp outils/rafale.cpp src/ecoute.h src/protocole.h src/reseau.h tests/test_protocole.cpp
git commit -m "feat: serveur TCP avec un thread par client, un mutex et un sémaphore (US-14)"
git push -u origin reprise/us-14
```

- [ ] `git log` affiche le commit `65dc20e` (ou un autre hash si l'historique a été réécrit, mais le même message)
- [ ] la branche `reprise/us-14` apparaît dans le dépôt du groupe, **pas** dans le dépôt de correction

## US-12

Commit : `dec4973` · message : *feat: options --seuil, --fenetre et --parallele pour cyberlog (US-12)*

```bash
git log --oneline -1 "correction/main^{/US-12}"
git switch -c reprise/us-12 origin/main
git restore --source "correction/main^{/US-12}" -- app/main.cpp src/arguments.cpp src/arguments.h tests/test_arguments.cpp
git add app/main.cpp src/arguments.cpp src/arguments.h tests/test_arguments.cpp
git commit -m "feat: options --seuil, --fenetre et --parallele pour cyberlog (US-12)"
git push -u origin reprise/us-12
```

- [ ] `git log` affiche le commit `dec4973` (ou un autre hash si l'historique a été réécrit, mais le même message)
- [ ] la branche `reprise/us-12` apparaît dans le dépôt du groupe, **pas** dans le dépôt de correction

## Tout le corrigé d'un coup

Voir le cahier de séance du groupe et la séance 5 : `git push … main:corrige-complet`, **après** les soutenances.
