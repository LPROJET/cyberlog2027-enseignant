# CyberLog janvier 2027 : récapitulatif et planning détaillé

*Document enseignant · lot 1, mis à jour le 17 décembre 2026 (planning complet du 5/01 au 5/02, mercredis, nouveau déroulé de S1, publication sans étiquettes)*

## 1. Ce qui est décidé

| Sujet | Décision |
|---|---|
| Période | Du mardi 5 janvier au vendredi 5 février 2027 ; soutenances le vendredi 29/01 ; séances bonus facultatives les 2/02 et 5/02 |
| Séances de projet | 6 séances de 2 h par groupe : S1 (8/01), S2 (15/01), S3 (19/01), S3 bis (22/01), S4 (26/01), S5 (29/01, soutenances) |
| Sprints | Sprint 1 = S1 + S2 ; sprint 2 = S3 + S3 bis + S4 |
| Groupes | G23B : 3 binômes (6 étudiants) ; G14B : 4 binômes (8 étudiants) |
| IDE et Git | Visual Studio 2022 pour ouvrir le dossier, compiler et déboguer (Code::Blocks possible : fiche fournie) ; **Git en console** partout (clone, branche, commit, push) |
| Mercredis | Accompagnements de 1 h par groupe, **hors projet** : 6/01 Scrum, 13/01 programmation concurrente, 20/01 API REST, JWT, OWASP, 27/01 Docker (lecture), 3/02 IA agentique et n8n. Salle sans ordinateurs d'étudiants, PC pédagogique et vidéoprojecteur, **Internet non garanti** : tous les supports fonctionnent hors connexion |
| Documentation | Doxygen sur tout le code (corrigé et dépôt étudiant) ; mini-leçon Doxygen de 15 min en S1 ; TDD présenté le 5/01 |
| Dépôts | `cyberlog2027-correction` (privé), `cyberlog2027-etudiant` (modèle), `cyberlog2027-ressources` (public), `cyberlog2027-enseignant` (privé) ; dépôts des groupes `cyberlog2027-g23b` et `cyberlog2027-g14b` dans `LPROJET` ; anciens dépôts renommés `-2026` et archivés |
| Sockets, threads | Intégrés au projet, pas de TP séparé. Cours communs de 1 h le mardi (apport théorique, sans codage) |
| Stories fournies | US-11, US-13, US-14 : les étudiants les intègrent, les observent et les expliquent |
| Compétences évaluées à la soutenance | C01 30 %, C03 20 %, C08 25 %, C10 25 % (C10 : exploitation du serveur, US-14) |
| Revues | Deux : R1 (15/01), R2 (26/01) ; non notées, niveaux de 1 à 4 et retour oral |
| Soutenance | Individuelle, 10 min, sans anglais, sur une page personnelle (notée) ; une page commune au binôme est aussi remise (conservée). Les étudiants en attente restent dans la salle |
| Vocabulaire | « mini-projet Cyber » partout. L'ancien intitulé de l'épreuve n'est **pas** employé, même pour l'examen officiel |
| Commits | Auteur et committer : `lanaflon` (dépôts LPROJET) ou `svetlanapoplavskaya-collab` (dépôts 2027-2CIEL), sans ligne de co-auteur |

## 2. Planning détaillé

