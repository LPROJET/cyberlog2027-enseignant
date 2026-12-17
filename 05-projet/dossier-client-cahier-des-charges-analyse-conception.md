# CyberLog : cahier des charges, analyse et conception

**Client : centre de supervision de sécurité (SOC)** · Projet : mini-projet Cyber · Version 1.0 · décembre 2026 · Livraison prévue le 29 janvier 2027

## Lecture du document

Ce dossier présente CyberLog, le logiciel que le SOC a demandé : ce qu'il doit faire (cahier des charges), comment on comprend le besoin (analyse) et comment il est construit (conception). Il ajoute la manière dont on le vérifie (tests, recette, performance), les points de sécurité et de protection des données, et le planning de réalisation.

Chaque schéma est suivi d'un texte qui l'explique : on peut lire le texte sans le schéma, ou l'inverse. Les termes techniques sont définis dans le glossaire de l'annexe A.

# 1. Présentation du projet

## 1.1 Contexte et objectif

Un SOC reçoit chaque jour des journaux de connexions de plusieurs milliers de lignes. Les lire à la main est long et peu fiable. Le SOC demande **CyberLog** : un outil qui repère automatiquement les comportements suspects, résume le résultat dans un rapport, et peut collecter des lignes de journal envoyées par d'autres machines.

CyberLog est un programme en **C++17**. Il se compose de deux exécutables : `cyberlog` (analyse un fichier de journal) et `serveur` (reçoit des lignes par le réseau).

## 1.2 Parties prenantes

| Rôle | Ce qu'il attend de CyberLog |
|---|---|
| Analyste SOC | utilisateur principal : analyser un journal et lire le rapport |
| Responsable SOC | commanditaire : valide le cahier des charges et signe la recette |
| Exploitant | lance le serveur de collecte et consulte ses statistiques |
| Équipe de développement | construit, teste et documente le logiciel |
| Enseignant | représente le client (Product Owner) et évalue le projet |

## 1.3 Périmètre

**Dans le périmètre** : lecture d'un fichier de journal ; quatre règles de détection ; rapport trié ; mesure du temps d'analyse ; options de ligne de commande ; serveur de collecte TCP.

**Hors périmètre** : interface graphique, base de données, chiffrement TLS, authentification des clients, envoi d'e-mails. Ces points sont des évolutions possibles (paragraphe 6.3).

## 1.4 Contraintes

- C++17, CMake, Visual Studio 2022 (Windows) et g++ (Linux) ;
- GitHub et GitHub Actions pour le code et l'intégration continue ;
- aucune dépendance externe : une mini-bibliothèque de tests est intégrée au projet ;
- réalisation en 6 séances de 2 heures, en binômes ;
- sorties du programme sans accent (la console Windows les affiche mal).

# 2. Expression du besoin

## 2.1 Format du journal

Une ligne décrit un événement : `horodatage;ip;utilisateur;evenement;resultat`.

| Champ | Contenu |
|---|---|
| `horodatage` | secondes écoulées depuis le 01/01/1970 00:00 UTC |
| `ip` | adresse IP à l'origine de l'événement |
| `utilisateur` | identifiant de l'utilisateur concerné |
| `evenement` | `LOGIN`, `LOGOUT`, `FILE_ACCESS` ou `SUDO` |
| `resultat` | `SUCCESS` ou `FAIL` |

Une ligne mal formée est **ignorée et comptée** dans les lignes rejetées. Une ligne vide est ignorée **sans** être comptée. Les fins de ligne Windows (`\r\n`) et Linux (`\n`) sont acceptées.

## 2.2 Règles de détection

| Règle | Condition | Niveau |
|---|---|---|
| Force brute | au moins 5 échecs `LOGIN` de la même IP dans une fenêtre de 60 s (début inclus, fin exclue) ; une alerte par IP | 2 (ELEVEE) |
| Liste noire | un événement vient d'une IP de la liste noire ; une alerte par IP | 3 (CRITIQUE) |
| Hors horaires | un `LOGIN` réussi dont l'heure UTC est inférieure à 7 ou supérieure ou égale à 20 ; une alerte par connexion | 1 (MOYENNE) |
| Succès après échecs | un `LOGIN` réussi de la même IP moins de 60 s après la fin d'une rafale de 5 échecs ; une alerte par IP | 3 (CRITIQUE) |

Le seuil (5 échecs) et la fenêtre (60 s) se règlent avec `--seuil` et `--fenetre`. Pourquoi 5 et 60 ? Un seuil trop bas produit des fausses alertes (un utilisateur qui se trompe de mot de passe), un seuil trop haut laisse passer les attaques lentes ; 5 échecs en 60 s est une valeur courante et réglable.

## 2.3 Rapport

Le rapport est écrit à l'écran ou, si l'on donne un second argument, dans un fichier. Il ne contient pas d'accent. Les alertes sont triées par niveau décroissant, puis par horodatage croissant ; 20 alertes sont détaillées au plus, la suite est résumée par `... (N alertes supplementaires)`.

Exemple obtenu avec le fichier d'exemple `data/exemple.log` (10 lignes valides, 1 rejetée) :

```
=== Rapport CyberLog ===
Lignes analysees : 10
Lignes rejetees : 1
Alertes : 4 (Critique=2, Elevee=1, Moyenne=1)
Duree d'analyse : 0.0 ms
--- Detail ---
[CRITIQUE] t=1767254420 ip=203.0.113.7 SuccesApresEchecs : connexion reussie de root depuis 203.0.113.7 juste apres 5 echecs (compte compromis ?)
[CRITIQUE] t=1767254500 ip=203.0.113.66 ListeNoire : adresse IP de la liste noire : 203.0.113.66
[ELEVEE] t=1767254405 ip=203.0.113.7 ForceBrute : 5 echecs de connexion en 60 s depuis 203.0.113.7
[MOYENNE] t=1767236400 ip=10.0.0.5 HorsHoraires : connexion de bob a 3 h UTC (hors horaires)
```

## 2.4 Serveur de collecte

