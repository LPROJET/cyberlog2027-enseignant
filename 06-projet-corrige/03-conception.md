# 03 - Dossier de conception (corrigé)

Ce dossier répond à : **comment est construit le système ?** Il contient **tous** les diagrammes du projet. Chacun existe en version complète (`<nom>.png`) et en version à compléter (`<nom>-a-completer.png`), et est décrit par un texte dans `diagrammes/descriptions.md`. Les sources (Graphviz et Python) sont dans `diagrammes/sources/`.

## 1. Vue d'ensemble
CyberLog est un programme **en modules simples** : `Journal` lit, `Detection` applique les règles, `Rapport` écrit, `main` orchestre et chronomètre. Un second programme, `serveur`, utilise `Protocole`, un `CompteurProtege` (mutex) et un `Semaphore`.

## 2. Les diagrammes
| Diagramme | Fichier | Question | À compléter par (story) |
|---|---|---|---|
| Cas d'utilisation | `uml-cas-utilisation` | Qui fait quoi ? | **tous, S1** |
| Exigences (SysML) | `sysml-exigences` | Que garantir, qui le prouve ? | **tous, S1** |
| Déploiement de la CI | `uml-deploiement-ci` | Où tournent compilation, tests, documentation ? | **tous, S1** |
| Blocs (SysML) | `sysml-bdd` | De quoi est-il fait ? | **tous, S1** |
| Classes | `uml-classes` | Quels modules et données ? | US-03 |
| Évolution : hiérarchie de règles (facultatif) | `uml-classes-evolution` | Et si les règles devenaient des classes ? | aucune (diagramme de réflexion, sans version à compléter) |
| Blocs internes (SysML) | `sysml-ibd` | Qu'est-ce qui circule ? | US-06 |
| Séquence | `uml-sequence` | Dans quel ordre ? | US-01, US-02 |
| Activité | `uml-activite` | Quel algorithme, erreurs comprises ? | US-05, US-11 |
| États du programme (SysML) | `sysml-etats` | Quels états ? | US-05 |
| États : ligne du journal | `etat-ligne-journal` | Valide, rejetée, ignorée ? | US-01, US-02 |
| États : user story | `etat-user-story` | Cycle de vie d'une story | US-06 |
| États : pull request | `etat-pull-request` | Cycle de vie d'une PR | US-04, US-10 |
| États : fichier Git | `etat-fichier-git` | Quelle commande, quel état ? | US-04, US-10 |
| États : exécution de la CI | `etat-execution-ci` | Coche verte ou croix rouge ? | US-10 |
| États : force brute d'une IP | `etat-force-brute-ip` | Quand alerter ? | US-03 |
| Séquence des threads | `uml-sequence-parallele` | Que fait chaque thread ? | US-13 |
| États : thread | `etat-thread` | Quand un thread attend-il ? | US-13 |
| Séquence du serveur | `uml-sequence-serveur` | Que se passe-t-il pour un client ? | US-14 |
| Déploiement réseau | `uml-deploiement-reseau` | Où est chaque élément ? | US-14 |
| États : connexion cliente | `etat-connexion-client` | Que devient une connexion ? | US-14 |
| Chronologies (3 images) | `thread-data-race`, `thread-mutex`, `thread-semaphore` | Pourquoi mutex, pourquoi sémaphore ? | US-13 |
| Gantt | `gantt` | Quand fait-on quoi ? | **tous, S1** |

Papier ou Visual Paradigm (facultatif) : au choix de chaque équipe. Le dossier doit contenir, pour chaque diagramme à compléter, **la photo ou l'export** et **quelques phrases** qui l'expliquent.

## 3. Découpage en modules
| Module | Fichiers | Responsabilité | Dépend de |
|---|---|---|---|
| Journal | `src/journal.h/.cpp` | texte → `LogEntry`, rejets | rien |
| Detection | `src/detection.h` ; `forcebrute.cpp`, `forcebrute_rapide.cpp`, `regles.cpp`, `compromission.cpp`, `analyse.cpp`, `detection.cpp` | 4 règles, assemblage, tri | `LogEntry`, `Alerte` |
| Rapport | `src/rapport.h/.cpp` | écrire le rapport dans un flux | `Alerte` |
| Chrono | `src/chrono_simple.h` | mesurer un temps | rien |
| Arguments | `src/arguments.h/.cpp` | options de la ligne de commande | rien |
| Threads | `src/parallele.*`, `compteur.*`, `semaphore.*`, `fichiers.cpp` | analyse parallèle, mutex, sémaphore | Detection, Journal |
| Réseau | `src/reseau.h`, `ecoute.h`, `protocole.h` | sockets, protocole | Journal |
| Programmes | `app/main.cpp`, `app/serveur.cpp` | `cyberlog`, `serveur`, `serveur_sans_mutex` | tous |
| Outils | `outils/*.cpp` | générateur, banc d'essai, client, rafale | selon l'outil |

