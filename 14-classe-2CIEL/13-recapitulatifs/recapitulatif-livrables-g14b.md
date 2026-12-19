# Récapitulatif des livrables : Groupe G14B (enseignante)

Pour chaque binôme et chaque séance : ce que tu dois trouver sur **GitHub**, dans le **code**, dans les **documents** et dans les **autres** livrables (CI, Doxygen, Kanban). Dépôt : `2027-2CIEL/cyberlog2027-g14b`.

## Binôme B1 : US-01 puis US-06 (6 points)

| Séance | GitHub | Code | Documents | Autres |
|---|---|---|---|---|
| S1 | branche `feature/us-01-charger-logs`, issues et Kanban ; dépôt créé | premier test complété (`tests/test_journal.cpp`) | diagrammes de cadrage (collectifs) | projet ouvert dans Visual Studio, compile |
| S2 | PR de US-01, relue par B2, fusionnée | US-01 : src/journal.cpp (lireFlux) | diagrammes : etat-ligne-journal, uml-sequence | CI verte ; tests : Journal.FluxVide, Journal.FichierExemple |
| S3 | PR de US-06, relue par B2, fusionnée | US-06 : src/analyse.cpp, src/rapport.cpp | diagrammes : sysml-ibd, etat-user-story | tests : Analyser.*, Rapport.*, Integration.* |
| S3 bis | PR de diagramme/Doxygen (branche docs/...), relue par B2 | commentaires Doxygen | diagramme du binôme | fiche d'expérience (S3 bis) |
| S4 | PR de diagramme/Doxygen (branche docs/...), relue par B2 | commentaires Doxygen | diagramme du binôme ; recette CR-01 à CR-05 | Doxygen sans avertissement ; recette CR-01 à CR-05 rejouée en Release |
| S5 | tag `v1.0.0` (B1 ou Scrum Master) | - | page personnelle de chaque étudiant, page commune du binôme | soutenance 10 min |

## Binôme B2 : US-02 puis US-05 (5 points)

| Séance | GitHub | Code | Documents | Autres |
|---|---|---|---|---|
| S1 | branche `feature/us-02-lignes-invalides`, issues et Kanban | premier test complété (`tests/test_journal.cpp`) | diagrammes de cadrage (collectifs) | projet ouvert dans Visual Studio, compile |
| S2 | PR de US-02, relue par B3, fusionnée | US-02 : src/journal.cpp (lireLigne) | diagrammes : etat-ligne-journal, uml-sequence | CI verte ; tests : Journal.* (11 autres tests) |
| S3 | PR de US-05, relue par B3, fusionnée | US-05 : src/regles.cpp (detecterHorsHoraires) | diagrammes : sysml-etats, uml-activite | tests : HorsHoraires.* (7 tests) |
| S3 bis | PR de diagramme/Doxygen (branche docs/...), relue par B3 | commentaires Doxygen | diagramme du binôme | fiche d'expérience (S3 bis) |
| S4 | PR de diagramme/Doxygen (branche docs/...), relue par B3 | commentaires Doxygen | diagramme du binôme ; recette CR-06 à CR-10 | Doxygen sans avertissement ; recette CR-06 à CR-10 rejouée en Release |
| S5 | tag `v1.0.0` (B1 ou Scrum Master) | - | page personnelle de chaque étudiant, page commune du binôme | soutenance 10 min |

## Binôme B3 : US-03 puis US-11 (7 points)

| Séance | GitHub | Code | Documents | Autres |
|---|---|---|---|---|
| S1 | branche `feature/us-03-force-brute`, issues et Kanban | premier test complété (`tests/test_forcebrute.cpp`) | diagrammes de cadrage (collectifs) | projet ouvert dans Visual Studio, compile |
| S2 | PR de US-03, relue par B4, fusionnée | US-03 : src/forcebrute.cpp | diagrammes : etat-force-brute-ip, uml-classes | CI verte ; tests : ForceBrute.* (10 tests) |
| S3 | PR de US-11, relue par B4, fusionnée | US-11 : src/compromission.cpp (fourni), src/analyse.cpp | diagrammes : (diagramme du binôme au choix) | tests : Compromission.*, Integration.FichierExemple (3 alertes deviennent 4) |
| S3 bis | PR de diagramme/Doxygen (branche docs/...), relue par B4 | commentaires Doxygen | diagramme du binôme | fiche d'expérience (S3 bis) |
| S4 | PR de diagramme/Doxygen (branche docs/...), relue par B4 | commentaires Doxygen | diagramme du binôme ; recette CR-11 à CR-15 | Doxygen sans avertissement ; recette CR-11 à CR-15 rejouée en Release |
| S5 | tag `v1.0.0` (B1 ou Scrum Master) | - | page personnelle de chaque étudiant, page commune du binôme | soutenance 10 min |

## Binôme B4 : US-04 + US-10 puis US-13 + US-14 (8 points)

| Séance | GitHub | Code | Documents | Autres |
|---|---|---|---|---|
| S1 | branche `feature/us-04-liste-noire`, issues et Kanban | premier test complété (`tests/test_regles.cpp`) | diagrammes de cadrage (collectifs) | projet ouvert dans Visual Studio, compile |
| S2 | PR de US-04, US-10, relue par B1, fusionnée | US-04 : src/regles.cpp (detecterListeNoire); US-10 : .github/workflows/ci.yml (fourni) | diagrammes : etat-pull-request, etat-fichier-git, etat-execution-ci | CI verte ; tests : ListeNoire.* (3 tests) ; CI verte sur la première PR |
| S3 | PR de diagramme/Doxygen (branche docs/...), relue par B1 | commentaires Doxygen | diagramme du binôme | - |
| S3 bis | PR de US-13, relue par B1, fusionnée | US-13 : src/parallele.*, src/compteur.*, src/semaphore.* (fournis), outils/demo_threads.cpp | diagrammes : thread-data-race, thread-mutex, thread-semaphore | tests : Parallele.*, Mutex.*, Semaphore.* |
| S4 | PR de US-14, relue par B1, fusionnée | US-14 : app/serveur.cpp, outils/client.cpp, outils/rafale.cpp (fournis) | diagrammes : uml-sequence-serveur, uml-deploiement-reseau, etat-connexion-client | tests : Protocole.* ; en réel : rafale 4 20000 ; recette CR-16 à CR-21 rejouée en Release |
| S5 | tag `v1.0.0` (B1 ou Scrum Master) | - | page personnelle de chaque étudiant, page commune du binôme | soutenance 10 min |

