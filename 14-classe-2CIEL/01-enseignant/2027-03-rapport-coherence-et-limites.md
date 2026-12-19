# CyberLog 2027 : rapport de cohérence et limites connues

*Document enseignant · mis à jour le 14 décembre 2026 (relecture ligne à ligne)*

## 1. Ce qui a été vérifié

| Point | Résultat |
| --- | --- |
| Calendrier | 6 séances : S1 8/01, S2 15/01, S3 19/01, S3 bis 22/01, S4 26/01, S5 29/01 (soutenances). Sprint 1 = S1 + S2, sprint 2 = S3 + S3 bis + S4. Accompagnements du mercredi : 6, 13, 20 et 27/01, 1 h par groupe, sans code. Même calendrier partout |
| Placement des stories | S3 : US-05, US-06, US-11 ; S3 bis : US-13 ; S4 : US-14, revue R2, Doxygen, dossier de conception, recette, rétrospective |
| Backlog | 14 stories : 10 obligatoires (26 points) et 4 bonus (11 points), formulé de la même façon dans tous les documents |
| Scrum Master | Groupe G23B : B1, B2, B3, B3, B1 ; groupe G14B : B1, B2, B3, B3, B4 (S1, S2, S3, S3 bis, S4) |
| Cours communs | 19/01 threads, mutex, sémaphore ; 26/01 sockets, sans TP |
| Vocabulaire | « mini-projet Cyber » partout ; « point de séance » (un seul nom pour ce moment) ; l'ancien intitulé de l'épreuve n'est pas employé |
| Noms de branches | `feature/us-xx-...` en minuscules partout, y compris dans les guides de codage ; `fourni/US-xx-...`, `bonus/US-xx-...`, `depart-seance-N` |
| Liens | Toutes les pages HTML des deux dépôts : aucun lien interne cassé |
| Points de reprise | `depart-seance-3`, `3bis`, `4`, `5` : compilés sans avertissement ; `3bis`, `4` et `5` passent tous leurs tests (55, 64, 71) ; `3` n'échoue que sur les tests à trous et sur US-05/US-06, par construction |
| Code du corrigé | Compilé en Release sans avertissement ; 79 tests, 0 échec ; la sortie de `cyberlog data/exemple.log` est identique à celle des documents (10 lignes, 1 rejet, 4 alertes) |
| Cahier de recette | Les cas CR-03, 04, 08, 10 à 13, 16 et 21 rejoués ; CR-17 à 20 rejoués sous Linux |
| Mesures de performance | Refaites (médiane de 3) : 100 160 lignes en 34,6 ms (séquentiel) et 20,0 ms (`--parallele`) ; tableau du dossier, du cours C++ et du cahier de recette alignés |
| Cours C++ débutant | Lu en entier ; les 10 programmes complets compilent (`-Wall -Wextra`) et affichent ce que le cours annonce ; exemple de test rouge remplacé par un vrai test du projet ; chapitre 16 « Les classes » ajouté (chapitres 16 et 17 décalés en 17 et 18) |
| Diagrammes | 25 diagrammes : 24 + `uml-classes-evolution` (évolution par hiérarchie de règles, sans version à compléter). Texte agrandi pour l'impression A4 : séquences, déploiement de la CI, Gantt |
| Nouveaux documents | `guide-git-reference` (11 p.), `guide-poste-pret`, `fiche-survie-git-cmake` (1 page A4, ajoutée aux impressions de S1), 7 fiches de suivi de binôme, exercices 7 et 8 de classes (corrigés compilés), exercice CI-7 (journal d'échec **réel**, obtenu en cassant deux tests), répétition à blanc, synthèse courte du dossier client (3 pages) |
| Commits | Auteur et committer `lanaflon`, sans co-auteur, dans les deux historiques |

## 2. Corrections faites pendant la relecture

- **Backlog** : « 14 stories, 26 points » (ambigu) remplacé par « 10 obligatoires (26 points) et 4 bonus (11 points) ».
- **Accompagnements** : mercredis 6, 13, 20 et 27/01 puis 3/02 (1 h par groupe) ; ancienne mention du seul 13/01 retirée.
- **Branches** : `feature/US-` devenu `feature/us-` dans le guide Git, le guide des branches et les guides de codage.
- **Guide Git** : séparateur du tableau des TP, ancien nom du point de début de séance remplacé par « point de séance », dépôts de groupe créés vides par l'enseignante puis remplis par `git push gN --all` (points de reprise inclus).
- **Guide Visual Paradigm** : remis à jour (liste des diagrammes, acteurs, exigences EX-01 à EX-15, numérotation).
- **Descriptions des diagrammes** : « cinq acteurs » corrigé en quatre ; nouvelle entrée `uml-classes-evolution`.
- **Performance** : tableau, rapports de croissance et chiffre de CR-14 mis à jour.
- **Fiches de story** : « TCP » (US-14) et « IP » (US-04) en majuscules.
- **Cours C++** : exemple de test en échec corrigé (vrai nom de test, vraie ligne, vrai message), tableau de la complexité, nouveau chapitre sur les classes.
- **Libellés du registre** : « 22 diagrammes » et « 100 160 lignes en 31,9 ms » mis à jour.

## 3. Limites de la relecture

- Relus ligne à ligne : documents 00 à 08, les 14 fiches de story, la description des diagrammes, onze guides dont le cours C++, le dossier client.
- **Non relus ligne à ligne** : les cahiers de séance, les guides de binôme, les feuilles de passage et les documents du lot 1. Ils sont générés à partir de données communes (calendrier, répartition, Scrum Master) ; leurs dates, noms de branches et points ont été contrôlés par recherche et par des scripts, pas phrase par phrase.

## 4. Limites connues (à connaître avant le 5/01)

1. **Doxygen** : les commentaires, le `Doxyfile` et l'étape de CI sont écrits mais n'ont **pas** été exécutés ici. À tester sur ta machine avant la séance S4.
2. **Windows, Visual Studio 2022, MSVC** : le code a été compilé et testé sous Linux (GCC, CMake, ThreadSanitizer). Les sockets sous Windows (Winsock) et l'ouverture du dossier dans Visual Studio n'ont pas été exécutés. À essayer une fois sur un poste du lycée.
3. **Nombre d'étudiants** : 2 étudiants par binôme, soit 14 étudiants (groupe G23B : 3 binômes ; groupe G14B : 4 binômes). C'est un fait donné, pas une hypothèse : les exemplaires des PDF à imprimer et les feuilles de passage en partent. Si un binôme change de taille, il faut régénérer ces documents.
4. **GitHub Pages** : les pages sont prêtes (`.nojekyll`) mais la publication n'a pas été testée ; elle dépend de l'organisation 2027-2CIEL.
5. **Import TimePerformance** : non testé.
6. **Barème** : à ta demande, le barème (C01 30 %, C03 20 %, C08 25 %, C10 25 %, soit 6, 4, 5, 5 points sur 20) figure dans le récapitulatif des livrables des étudiants.
7. **Rafale** : le serveur sert au plus 4 clients à la fois (sémaphore) ; le résultat attendu reste `requetes=80005` avec mutex, environ 79 967 sans.
8. **Diagrammes complets réservés à l'enseignante** (fait, à ta demande) : la présentation des diagrammes, le dossier client, sa synthèse courte et les 25 images complètes sont **seulement** dans `cyberlog2027-enseignant`. Le dépôt public contient les diagrammes à compléter, les schémas de threads et le diagramme d'évolution `uml-classes-evolution` (facultatif, sans version à compléter). Si des documents publics citaient un diagramme complet, ils renvoient à l'enseignante.
9. **Hiérarchie de règles** : `Regle` et `Analyseur` sont une proposition d'évolution. Elles ne sont pas dans le code livré.
10. **Guide de référence Git et GitHub** : adapté du document « Git et GitHub pour l'équipe Cyberlog » que tu m'as transmis. Les séquences de commandes **locales** (init, branches, restore, stash, push refusé puis `pull --rebase`, conflit puis `merge --abort`, `reset`, `revert`, `reflog`, `tag`, `bisect`, `blame`, `clean -n`, `branch -d/-D`) ont été **exécutées** dans un dépôt de test avec un dépôt « distant » local. Les commandes `gh` et les **menus de GitHub** (Settings, Rulesets, *Include all branches*, *Squash and merge*) ne l'ont pas été : à vérifier avec la répétition à blanc.
11. **Scripts `verifier-poste`** : la version `.sh` a été exécutée (poste complet, poste sans identité Git). La version `.ps1` (Windows) n'a **pas** été exécutée.
12. **Le second document transmis** (« Guide pas à pas Git et GitHub, étudiant par étudiant ») concerne un autre projet : surveillance d'un vivarium, option A, MQTT/ESP32. Il n'a **pas** été ajouté tel quel aux dépôts CyberLog (autre projet, autre vocabulaire). Ses idées utiles (les « huit gestes », les « quatre interdits », la checklist de fin de séance, la demande d'aide efficace) sont reprises dans `guide-git-reference`.
13. **Google Fonts** est bloqué dans l'environnement de test : seule différence visible, la police de repli des pages HTML.

## 5. Ce qui reste à ta main

- Créer les dépôts sur GitHub (je ne crée rien sur GitHub) ; pousser les zips livrés (l'historique Git est déjà dedans).
- Activer GitHub Pages sur `cyberlog2027-ressources` (public). Garder `cyberlog2027-enseignant` **privé**.
- Relire les cahiers de séance avant impression.