**Pourquoi `lireFlux` prend un `std::istream&` ?** On teste la lecture avec du texte écrit dans le test, sans fichier. **Pourquoi `repondre` est une fonction à part (et non du code dans `serveur.cpp`) ?** On teste le protocole sans réseau.

## 4. Algorithmes à comprendre
- **Lecture d'une ligne** : retirer le `\r` → découper sur `;` → exiger 5 champs → vérifier chacun → remplir. Toute anomalie : `false`.
- **Force brute, version simple** : pour chaque échec, parcourir tout le journal pour compter les échecs de la même IP dans `[t, t+60[`. Coût en O(n²).
- **Force brute, version rapide** : regrouper les horodatages d'échecs par IP (`std::map`), trier, regarder si l'élément `i+4` est à moins de 60 s de l'élément `i`. Coût en O(n log n). Même résultat que la version simple (test d'équivalence).
- **Succès après échecs** : pour chaque IP, trouver la première rafale de `seuil` échecs en moins de `fenetre` secondes, puis un `LOGIN` réussi de la même IP, avec `t >= fin de rafale` et `t < fin + fenetre` : une alerte CRITIQUE.
- **Tri** : `std::stable_sort`, niveau décroissant puis horodatage croissant.
- **Analyse parallèle** : un thread par règle, `join()`, fusion, tri : même résultat que la version séquentielle.
- **Serveur** : `accept()` en boucle ; un thread par client ; le thread prend une place du sémaphore, répond ligne par ligne (`repondre`), rend la place.

## 5. Mutex et sémaphore : à ne pas confondre
| | Mutex | Sémaphore |
|---|---|---|
| Rôle | **un seul** thread à la fois dans une section critique | **au plus N** threads à la fois |
| Ici | protège le compteur de requêtes | limite les clients servis (4) |
| Sans lui | des requêtes perdues (par exemple `79967` au lieu de `80005`) | trop de clients à la fois |

## 6. Gestion des erreurs
| Situation | Réaction |
|---|---|
| aucun argument, option inconnue ou valeur invalide | usage sur `std::cerr`, code 1 |
| fichier introuvable | message sur `std::cerr`, code 1 |
| ligne invalide (fichier ou `LOG`) | ignorée et comptée / `REJET` |
| fichier vide | rapport à zéro alerte, code 0 |
| commande réseau inconnue | `ERREUR commande inconnue` |
| port occupé | message, code 1 |

## 7. Stratégie de test
| Niveau | Où | Quoi |
|---|---|---|
| Unitaire | `test_journal`, `test_forcebrute`, `test_regles`, `test_compromission`, `test_rapport`, `test_arguments`, `test_protocole` | une fonction à la fois, cas nominaux **et limites** |
| Concurrence | `test_mutex`, `test_semaphore`, `test_parallele` | résultats exacts avec plusieurs threads ; ThreadSanitizer en CI |
| Intégration | `test_integration` | journal + détection + tri sur `exemple.log` |
| Équivalence et performance | `test_performance` | version rapide = version simple |
| Recette | `06-cahier-recette.md` | le programme fini, vu du client |
| Réseau, de bout en bout | `rafale` en CI | 4 clients × 20 000 messages |

## 8. Intégration continue et documentation
`ci.yml` : compilation et tests sous Ubuntu **et** Windows ; banc d'essai ; rapport ; serveur + rafale ; ThreadSanitizer ; **Doxygen**. Voir `guides/guide-integration-continue.md` et `guides/guide-doxygen.md`.

## 9. Décisions de conception
| N° | Décision | Alternatives écartées | Raison |
|---|---|---|---|
| D1 | Code procédural simple (structures et fonctions) | hiérarchie de classes `Regle` | compréhension d'abord ; extension proposée |
| D2 | Mini bibliothèque de tests intégrée | GoogleTest téléchargé | aucun accès réseau, compilation identique partout |
| D3 | Horodatage numérique | dates ISO 8601 | pas d'analyse de date à écrire |
| D4 | `std::map` pour regrouper par IP | `unordered_map` | ordre déterministe, plus facile à tester |
| D5 | Rapport sans accent | UTF-8 | la console Windows affiche mal les accents |
| D6 | Un thread par client | pool de threads, `select` | simple à expliquer ; le sémaphore limite la charge |
| D7 | Protocole texte en clair | TLS | périmètre du projet ; limite assumée (cahier des charges, § 7) |
| D8 | Deuxième exécutable `serveur_sans_mutex` | option d'exécution | même code source, comportement différent **à la compilation**, sans risque dans le programme livré |

## 10. Pour aller plus loin
Classe abstraite `Regle` ; pool de threads ; dates ISO 8601 ; sortie CSV ; TLS.