| Date | Créneau | Durée | Qui | Contenu | Document à utiliser | État |
|---|---|---|---|---|---|---|
| Mar. 5/01 | Cours commun | 1 h | G23B + G14B | Présentation, questionnaire, mini-projet Cyber, soutenance, méthode, cours TDD de 15 min | Guide v5, jour 1 | prêt |
| Mar. 5/01 | Séance | 2 h | Chaque groupe | Visual Studio, Git, GitHub, premier test ; en fin de séance : **choix des binômes** | Guide v5, jour 1 ; fiche Code::Blocks | prêt |
| Mer. 6/01 | Accomp. | 1 h | Chaque groupe | Scrum récapitulatif : rôles, événements, backlog, Kanban | Guide v5, jour 2 ; diapos, quiz, fiches | prêt |
| Ven. 8/01 | **S1** | 2 h | Chaque groupe | Accueil 5, rattrapage Git et VS 10, backlog 15, distribution des stories 10, conception 10, pause 10, Doxygen 15, premier test 15, tests de la story 20, bilan 10 | Cahier S1 (G23B, G14B) | prêt |
| Mar. 12/01 | | | | Pas d'école | | |
| Mer. 13/01 | Accomp. | 1 h | Chaque groupe | Programmation concurrente : processus, threads, course critique, mutex, sémaphore, interblocage | Guide v5, jour 4 ; diapos, quiz, cours corrigé | prêt |
| Ven. 15/01 | **S2** | 2 h | Chaque groupe | Code de US-02, revue R1, rétrospective du sprint 1 | Cahier S2 ; grille R1 | prêt (grille R1 nouvelle : à valider) |
| Mar. 19/01 | Cours commun | 1 h | G23B + G14B | Threads, mutex, sémaphore en C++ | Cours thread | prêt |
| Mar. 19/01 | **S3** | 2 h | Chaque groupe | Début du sprint 2 : US-05, US-06, US-11 | Cahier S3 | prêt |
| Mer. 20/01 | Accomp. | 1 h | Chaque groupe | API REST, JWT, sécurité (OWASP), exemple de JWT fourni hors connexion | Guide v5, jour 7 ; diapos, quiz, fiches | prêt (sujet à valider avec l'équipe pédagogique) |
| Ven. 22/01 | **S3 bis** | 2 h | Chaque groupe | Milieu du sprint 2 : US-13, `demo_threads` (prédire puis observer), ThreadSanitizer ; rattrapage | Cahier S3 bis ; fiche ThreadSanitizer | prêt ; JPO du 22/01 à vérifier |
| Mar. 26/01 | Cours commun | 1 h | G23B + G14B | Sockets, jeu de rôle « guichet » | Cours sockets ; jeu de rôle | prêt (jeu de rôle à valider) |
| Mar. 26/01 | **S4** | 2 h | Chaque groupe | Fin du sprint 2 : US-14, rafale, revue R2, fiche d'exploitation, Doxygen, conception, rétrospective | Cahier S4 | prêt |
| Mer. 27/01 | Accomp. | 1 h | Chaque groupe | Docker, en lecture | Guide v5, jour 10 ; diapos, quiz, fiches | prêt |
| Ven. 29/01 | **S5** | 2 h | Chaque groupe | Soutenances individuelles de 10 min, sans anglais | Cahier S5 ; feuilles de passage | prêt |
| Mar. 2/02 | Bonus | 2 h | Facultatif | Récapitulatif et ouverture POO, sans codage des étudiants | Guide `2027-08` | prêt ; évaluation STI du 1 au 3/02 à vérifier |
| Mer. 3/02 | Accomp. | 1 h | Chaque groupe | IA agentique, orchestration, outils gratuits, n8n | Guide v5, jour 13 ; diapos, quiz, fiches | prêt |
| Ven. 5/02 | Bonus | 2 h | En autonomie | Docker, guide pas à pas | Guides `2027-14` et `2027-15` | prêt ; CCF d'anglais du 5/02 à vérifier |

## 3. Backlog et distribution

| Sprint | Stories codées | Stories fournies | Points |
|---|---|---|---|
| Sprint 1 | US-01, US-02, US-03, US-04, US-10 (CI à vérifier) | | 13 |
| Sprint 2 | US-05, US-06 | US-11, US-13, US-14 | 6 + 7 = 13 |
| Bonus | US-07, US-08, US-09, US-12 | | 11 |

**G14B (4 binômes)**

| Binôme | Sprint 1 | Sprint 2 |
|---|---|---|
| B1 | US-01 | US-06 |
| B2 | US-02 (tests en S1, code en S2) | US-05 |
| B3 | US-03 | US-11 |
| B4 | US-04 et US-10 | US-13 et US-14 |

**G23B (3 binômes)**

| Binôme | Sprint 1 | Sprint 2 |
|---|---|---|
| B1 | US-01 et US-02 | US-06 |
| B2 | US-03 | US-11 et US-13 |
| B3 | US-04 et US-10 | US-05 et US-14 |

La distribution définitive se fait le 8/01, **selon le niveau** des binômes que tu auras observé (le plus à l'aise prend US-03). Pour G23B, le second Scrum Master est un binôme choisi par toi (par défaut B1).

## 4. Archiver 2026 et publier 2027 (à faire avant toute modification)

Je ne crée rien sur GitHub à ta place. Les nouveaux dépôts sont livrés dans le paquet `cyberlog2027-tout-LPROJET-17122026` : chaque dépôt est un dossier qui contient déjà l'historique Git. La checklist avec les commandes (`00-CHECKLIST-PUBLICATION-ET-PREPARATION`) donne toutes les commandes dans l'ordre.

**A. Archiver les anciens dépôts** (sur GitHub, pour chacun des quatre : `cyberlog-correction`, `cyberlog-etudiant`, `cyberlog-ressources`, `cyberlog-enseignant`)
1. Dans un terminal, dans le dépôt : `git switch main`, `git pull`, puis `git tag -a v2026 -m "CyberLog 2026 : version figée"` et `git push origin v2026`.
2. Sur GitHub : *Settings → General → Repository name* : ajouter `-2026` (par exemple `cyberlog-correction-2026`), puis, en bas de la page, *Archive this repository*.
3. Vérifier : `git tag` affiche `v2026` ; le dépôt apparaît « Archived ».

**B. Publier les nouveaux dépôts** (exemple pour la correction ; même démarche pour les autres)
1. Sur GitHub, créer un dépôt **vide** `LPROJET/cyberlog2027-correction` (privé), sans README ni licence.
2. Dans le dossier du dépôt : `git remote add origin https://github.com/LPROJET/cyberlog2027-correction.git`, puis `git push -u origin main`, puis `git push origin --all`. **Pas de `--tags`**, pas de `--mirror`, pas de `--force` : une étiquette `v…` lance la publication, qui échoue tant qu'il reste des tests en attente.
3. Pour le dépôt étudiant : mêmes commandes, puis *Settings → Template repository* (cocher) ; les dépôts des groupes se remplissent avec `git push g23b --all` et `git push g14b --all` (checklist, section 2e).
4. Vérifier : l'onglet *Actions* montre la CI ; `git config user.name` affiche `lanaflon`.

Si `git push` signale un conflit ou un refus, ne continue pas : relis `git status` et demande-moi.

## 5. Avancement des lots

| Lot | Contenu | État |
|---|---|---|
| Lot 1 | Ce récapitulatif, le guide pas à pas (v5), la checklist, les 5 documents à imprimer | **mis à jour** le 17/12 |
| Lot 2 | Code corrigé avec Doxygen et un commit par story ; dépôt étudiant (tests « à trous », branches `fourni/`, `bonus/` et points de reprise `depart-seance-N`) ; 25 diagrammes complets, dont 20 à compléter ; documents idéaux ; fiches de story ; guides ; cours C++ avec chapitre sur les classes ; `serveur_sans_mutex` | **livré** (Doxygen non vérifié localement) |
| Lot 3 | Dépôts documentaires `cyberlog2027-ressources` (public) et `cyberlog2027-enseignant` (privé) : pages HTML par groupe et par binôme, guides, cours, kanban, cahiers de séance, récapitulatifs, soutenance, PDF à imprimer par séance, guides de codage pas à pas et solutions, présentation des diagrammes, dossier client (cahier des charges, analyse et conception), rapport de cohérence 2027 | **livré** le 14/12 |
| Lot 4 | Supports des mercredis (diapositives, fiches, quiz du 6/01, 13/01, 20/01, 27/01, 3/02), fiches Code::Blocks et ThreadSanitizer, jeu de rôle du guichet, grille R1 et feuilles de rotation (à valider) | **livré** le 17/12 ; rien n'a été essayé en salle |