Le serveur reçoit des lignes de journal par le réseau (TCP, port **5000** par défaut). Le dialogue est en texte, une commande par ligne. À la connexion, le serveur répond `CYBERLOG pret`.

| Commande | Réponse |
|---|---|
| `PING` | `PONG` |
| `LOG <ligne>` | `OK` si la ligne est valide, `REJET` sinon |
| `STATS` | `STATS requetes=N` |
| `QUIT` | `BYE`, puis fermeture de la connexion |
| autre | `ERREUR commande inconnue` |

Toute requête (`STATS` et `QUIT` compris) est comptée. Le serveur sert **au plus 4 clients à la fois** (valeur réglable) grâce à un sémaphore ; le compteur de requêtes est protégé par un mutex pour rester exact quand plusieurs clients écrivent en même temps.

## 2.5 Exigences

Le tableau liste les 15 exigences, leur critère mesurable et le cas de recette qui les vérifie (chapitre 5).

| ID | Exigence | Type | Critère mesurable | Recette |
|---|---|---|---|---|
| EX-01 | Lire un fichier de logs donné en argument | fonctionnelle | Lignes analysees : 10 sur exemple.log | CR-01 |
| EX-02 | Ignorer et compter les lignes invalides | fonctionnelle | Lignes rejetees : 1 | CR-01 |
| EX-03 | Détecter la force brute | fonctionnelle | 5 échecs en 59 s : alerte ; en 60 s : aucune | CR-02 à CR-04 |
| EX-04 | Détecter la liste noire | fonctionnelle | 203.0.113.66 : 1 alerte CRITIQUE | CR-05 |
| EX-05 | Détecter les connexions hors horaires | fonctionnelle | bob à 03:00 : 1 alerte MOYENNE | CR-06 |
| EX-06 | Trier les alertes | fonctionnelle | CRITIQUE, ELEVEE, MOYENNE | CR-07 |
| EX-07 | Rapport à l'écran ou dans un fichier | fonctionnelle | 2e argument : fichier créé, écran vide ; limite de 20 | CR-08, CR-09 |
| EX-08 | Analyser 100 000 lignes en moins de 2 s | performance | Duree d'analyse < 2000 ms en Release | CR-14 |
| EX-09 | Fichier introuvable | fonctionnelle | message sur std::cerr, code 1 | CR-10 |
| EX-10 | Fichier vide | fonctionnelle | 0 ligne, 0 alerte, code 0 | CR-11 |
| EX-11 | Fins de ligne Windows ou Linux | compatibilité | même rapport avec crlf.log | CR-12 |
| EX-12 | Alerter d'un succès juste après une force brute | fonctionnelle | alerte CRITIQUE SuccesApresEchecs sur exemple.log | CR-15 |
| EX-13 | Régler seuil et fenêtre (--seuil, --fenetre) | fonctionnelle | --seuil 3 --fenetre 30 change le résultat ; valeur invalide : code 1 | CR-16 |
| EX-14 | Recevoir des lignes par le réseau | fonctionnelle | PING → PONG ; LOG valide → OK ; invalide → REJET | CR-17, CR-18 |
| EX-15 | Compter exactement les requêtes de 4 clients simultanés | fiabilité | rafale 4 20000 : STATS requetes=80005 | CR-19 |

Le schéma de la figure 1 relie chaque exigence au cas de recette qui la vérifie (`verifiedBy`) et au bloc du logiciel qui la satisfait (`satisfy`). Une exigence sans cas de recette ne serait pas vérifiable ; une exigence sans bloc ne serait pas réalisée.

![Figure 1. Exigences, traçabilité vers la recette et vers les blocs (SysML)](dossier-client-diagrammes/sysml-exigences.png)

# 3. Analyse

L'analyse répond à la question : **que doit faire le système, vu de l'extérieur ?**

## 3.1 Acteurs et cas d'utilisation

| Acteur | Cas d'utilisation |
|---|---|
| Analyste SOC | Analyser un fichier de logs ; Produire le rapport ; Enregistrer le rapport |
| GitHub Actions (système) | Compiler et tester automatiquement |
| Machine cliente (système) | Envoyer des lignes de journal par le réseau |
| Exploitant | Consulter les statistiques du serveur |

La figure 2 montre ces acteurs autour du système. Le cas « Analyser un fichier de logs » **inclut** (`«include»`) la lecture du journal et les quatre règles de détection : elles sont toujours exécutées. « Enregistrer le rapport dans un fichier » **étend** (`«extend»`) « Produire le rapport » : c'est une option, utilisée seulement si l'on donne un second argument.

