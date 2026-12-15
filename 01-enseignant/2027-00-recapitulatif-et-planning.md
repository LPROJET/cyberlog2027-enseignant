# CyberLog janvier 2027 : récapitulatif et planning détaillé

*Document enseignant · lot 1, mis à jour le 14 décembre 2026 (vocabulaire, nouveaux dépôts, Git en console, avancement du lot 2)*

## 1. Ce qui est décidé

| Sujet | Décision |
|---|---|
| Période | Du mardi 5 au vendredi 29 janvier 2027 ; soutenances le vendredi 29/01 |
| Séances de projet | 6 séances de 2 h par groupe : S1 (8/01), S2 (15/01), S3 (19/01), S3 bis (22/01), S4 (26/01), S5 (29/01, soutenances) |
| Sprints | Sprint 1 = S1 + S2 ; sprint 2 = S3 + S3 bis + S4 |
| Groupes | G1 : 3 binômes (6 étudiants) ; G2 : 4 binômes (8 étudiants) |
| IDE et Git | Visual Studio 2022 pour ouvrir le dossier, compiler et déboguer ; **Git en console** partout (clone, branche, commit, push) |
| Documentation | Doxygen sur tout le code (corrigé et dépôt étudiant) ; guide Doxygen à lire avant le 13/01 |
| Dépôts | `cyberlog2027-correction` (privé), `cyberlog2027-etudiant` (modèle), `cyberlog2027-ressources` (public), `cyberlog2027-enseignant` (privé) ; dépôts des groupes `cyberlog2027-g1` et `cyberlog2027-g2` dans `LPROJET` ; anciens dépôts renommés `-2026` et archivés |
| Sockets, threads | Intégrés au projet, pas de TP séparé. Cours communs de 1 h le mardi (apport théorique, sans codage) |
| Stories fournies | US-11, US-13, US-14 : les étudiants les intègrent, les observent et les expliquent |
| Compétences évaluées à la soutenance | C01 30 %, C03 20 %, C08 25 %, C10 25 % (C10 : exploitation du serveur, US-14) |
| Revues | Deux : R1 (15/01), R2 (26/01) ; non notées, niveaux de 1 à 4 et retour oral |
| Soutenance | Individuelle, 10 min, sans anglais, sur une page personnelle (notée) ; une page commune au binôme est aussi remise (conservée). Les étudiants en attente restent dans la salle |
| Vocabulaire | « mini-projet Cyber » partout. L'expression « épreuve E6 » n'est **pas** employée, même pour l'examen officiel |
| Commits | Auteur et committer : lanaflon, sans ligne de co-auteur Claude (pour les travaux futurs) |

## 2. Planning détaillé

| Date | Créneau | Durée | Qui | Contenu | Document à utiliser |
|---|---|---|---|---|---|
| Mar. 5/01 | Cours commun | 1 h | G1 + G2 | Présentation, questionnaire, mini-projet Cyber, soutenance, méthode | Guide pas à pas, jour 1 |
| Mar. 5/01 | Séance | 2 h | Chaque groupe | Visual Studio, Git, GitHub, cours TDD | Guide pas à pas, jour 1 |
| Mer. 6/01 | Accomp. | 1 h | Chaque groupe | Binômes définitifs, premier test | Guide pas à pas, jour 2 |
| Ven. 8/01 | **S1** | 2 h | Chaque groupe | Lancement, conception, distribution des stories, début du sprint 1 | Guide pas à pas, jour 3 |
| Mar. 12/01 | | | | Pas d'école | |
| Mer. 13/01 | Accomp. | 1 h | Chaque groupe | TDD et Doxygen (fiche guidée) | Guide pas à pas, jour 4 |
| Ven. 15/01 | **S2** | 2 h | Chaque groupe | Code de US-02, revue R1, rétrospective du sprint 1 | Guide pas à pas, jour 5 |
| Mar. 19/01 | Cours commun | 1 h | G1 + G2 | Threads, mutex, sémaphore | Lot 2 |
| Mar. 19/01 | **S3** | 2 h | Chaque groupe | Début du sprint 2 : US-05, US-06, US-11 | Lot 2 |
| Mer. 20/01 | Accomp. | 1 h | Chaque groupe | Fiche d'expériences threads (`demo_threads`) | Lot 2 |
| Ven. 22/01 | **S3 bis** | 2 h | Chaque groupe | Sprint 2, milieu : US-13 (threads, mutex, sémaphore) ; les binômes en retard rattrapent | Lot 2 |
| Mar. 26/01 | Cours commun | 1 h | G1 + G2 | Sockets (jeu de rôle « guichet ») | Lot 2 |
| Mar. 26/01 | **S4** | 2 h | Chaque groupe | Fin du sprint 2 : US-14 (serveur), revue R2, dossier de conception, Doxygen, rétrospective | Lot 3 |
| Mer. 27/01 | Accomp. | 1 h | Chaque groupe | `rafale`, fiche d'exploitation, pages, ordre de passage | Lot 3 |
| Ven. 29/01 | **S5** | 2 h | Chaque groupe | Soutenances individuelles de 10 min | Lot 3 |

## 3. Backlog et distribution

| Sprint | Stories codées | Stories fournies | Points |
|---|---|---|---|
| Sprint 1 | US-01, US-02, US-03, US-04, US-10 (CI à vérifier) | | 13 |
| Sprint 2 | US-05, US-06 | US-11, US-13, US-14 | 6 + 7 = 13 |
| Bonus | US-07, US-08, US-09, US-12 | | 11 |

**G2 (4 binômes)**

| Binôme | Sprint 1 | Sprint 2 |
|---|---|---|
| B1 | US-01 | US-06 |
| B2 | US-02 (tests en S1, code en S2) | US-05 |
| B3 | US-03 | US-11 |
| B4 | US-04 et US-10 | US-13 et US-14 |

**G1 (3 binômes)**

| Binôme | Sprint 1 | Sprint 2 |
|---|---|---|
| B1 | US-01 et US-02 | US-06 |
| B2 | US-03 | US-11 et US-13 |
| B3 | US-04 et US-10 | US-05 et US-14 |

La distribution définitive se fait le 8/01, **selon le niveau** des binômes que tu auras observé (le plus à l'aise prend US-03). Pour G1, le second Scrum Master est un binôme choisi par toi (par défaut B1).

## 4. Archiver 2026 et publier 2027 (à faire avant toute modification)

Je ne crée rien sur GitHub à ta place. Les nouveaux dépôts sont livrés sous forme de zips qui contiennent déjà l'historique Git (`cyberlog2027-correction.zip`, `cyberlog2027-etudiant.zip` ; `cyberlog2027-ressources.zip` et `cyberlog2027-enseignant.zip` suivent avec leur historique Git).

**A. Archiver les anciens dépôts** (sur GitHub, pour chacun des quatre : `cyberlog-correction`, `cyberlog-etudiant`, `cyberlog-ressources`, `cyberlog-enseignant`)
1. Dans un terminal, dans le dépôt : `git switch main`, `git pull`, puis `git tag -a v2026 -m "CyberLog 2026 : version figée"` et `git push origin v2026`.
2. Sur GitHub : *Settings → General → Repository name* : ajouter `-2026` (par exemple `cyberlog-correction-2026`), puis, en bas de la page, *Archive this repository*.
3. Vérifier : `git tag` affiche `v2026` ; le dépôt apparaît « Archived ».

**B. Publier les nouveaux dépôts** (exemple pour la correction ; même démarche pour les autres)
1. Sur GitHub, créer un dépôt **vide** `LPROJET/cyberlog2027-correction` (privé), sans README ni licence.
2. Dézipper, puis dans le dossier : `git remote add origin https://github.com/LPROJET/cyberlog2027-correction.git`, `git push -u origin main --tags`.
3. Pour le dépôt étudiant : `git push -u origin --all --tags`, puis *Settings → Template repository* (cocher).
4. Vérifier : l'onglet *Actions* montre la CI ; `git config user.name` affiche `lanaflon`.

Si `git push` signale un conflit ou un refus, ne continue pas : relis `git status` et demande-moi.

## 5. Avancement des lots

| Lot | Contenu | État |
|---|---|---|
| Lot 1 | Ce récapitulatif, le guide pas à pas, la checklist, les 5 documents à imprimer | **mis à jour** le 14/12 |
| Lot 2 | Code corrigé avec Doxygen et un commit par story ; dépôt étudiant (tests « à trous », branches `fourni/`, `bonus/` et points de reprise `depart-seance-N`) ; 25 diagrammes complets, dont 20 à compléter ; documents idéaux ; fiches de story ; guides ; cours C++ avec chapitre sur les classes ; `serveur_sans_mutex` | **livré** (Doxygen non vérifié localement) |
| Lot 3 | Dépôts documentaires `cyberlog2027-ressources` (public) et `cyberlog2027-enseignant` (privé) : pages HTML par groupe et par binôme, guides, cours, kanban, cahiers de séance, récapitulatifs, soutenance, PDF à imprimer par séance, guides de codage pas à pas et solutions, présentation des diagrammes, dossier client (cahier des charges, analyse et conception), rapport de cohérence 2027 | **livré** le 14/12 |