![Figure 2. Cas d'utilisation de CyberLog (UML)](dossier-client-diagrammes/uml-cas-utilisation.png)

## 3.2 Scénarios

**Analyser un fichier de logs** (acteur : analyste SOC ; précondition : un fichier de journal existe).

1. L'analyste lance `cyberlog fichier.log`.
2. Le système lit et valide le journal.
3. Il applique les quatre règles de détection.
4. Il trie les alertes.
5. Il affiche le rapport.

Variantes : options `--seuil`, `--fenetre`, `--parallele` (étape 1) ; fichier introuvable : message sur la sortie d'erreur et code de retour 1 (étape 2) ; fichier vide : rapport sans alerte (étape 2) ; un second argument : le rapport est écrit dans ce fichier (étape 5).

**Envoyer des lignes par le réseau** (acteur : machine cliente ; précondition : le serveur écoute).

1. La machine se connecte.
2. Le serveur répond `CYBERLOG pret`.
3. La machine envoie `LOG ...`.
4. Le serveur répond `OK` ou `REJET`.
5. La machine envoie `QUIT` ; le serveur répond `BYE`.

Variantes : toutes les places sont prises, la connexion attend qu'une place se libère (étape 1) ; commande inconnue : `ERREUR commande inconnue` (étape 3).

## 3.3 Modèle du domaine

| Objet | Contenu |
|---|---|
| **LogEntry** | une ligne valide du journal : horodatage, IP, utilisateur, événement, résultat |
| **Alerte** | niveau (3, 2 ou 1), règle, IP, message, horodatage |
| **Règle** | fonction qui transforme des `LogEntry` en `Alerte` |
| **Rapport** | synthèse : compteurs, durée, détail des alertes |

## 3.4 Comportement des données

Deux objets ont un cycle de décision qu'il faut bien préciser : la ligne du journal et le compteur d'échecs d'une adresse IP.

**Une ligne du journal** est lue, puis nettoyée de son `\r` final. Si elle est vide, elle est ignorée sans être comptée. Sinon elle est découpée : si elle n'a pas 5 champs valides, elle est rejetée et comptée ; sinon elle devient une entrée valide (figure 3).

![Figure 3. États d'une ligne de journal : valide, rejetée ou ignorée](dossier-client-diagrammes/etat-ligne-journal.png)

**Le compteur d'échecs d'une IP** passe de « aucun échec récent » à « comptage » au premier échec, puis à « alerte émise » au 5e échec dans l'intervalle `[t, t+60[`. Les échecs trop anciens sont oubliés. Les échecs suivants n'émettent pas de deuxième alerte : une alerte par IP (figure 4).

![Figure 4. États du comptage des échecs d'une adresse IP](dossier-client-diagrammes/etat-force-brute-ip.png)

## 3.5 Lecture commentée de l'exemple

Le fichier `data/exemple.log` contient 11 lignes. Voici ce que l'analyse doit en tirer.

1. **10 lignes valides, 1 invalide** (la dernière, corrompue).
2. L'IP **203.0.113.7** fait 5 échecs `LOGIN` en 8 secondes sur les comptes `root` et `admin` : c'est une attaque par dictionnaire. L'IP `203.0.113.66` figure dans la liste noire du client.
3. L'horodatage `1767236400` donne `1767236400 % 86400 = 10800` secondes, soit **03:00 UTC** : la connexion de `bob` est hors horaires.
4. Une connexion **réussie** de `root` depuis `203.0.113.7` suit immédiatement les échecs : le compte est probablement compromis (règle « succès après échecs »).
5. Il faut fixer un **seuil** et une **fenêtre** : trop bas, faux positifs ; trop haut, attaques lentes manquées (options `--seuil` et `--fenetre`).

Ces cinq constats donnent exactement les quatre alertes du rapport du paragraphe 2.3.

# 4. Conception

La conception répond à la question : **comment le système est-il construit ?**

## 4.1 Vue d'ensemble

CyberLog est un programme **en modules simples** : `Journal` lit, `Detection` applique les règles, `Rapport` écrit, `main` orchestre et chronomètre. Un second programme, `serveur`, utilise `Protocole`, un `CompteurProtege` (protégé par un mutex) et un `Semaphore`.

La figure 5 décrit le système en blocs : le bloc `CyberLog` **contient** (losange plein) un lecteur de journal, un détecteur, un générateur de rapport, un chronomètre et, en option, un serveur de collecte. Il porte les valeurs de configuration : seuil de 5 échecs, fenêtre de 60 s, plage horaire de 7 h à 20 h, port 5000, 4 places.

![Figure 5. Blocs du système et valeurs de configuration (SysML)](dossier-client-diagrammes/sysml-bdd.png)

La figure 6 montre ce qui circule entre les blocs : le fichier fournit des lignes de texte au lecteur ; le lecteur envoie des entrées au détecteur ; le détecteur envoie des alertes au générateur de rapport ; le chronomètre envoie la durée au générateur ; le générateur écrit le texte du rapport. Le nombre de lignes rejetées va aussi au générateur.

![Figure 6. Flux d'information entre les blocs (SysML, blocs internes)](dossier-client-diagrammes/sysml-ibd.png)

## 4.2 Découpage en modules

| Module | Fichiers | Responsabilité | Dépend de |
|---|---|---|---|
| Journal | `src/journal.h`, `journal.cpp` | texte vers `LogEntry`, rejets | rien |
| Detection | `src/detection.h` ; `forcebrute.cpp`, `forcebrute_rapide.cpp`, `regles.cpp`, `compromission.cpp`, `analyse.cpp`, `detection.cpp` | 4 règles, assemblage, tri | `LogEntry`, `Alerte` |
| Rapport | `src/rapport.h`, `rapport.cpp` | écrire le rapport dans un flux | `Alerte` |
| Chrono | `src/chrono_simple.h` | mesurer un temps | rien |
| Arguments | `src/arguments.h`, `arguments.cpp` | options de la ligne de commande | rien |
| Threads | `src/parallele.*`, `compteur.*`, `semaphore.*` | analyse parallèle, mutex, sémaphore | Detection, Journal |
| Réseau | `src/reseau.h`, `ecoute.h`, `protocole.h` | sockets, protocole | Journal |
| Programmes | `app/main.cpp`, `app/serveur.cpp` | `cyberlog`, `serveur`, `serveur_sans_mutex` | tous |
| Outils | `outils/*.cpp` | générateur de journaux, banc d'essai, client, rafale | selon l'outil |

Le style de programmation (structures, modules de fonctions, quelques classes) est expliqué au paragraphe 4.9. Deux choix de découpage facilitent les tests. `lireFlux` prend un `std::istream&` : on teste la lecture avec du texte écrit dans le test, sans fichier. `repondre` (le protocole du serveur) est une fonction à part : on teste le protocole sans réseau.

La figure 7 montre les structures de données et les dépendances : `Journal` produit des `LogEntry`, `Detection` les lit et produit des `Alerte`, `Rapport` lit les `Alerte`. Le serveur utilise `Protocole`, un `CompteurProtege` (mutex) et un `Semaphore` ; `Protocole` appelle `lireLigne` pour valider les lignes `LOG`.

![Figure 7. Modules, structures de données et dépendances (UML)](dossier-client-diagrammes/uml-classes.png)

## 4.3 Fonctionnement du programme `cyberlog`

La figure 8 montre l'ordre des appels : l'analyste lance `cyberlog exemple.log` ; `main` demande la lecture au `Journal` (`lireFlux`, qui appelle `lireLigne` pour chaque ligne), crée le chronomètre, appelle `analyser`, relit le chronomètre, puis appelle `ecrireRapport`. `analyser` applique les quatre règles, puis trie.

![Figure 8. Séquence d'exécution de « cyberlog exemple.log » (UML)](dossier-client-diagrammes/uml-sequence.png)

La figure 9 détaille l'algorithme, erreurs comprises : vérifier les arguments (usage et code 1 s'il manque le fichier), ouvrir le fichier (message et code 1 si c'est impossible), lire le journal, lancer les quatre règles, trier, puis écrire le rapport dans un fichier (second argument) ou à l'écran.

![Figure 9. Algorithme du programme, erreurs comprises (UML, activité)](dossier-client-diagrammes/uml-activite.png)

La figure 10 résume les états traversés : VérificationArguments, OuvertureFichier, LectureJournal, Analyse, EcritureRapport, puis Terminé (code 0). Deux états d'erreur, ErreurUsage et ErreurFichier, terminent avec le code 1.

![Figure 10. États du programme cyberlog (SysML)](dossier-client-diagrammes/sysml-etats.png)

## 4.4 Algorithmes

- **Lecture d'une ligne** : retirer le `\r`, découper sur `;`, exiger 5 champs, vérifier chacun, remplir. Toute anomalie : la ligne est rejetée.
- **Force brute, version simple** : pour chaque échec, parcourir tout le journal pour compter les échecs de la même IP dans `[t, t+60[`. Coût en O(n²).
- **Force brute, version rapide** : regrouper les horodatages d'échecs par IP (`std::map`), les trier, regarder si l'élément `i+4` est à moins de 60 s de l'élément `i`. Coût en O(n log n). Résultat identique à la version simple (un test d'équivalence le vérifie).
- **Succès après échecs** : pour chaque IP, trouver la première rafale de `seuil` échecs en moins de `fenetre` secondes, puis un `LOGIN` réussi de la même IP avec `t >= fin de rafale` et `t < fin + fenetre` : une alerte CRITIQUE.
- **Tri** : `std::stable_sort`, niveau décroissant puis horodatage croissant.
- **Analyse parallèle** : un thread par règle, attente de leur fin (`join()`), fusion, tri. Même résultat que la version séquentielle.
- **Serveur** : boucle sur `accept()` ; un thread par client ; le thread prend une place du sémaphore, répond ligne par ligne, rend la place.

## 4.5 Concurrence : threads, mutex et sémaphore

L'option `--parallele` lance **quatre threads**, un par règle. Chacun écrit dans **son propre** vecteur : il n'y a donc pas de conflit d'accès. Après les `join()`, `main` fusionne les quatre vecteurs et trie (figure 11).

![Figure 11. Séquence de l'analyse parallèle : quatre threads (UML)](dossier-client-diagrammes/uml-sequence-parallele.png)

Un thread est créé, s'exécute, peut être **bloqué** quand il attend un mutex ou une place de sémaphore, puis se termine. Le thread principal attend la fin avec `join()` (figure 12).

![Figure 12. États d'un thread (UML)](dossier-client-diagrammes/etat-thread.png)

Trois chronologies expliquent pourquoi le serveur a besoin d'un mutex et d'un sémaphore. Sans protection (figure 13), deux threads lisent `total` (5), calculent 6 chacun et écrivent 6 : un ajout est perdu. C'est une **data race** : aucune erreur n'est visible, le résultat est seulement faux.

![Figure 13. Chronologie d'une data race : un ajout est perdu](dossier-client-diagrammes/thread-data-race.png)

Avec un mutex (figure 14), le second thread attend que le premier ait fini : `total` vaut 7.

![Figure 14. Chronologie avec mutex : un seul thread à la fois](dossier-client-diagrammes/thread-mutex.png)

Avec un sémaphore (figure 15), on autorise au plus N threads en même temps. Exemple : 5 voitures, 2 places ; les voitures passent par vagues de 2 (600 ms au total).

![Figure 15. Chronologie avec sémaphore : au plus N threads à la fois](dossier-client-diagrammes/thread-semaphore.png)

| | Mutex | Sémaphore |
|---|---|---|
| Rôle | **un seul** thread à la fois dans une section critique | **au plus N** threads à la fois |
| Dans CyberLog | protège le compteur de requêtes | limite les clients servis (4) |
| Sans lui | des requêtes perdues (par exemple 79 967 au lieu de 80 005) | trop de clients servis à la fois |

## 4.6 Le serveur de collecte

La figure 16 montre ce qui se passe pour un client : il se connecte ; `accept()` crée une connexion ; un thread prend la place (`acquerir`), envoie l'accueil, répond à chaque ligne en appelant `repondre`, qui incrémente le compteur sous mutex ; sur `QUIT`, le thread répond `BYE`, ferme la connexion et rend la place (`liberer`).

![Figure 16. Séquence : un client sur le serveur (UML)](dossier-client-diagrammes/uml-sequence-serveur.png)

La figure 17 montre où est chaque élément : deux machines clientes envoient du TCP vers le port 5000 ; le pare-feu doit laisser passer ce port ; le serveur contient le programme, le sémaphore (au plus N clients servis) et le compteur protégé par un mutex.

![Figure 17. Déploiement réseau (UML)](dossier-client-diagrammes/uml-deploiement-reseau.png)

La figure 18 suit une connexion : acceptée par `accept()`, en attente d'une place (sémaphore), servie (message `CYBERLOG pret`, puis une réponse par ligne reçue), fermée sur `QUIT` ou au départ du client. La place est alors rendue.

![Figure 18. États d'une connexion cliente (UML)](dossier-client-diagrammes/etat-connexion-client.png)

## 4.7 Gestion des erreurs

| Situation | Réaction |
|---|---|
| aucun argument, option inconnue ou valeur invalide | usage sur la sortie d'erreur, code 1 |
| fichier introuvable | message sur la sortie d'erreur, code 1 |
| ligne invalide (fichier ou `LOG`) | ignorée et comptée / réponse `REJET` |
| fichier vide | rapport à zéro alerte, code 0 |
| commande réseau inconnue | `ERREUR commande inconnue` |
| port occupé | message, code 1 |

## 4.8 Décisions de conception

| N° | Décision | Alternatives écartées | Raison |
|---|---|---|---|
| D1 | Code procédural simple (structures et fonctions) | hiérarchie de classes `Regle` | compréhension d'abord ; extension possible |
| D2 | Mini-bibliothèque de tests intégrée | GoogleTest téléchargé | aucun accès réseau, compilation identique partout |
| D3 | Horodatage numérique | dates ISO 8601 | pas d'analyse de date à écrire |
| D4 | `std::map` pour regrouper par IP | `unordered_map` | ordre déterministe, plus facile à tester |
| D5 | Rapport sans accent | UTF-8 | la console Windows affiche mal les accents |
| D6 | Un thread par client | pool de threads, `select` | simple à expliquer ; le sémaphore limite la charge |
| D7 | Protocole texte en clair | TLS | périmètre du projet ; limite assumée (paragraphe 6.2) |
| D8 | Deuxième exécutable `serveur_sans_mutex` | option d'exécution | même code source, comportement différent à la compilation, sans risque dans le programme livré |

## 4.9 Choix de conception : procédural, classes ciblées, évolution par hiérarchie de règles

**Ce qui est livré aujourd'hui.** CyberLog est volontairement écrit en **style procédural avec quelques classes ciblées** (décision D1). Le code distingue trois sortes d'éléments, qui apparaissent dans la figure 7 sous trois étiquettes :

| Étiquette | Éléments | Rôle |
|---|---|---|
| `«struct»` | `LogEntry`, `Alerte`, `Options` | données qui circulent, sans comportement |
| `«module»` | `Journal`, `Detection`, `Rapport`, `Protocole` | groupes de fonctions libres qui transforment ces données |
| `«classe»` | `CompteurProtege`, `CompteurNonProtege`, `Semaphore`, `Chrono` | objets qui **protègent un état** : attributs privés, accès par méthodes |

Le principe est simple : une **classe** n'est utilisée que lorsqu'il y a un état à protéger (un total partagé entre threads, un nombre de places, un instant de départ). Tout le reste est une fonction qui reçoit des données et en renvoie d'autres : `Journal` produit des `LogEntry`, `Detection` les transforme en `Alerte`, `Rapport` les met en forme. Ce choix présente trois avantages : la lecture du code est linéaire, chaque fonction se teste seule (sans fichier ni réseau), et un débutant en C++ peut suivre le chemin d'une donnée de bout en bout. Il n'y a **ni héritage, ni polymorphisme** dans la version livrée.

**Ce que le choix coûte.** Les quatre règles de détection sont quatre fonctions distinctes, appelées l'une après l'autre dans `analyser`. Pour ajouter une cinquième règle, il faut écrire une fonction, puis **modifier `analyser`** (et l'analyse parallèle) pour l'appeler. Les règles n'ont pas la même signature : la force brute reçoit un seuil et une fenêtre, la liste noire une liste, les horaires une plage. L'assemblage doit donc connaître chaque règle en détail.

**Évolution possible : une hiérarchie de règles.** La figure 19 montre la structure cible. Une classe abstraite `Regle` impose deux méthodes à toutes les règles : `detecter(entrees)`, qui renvoie des `Alerte`, et `nom()`. Chaque règle devient une classe fille qui garde ses propres paramètres : `RegleForceBrute` (seuil et fenêtre), `RegleListeNoire` (la liste), `RegleHorsHoraires` (début et fin), `RegleSuccesApresEchecs`. Une classe `Analyseur` possède une liste de règles (`vector<unique_ptr<Regle>>`) et les applique toutes dans une boucle, puis trie les alertes comme aujourd'hui. Chaque règle est appelée **sans que l'`Analyseur` connaisse sa nature** : c'est le **polymorphisme**.

![Figure 19. Évolution possible : hiérarchie de règles (UML, classes)](dossier-client-diagrammes/uml-classes-evolution.png)

Ce que cela apporte et ce que cela demande :

| | Version livrée (fonctions) | Évolution (hiérarchie de règles) |
|---|---|---|
| Ajouter une règle | écrire la fonction **et** modifier `analyser` | écrire une classe fille et l'ajouter à l'`Analyseur` ; aucune autre modification |
| Paramètres propres à une règle | arguments différents à chaque appel | attributs de la classe fille |
| Analyse parallèle | un thread écrit à la main par règle | un thread par élément de la liste, quel que soit leur nombre |
| Tests | une fonction à la fois | une classe à la fois ; l'`Analyseur` se teste avec une fausse règle |
| Notions à maîtriser | structures, fonctions, vecteurs | héritage, méthodes virtuelles, destructeur virtuel, `unique_ptr` |
| Risque | assemblage à modifier à chaque règle | oublier le destructeur virtuel ; copier un objet fils dans un objet père (« slicing ») |

Cette évolution **n'est pas réalisée** dans CyberLog 1.0 : elle suppose des notions de C++ plus avancées et ne change rien au résultat du rapport. Elle peut être proposée comme travail supplémentaire. Le passage se ferait sans casser les tests existants : les fonctions actuelles deviennent le corps des méthodes `detecter`, et les 79 tests restent valables.


# 5. Qualité et validation

## 5.1 Stratégie de test

CyberLog compte **79 tests automatiques**, tous réussis dans la version livrée.

| Niveau | Où | Quoi |
|---|---|---|
| Unitaire | `test_journal`, `test_forcebrute`, `test_regles`, `test_compromission`, `test_rapport`, `test_arguments`, `test_protocole` | une fonction à la fois, cas nominaux et limites |
| Concurrence | `test_mutex`, `test_semaphore`, `test_parallele` | résultats exacts avec plusieurs threads ; ThreadSanitizer en intégration continue |
| Intégration | `test_integration` | journal, détection et tri sur `exemple.log` |
| Équivalence et performance | `test_performance` | la version rapide donne les mêmes alertes que la version simple |
| Recette | paragraphe 5.3 | le programme fini, vu du client |
| Réseau, de bout en bout | `rafale` | 4 clients × 20 000 messages |

## 5.2 Intégration continue et documentation

À chaque modification, GitHub Actions compile le code et lance les tests sur **Ubuntu (g++) et Windows (MSVC)**. Il lance aussi le banc d'essai, le serveur avec une rafale de clients, un job ThreadSanitizer (détection des data races) et un job de documentation (Doxygen). Une étiquette de version `v*` déclenche la publication de `cyberlog.exe`. La branche principale reste ainsi toujours compilable et testée (figure 20).

![Figure 20. Déploiement de l'intégration continue (UML)](dossier-client-diagrammes/uml-deploiement-ci.png)

Le résultat d'une exécution est une coche verte ou une croix rouge : après l'attente, le dépôt passe par la configuration (cmake), la compilation, les tests ; une erreur à n'importe quelle étape donne un échec ; si 100 % des tests passent, c'est un succès (figure 21).

![Figure 21. États d'une exécution de l'intégration continue (UML)](dossier-client-diagrammes/etat-execution-ci.png)

## 5.3 Recette

La recette est le contrôle du logiciel fini, du point de vue du client. Chaque cas indique ce qu'on attend **avant** de lancer la commande, puis ce qu'on obtient. 21 cas ont été joués en Release sous Linux : **21 OK**. Les cas réseau (CR-17 à CR-20) restent à rejouer sous Windows (pare-feu à autoriser ; utiliser `127.0.0.1`).

| Cas | Exigence | Objectif | Résultat attendu | Statut |
|---|---|---|---|---|
| CR-01 | EX-01, EX-02 | Lire l'exemple | 10 lignes, 1 rejet | OK |
| CR-02 | EX-03 | Force brute | ligne [ELEVEE] ... ForceBrute | OK |
| CR-03 | EX-03 | 5 échecs en 59 s | 1 alerte | OK |
| CR-04 | EX-03 | 5 échecs en 60 s | aucune alerte | OK |
| CR-05 | EX-04 | Liste noire | [CRITIQUE] ... ListeNoire | OK |
| CR-06 | EX-05 | Hors horaires | bob à 3 h | OK |
| CR-07 | EX-06 | Tri | CRITIQUE, ELEVEE, MOYENNE | OK |
| CR-08 | EX-07 | Limite de 20 alertes | Alertes : 25, mention des 5 en plus | OK |
| CR-09 | EX-07 | Rapport dans un fichier | écran vide, fichier créé | OK |
| CR-10 | EX-09 | Fichier introuvable | message sur std::cerr, code 1 | OK |
| CR-11 | EX-10 | Fichier vide | 0 ligne, 0 alerte, code 0 | OK |
| CR-12 | EX-11 | Fins de ligne Windows | même rapport que CR-01 | OK |
| CR-13 | EX-09 | Sans argument | usage sur std::cerr, code 1 | OK |
| CR-14 | EX-08 | 100 000 lignes < 2 s | Duree d'analyse < 2000 ms | OK |
| CR-15 | EX-12 | Succès après échecs | [CRITIQUE] ... SuccesApresEchecs | OK |
| CR-16 | EX-13 | Options | la force brute disparaît | OK |
| CR-17 | EX-14 | Dialogue réseau | PONG, OK, REJET, BYE | OK |
| CR-18 | EX-14 | Commande inconnue | ERREUR commande inconnue | OK |
| CR-19 | EX-15 | 4 clients simultanés | STATS requetes=80005 | OK |
| CR-20 | EX-15 | Expérience sans mutex | valeur inférieure à 80005 (à expliquer) | OK (expérience) |
| CR-21 | EX-13 | Mode parallèle | même rapport que CR-01 | OK |

## 5.4 Performance

L'exigence EX-08 demande d'analyser 100 000 lignes en moins de 2 secondes. Méthode : journaux fabriqués par un générateur, programme compilé en Release (`-O2`), **3 mesures, valeur médiane**. La version simple de la force brute compare chaque échec à toutes les lignes : son coût est quadratique, donc le temps devrait être multiplié par 4 quand le nombre de lignes double. La version rapide regroupe d'abord les échecs par IP.

| Lignes | Version simple (ms) | Version rapide (ms) | Rapport | Alertes simple / rapide |
|---|---|---|---|---|
| 5 008 | 4,5 | 0,16 | 28 | 1 / 1 |
| 10 016 | 38,9 | 0,32 | 123 | 2 / 2 |
| 20 032 | 306,8 | 0,76 | 404 | 4 / 4 |
| 40 064 | 1 652,6 | 1,15 | 1 440 | 8 / 8 |
| 80 128 | 6 526,6 | 2,36 | 2 766 | 16 / 16 |

Le temps de la version simple est multiplié par 8,6 puis 7,9 puis 5,4 puis 3,9 quand le nombre de lignes double : le facteur se rapproche de 4, comme prévu pour un coût quadratique. La version rapide double à peu près quand le nombre de lignes double : son coût est quasi linéaire. Les deux versions produisent les mêmes alertes.

Pour 100 000 lignes, `cyberlog` annonce **34,6 ms** (séquentiel) et **20,0 ms** avec `--parallele` : l'exigence EX-08 (moins de 2 000 ms) est largement satisfaite. Avec 4 threads le gain reste modeste : l'analyse est déjà courte et créer des threads a un coût. Ces mesures ont été faites sur un conteneur Linux ; sur un autre poste les chiffres seront différents, mais la forme de la courbe reste la même.

## 5.5 Documentation du code

Les fonctions publiques sont commentées au format Doxygen (`@brief`, `@param`, `@return`). Le job de documentation de l'intégration continue génère le site HTML et la liste des avertissements.

# 6. Sécurité et protection des données

## 6.1 Données personnelles et RGPD

Un journal de connexions contient des **données personnelles** (adresse IP, identifiant d'utilisateur) : le RGPD s'applique.

- **Finalité et minimisation** : on analyse les journaux pour la sécurité ; on ne collecte que les champs nécessaires (le format ne contient ni mot de passe ni contenu).
- **Durée de conservation** : la CNIL recommande de conserver les journaux de sécurité de six mois à un an (recommandation relative à la journalisation, délibération n° 2021-122 du 14 octobre 2021). CyberLog ne supprime rien : la politique de conservation relève de l'exploitant.
- **Intégrité et confidentialité** : les fichiers de journaux et les rapports doivent être accessibles aux seules personnes habilitées ; le rapport cite des IP et des identifiants.
- **Architecture de journalisation** : le guide de l'ANSSI « Recommandations de sécurité pour l'architecture d'un système de journalisation » (v2.0, 28/01/2022) recommande notamment de centraliser les journaux et de les horodater de façon fiable. Le serveur de collecte de CyberLog en est une maquette.

## 6.2 Limites de la maquette

Le protocole du serveur est **en clair** (pas de TLS) et **sans authentification** : un attaquant pourrait envoyer de fausses lignes. En production, il faudrait TLS, une authentification mutuelle, une limitation de débit et une journalisation d'intégrité.

## 6.3 Évolutions possibles

Classe abstraite `Regle` et une classe par règle, pour ajouter des règles sans modifier l'assemblage (paragraphe 4.9) ; pool de threads ; dates ISO 8601 ; sortie CSV ; TLS et authentification du serveur.

Sources : [CNIL, recommandation relative aux mesures de journalisation](https://www.cnil.fr/fr/la-cnil-publie-une-recommandation-relative-aux-mesures-de-journalisation) ; [ANSSI, architecture d'un système de journalisation](https://cyber.gouv.fr/sites/default/files/2022/01/anssi-guide-recommandations_securite_architecture_systeme_journalisation.pdf).

# 7. Organisation et planification

## 7.1 Méthode de travail

Le projet suit la méthode **Scrum** en **2 sprints** : sprint 1 (séances S1 et S2), sprint 2 (séances S3, S3 bis et S4). L'enseignant est le **Product Owner** : il porte le besoin, ordonne le backlog et accepte les stories. À chaque séance, un binôme différent est **Scrum Master** : il anime le point de séance et tient le tableau Kanban. Chaque pull request est relue par le binôme suivant. Une revue intermédiaire (R1 le 15/01, R2 le 26/01) situe l'avancement sans note.

Une story passe du backlog à « terminée » quand elle est prête (critères écrits, estimée), puis dans le sprint, en cours, en revue et enfin acceptée avec une CI verte et une approbation (figure 22).

![Figure 22. Cycle de vie d'une user story](dossier-client-diagrammes/etat-user-story.png)

Une pull request passe de brouillon à ouverte (CI en cours), puis en revue, approuvée et fusionnée ; une CI rouge renvoie l'auteur corriger (figure 23).

![Figure 23. Cycle de vie d'une pull request](dossier-client-diagrammes/etat-pull-request.png)

Un fichier Git est non suivi, indexé (`git add`), inchangé après `git commit`, ou modifié ; `git restore` annule une modification et `git restore --staged` retire un fichier de l'index (figure 24).

![Figure 24. États d'un fichier Git et commandes qui les changent](dossier-client-diagrammes/etat-fichier-git.png)

**Definition of Done** : une story est terminée quand (1) le projet compile sans avertissement, (2) les tests passent en local et dans la CI, (3) le code public est commenté en Doxygen, (4) la pull request est relue et approuvée, (5) l'issue est fermée et la carte est dans « Terminé », (6) le Product Owner a accepté la story.

## 7.2 Backlog produit

14 stories : 10 obligatoires (**26 points**) et 4 bonus (**11 points**). « Fournie » : le code est donné, l'équipe l'intègre et l'explique. « Codée » : l'équipe écrit le code après avoir complété les tests.

| ID | Story | Priorité | Points | Sprint | Nature |
|---|---|---|---|---|---|
| US-10 | Intégration continue | Must | 1 | Sprint 1 | fournie (vérifier et expliquer) |
| US-01 | Charger un fichier de logs | Must | 3 | Sprint 1 | codée |
| US-02 | Ignorer et compter les lignes invalides | Must | 2 | Sprint 1 | codée |
| US-03 | Détecter la force brute (version simple) | Must | 5 | Sprint 1 | codée |
| US-04 | Détecter une IP de la liste noire | Must | 2 | Sprint 1 | codée |
| US-05 | Détecter les connexions hors horaires | Should | 3 | Sprint 2 | codée |
| US-06 | Produire un rapport trié par gravité | Must | 3 | Sprint 2 | codée |
| US-11 | Détecter une connexion réussie juste après des échecs | Should | 2 | Sprint 2 | fournie (intégrer et expliquer) |
| US-13 | Observer threads, mutex et sémaphore | Could | 3 | Sprint 2 | fournie (observer et expliquer) |
| US-14 | Exploiter un serveur TCP de collecte | Could | 2 | Sprint 2 | fournie (exploiter et expliquer) |
| US-07 | Enregistrer le rapport dans un fichier | Should | 1 | bonus | déjà faite |
| US-08 | Connaître le temps d'analyse | Should | 2 | bonus | déjà faite |
| US-09 | Analyser 100 000 lignes en moins de 2 s | Could | 5 | bonus | codée (rapide) |
| US-12 | Régler seuil et fenêtre en ligne de commande | Could | 3 | bonus | codée (options) |

Sprint 1 : US-10, US-01, US-02, US-03, US-04 = 13 points. Sprint 2 : US-05, US-06, US-11, US-13, US-14 = 13 points. Bonus : US-07, US-08, US-09, US-12 = 11 points (US-07 et US-08 sont déjà livrées par `main.cpp` et le chronomètre).

## 7.3 Planning

Six séances de 2 heures : S1 (8/01), S2 (15/01), S3 (19/01), S3 bis (22/01), S4 (26/01) et S5 (29/01, soutenances). Les 5, 19 et 26 janvier comportent aussi 1 h de cours commun ; des accompagnements d'1 h par groupe ont lieu les mercredis 6, 13, 20 et 27 janvier et 3 février, en dehors du projet. Le dépôt, Git et GitHub sont mis en place le 5/01. La figure 25 place les tâches sur les séances.

![Figure 25. Diagramme de Gantt : 2 sprints, 6 séances](dossier-client-diagrammes/gantt.png)

| Séance | Date | Contenu |
|---|---|---|
| S1 | 8/01 | rattrapage Git, backlog, distribution des stories, diagrammes de cadrage, mini-leçon Doxygen, premier test |
| S2 | 15/01 | stories du sprint 1, revue R1 ; **fin du sprint 1**, rétrospective |
| S3 | 19/01 | US-05, US-06, US-11 |
| S3 bis | 22/01 | US-13 : threads, mutex, sémaphore observés et expliqués |
| S4 | 26/01 | US-14, revue R2, dossier de conception, Doxygen ; **fin du sprint 2** |
| S5 | 29/01 | soutenances (10 min par étudiant) |

## 7.4 Risques

| Risque | Probabilité | Impact | Parade |
|---|---|---|---|
| GitHub ou le réseau indisponible | moyenne | élevé | dépôt de départ complet, aucune dépendance externe |
| Conflits Git | élevée | moyen | petites branches, git pull régulier, revues croisées |
| Retard sur un sprint | moyenne | moyen | stories bonus sacrifiables ; stories « fournies » pour rattraper |
| Mesures de performance faussées | moyenne | moyen | Release, 3 mesures, médiane |
| Absence d'un membre | moyenne | moyen | rôles tournants, tous connaissent le code |
| Sockets et pare-feu (Windows) | moyenne | moyen | tester sur 127.0.0.1, autoriser l'application au pare-feu |

# Annexe A. Glossaire

| Terme | Sens |
|---|---|
| **SOC** | *Security Operations Center* : centre de supervision de sécurité |
| **Journal (log)** | fichier qui enregistre les événements : connexions, accès, commandes |
| **Force brute** | essais répétés de mots de passe pour deviner un accès |
| **Liste noire** | liste d'adresses IP connues comme malveillantes |
| **Horodatage** | instant d'un événement, en secondes depuis le 01/01/1970 UTC |
| **Alerte** | signal produit par une règle de détection, avec un niveau de gravité |
| **Thread** | fil d'exécution dans un programme |
| **Mutex** | verrou qui n'autorise qu'un seul thread à la fois dans une section critique |
| **Sémaphore** | compteur de places : au plus N threads à la fois |
| **Data race** | accès simultané non protégé à une donnée partagée : résultat imprévisible |
| **TCP** | protocole réseau fiable, utilisé par le serveur de collecte |
| **CI** | intégration continue : compilation et tests automatiques à chaque modification |
| **Recette** | contrôle du logiciel fini par le client, cas par cas |
| **User story** | besoin d'un utilisateur, écrit « En tant que…, je veux…, afin de… » |
| **Sprint** | période de travail de l'équipe, ici de deux ou trois séances |
| **RGPD** | règlement européen sur la protection des données personnelles |

# Annexe B. Index des schémas

| Figure | Schéma | Fichier |
|---|---|---|
| 1 | Exigences, traçabilité vers la recette et vers les blocs (SysML) | `diagrammes/sysml-exigences.png` |
| 2 | Cas d'utilisation de CyberLog (UML) | `diagrammes/uml-cas-utilisation.png` |
| 3 | États d'une ligne de journal : valide, rejetée ou ignorée | `diagrammes/etat-ligne-journal.png` |
| 4 | États du comptage des échecs d'une adresse IP | `diagrammes/etat-force-brute-ip.png` |
| 5 | Blocs du système et valeurs de configuration (SysML) | `diagrammes/sysml-bdd.png` |
| 6 | Flux d'information entre les blocs (SysML, blocs internes) | `diagrammes/sysml-ibd.png` |
| 7 | Modules, structures de données et dépendances (UML) | `diagrammes/uml-classes.png` |
| 8 | Séquence d'exécution de « cyberlog exemple.log » (UML) | `diagrammes/uml-sequence.png` |
| 9 | Algorithme du programme, erreurs comprises (UML, activité) | `diagrammes/uml-activite.png` |
| 10 | États du programme cyberlog (SysML) | `diagrammes/sysml-etats.png` |
| 11 | Séquence de l'analyse parallèle : quatre threads (UML) | `diagrammes/uml-sequence-parallele.png` |
| 12 | États d'un thread (UML) | `diagrammes/etat-thread.png` |
| 13 | Chronologie d'une data race : un ajout est perdu | `diagrammes/thread-data-race.png` |
| 14 | Chronologie avec mutex : un seul thread à la fois | `diagrammes/thread-mutex.png` |
| 15 | Chronologie avec sémaphore : au plus N threads à la fois | `diagrammes/thread-semaphore.png` |
| 16 | Séquence : un client sur le serveur (UML) | `diagrammes/uml-sequence-serveur.png` |
| 17 | Déploiement réseau (UML) | `diagrammes/uml-deploiement-reseau.png` |
| 18 | États d'une connexion cliente (UML) | `diagrammes/etat-connexion-client.png` |
| 19 | Évolution possible : hiérarchie de règles (UML, classes) | `diagrammes/uml-classes-evolution.png` |
| 20 | Déploiement de l'intégration continue (UML) | `diagrammes/uml-deploiement-ci.png` |
| 21 | États d'une exécution de l'intégration continue (UML) | `diagrammes/etat-execution-ci.png` |
| 22 | Cycle de vie d'une user story | `diagrammes/etat-user-story.png` |
| 23 | Cycle de vie d'une pull request | `diagrammes/etat-pull-request.png` |
| 24 | États d'un fichier Git et commandes qui les changent | `diagrammes/etat-fichier-git.png` |
| 25 | Diagramme de Gantt : 2 sprints, 6 séances | `diagrammes/gantt.png` |
