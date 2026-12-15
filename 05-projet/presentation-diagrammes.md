# Les diagrammes de CyberLog : présentation

*Mini-projet Cyber · BTS CIEL option IR · janvier 2027.* 25 diagrammes, chacun avec son image et sa description textuelle.

Deux versions de chaque diagramme : `<nom>.png` (complète, modèle) et `<nom>-a-completer.png` (éléments remplacés par `???`, à compléter sur papier ou dans Visual Paradigm, facultatif). Exception : `uml-classes-evolution`, diagramme de réflexion sans version à compléter. Un binôme complète 2 ou 3 diagrammes liés à sa story ; à la soutenance, vous expliquez ceux de votre binôme.

## Qui complète quoi ?

| Moment | Diagrammes à compléter |
|---|---|
| **Séance 1, tous ensemble (20 min)** : diagrammes de cadrage | cas d'utilisation, exigences, déploiement de la CI, blocs (SysML) |
| Story **US-01 et US-02** (journal) | `etat-ligne-journal`, `uml-sequence` |
| Story **US-03** (force brute) | `etat-force-brute-ip`, `uml-classes` |
| Story **US-04 et US-10** (liste noire, CI) | `etat-execution-ci`, `etat-pull-request`, `etat-fichier-git` |
| Story **US-05** (hors horaires) | `sysml-etats`, `uml-activite` |
| Story **US-06** (rapport) | `sysml-ibd`, `etat-user-story` |
| Story **US-11** (succès après échecs) | `uml-activite` (la nouvelle règle) |
| Story **US-13** (threads, mutex, sémaphore) | `etat-thread`, `uml-sequence-parallele` |
| Story **US-14** (serveur) | `uml-sequence-serveur`, `uml-deploiement-reseau`, `etat-connexion-client` |


## Diagrammes de cadrage

<!--PB-->

### `uml-cas-utilisation` : qui fait quoi avec le système ?

![uml-cas-utilisation](dossier-client-diagrammes/uml-cas-utilisation.png)

Quatre acteurs entourent le système CyberLog : l'**analyste SOC** (il analyse un fichier et produit le rapport), **GitHub Actions** (il compile et teste), la **machine cliente** (elle envoie des lignes de journal), l'**exploitant** (il consulte les statistiques du serveur). Le cas « Analyser un fichier de logs » **inclut** (`«include»`) la lecture du journal et les quatre règles de détection. « Enregistrer le rapport dans un fichier » **étend** (`«extend»`) « Produire le rapport » : c'est une option.

*À retenir : une flèche pleine relie un acteur à un cas ; une flèche pointillée relie deux cas.*

### `sysml-exigences` : que doit garantir le système, et qui le prouve ?

![sysml-exigences](dossier-client-diagrammes/sysml-exigences.png)

Une exigence racine (REQ-0 : détecter les comportements suspects) se décompose en 15 exigences EX-01 à EX-15. Chaque exigence porte son texte et le **cas de recette qui la vérifie** (`verifiedBy`). Chaque exigence est **satisfaite** (`«satisfy»`) par un bloc : Journal, Détection, Rapport, Programme ou Serveur.

*À retenir : une exigence sans cas de recette n'est pas vérifiable.*

### `uml-deploiement-ci` : où tournent la compilation, les tests et la documentation ?

![uml-deploiement-ci](dossier-client-diagrammes/uml-deploiement-ci.png)

Le poste de l'étudiant envoie son code sur le dépôt GitHub (`git push`, pull request). Le dépôt déclenche le fichier `ci.yml`, qui lance trois jobs : un runner Ubuntu (g++), un runner Windows (MSVC) et un job de documentation (Doxygen). Les résultats (rapports, documentation HTML) sont conservés comme artefacts. Un tag `v*` déclenche `release.yml`, qui publie `cyberlog.exe`.

### `sysml-bdd` : de quoi le système est-il fait ?

![sysml-bdd](dossier-client-diagrammes/sysml-bdd.png)

Le bloc `CyberLog` **contient** (losange plein) un lecteur de journal, un détecteur, un générateur de rapport, un chronomètre et, en option, un serveur de collecte. Il porte les valeurs de configuration : seuil de 5 échecs, fenêtre de 60 s, plage horaire 7 h à 20 h, port 5000, 4 places.


## Structure et enchaînements

<!--PB-->

### `uml-classes` : quels modules et quelles données ?

![uml-classes](dossier-client-diagrammes/uml-classes.png)

Le programme `cyberlog` utilise les modules Journal, Détection, Rapport et la classe Chrono. Journal produit des `LogEntry` ; Détection les lit et produit des `Alerte` ; Rapport lit les `Alerte`. Le serveur utilise le module Protocole, un `CompteurProtege` (mutex) et un `Semaphore`. Protocole appelle `lireLigne` pour valider les lignes `LOG`.

### `uml-classes-evolution` : et si les règles devenaient des classes ?

![uml-classes-evolution](dossier-client-diagrammes/uml-classes-evolution.png)

Diagramme **facultatif**, pour aller plus loin : il n'est pas à compléter et ne correspond pas au code livré. Une classe abstraite `Regle` impose `detecter(entrees)` et `nom()`. Quatre classes filles (`RegleForceBrute`, `RegleListeNoire`, `RegleHorsHoraires`, `RegleSuccesApresEchecs`) la réalisent ; une cinquième, `RegleNouvelle`, montre comment ajouter une règle. Une classe `Analyseur` possède une liste de règles et les applique toutes, sans connaître leur nature (polymorphisme). L'`Alerte` reste une simple structure produite par chaque règle.

*À retenir : ajouter une règle revient à écrire une classe fille, sans modifier l'`Analyseur`. Aujourd'hui (code livré), il faut écrire une fonction et modifier `analyser`.*

### `sysml-ibd` : qu'est-ce qui circule entre les blocs ?

![sysml-ibd](dossier-client-diagrammes/sysml-ibd.png)

Le fichier fournit des lignes de texte au lecteur ; le lecteur envoie des entrées au détecteur ; le détecteur envoie des alertes au générateur ; le chronomètre envoie la durée au générateur ; le générateur écrit le texte du rapport. Le nombre de lignes rejetées va aussi au générateur.

### `uml-sequence` : dans quel ordre s'exécutent les appels ?

![uml-sequence](dossier-client-diagrammes/uml-sequence.png)

L'analyste lance `cyberlog exemple.log`. `main` demande la lecture au Journal (`lireFlux`, qui appelle `lireLigne` pour chaque ligne), crée le chronomètre, appelle `analyser`, relit le chronomètre, puis appelle `ecrireRapport`. `analyser` applique les quatre règles, puis trie.

### `uml-activite` : quel est l'algorithme, erreurs comprises ?

![uml-activite](dossier-client-diagrammes/uml-activite.png)

Vérifier les arguments (usage si pas de fichier, code 1), ouvrir le fichier (erreur si impossible, code 1), lire le journal, lancer les **quatre** règles, trier, puis écrire le rapport dans un fichier (2e argument) ou à l'écran.

### `sysml-etats` : quels états traverse le programme ?

![sysml-etats](dossier-client-diagrammes/sysml-etats.png)

VérificationArguments, OuvertureFichier, LectureJournal, Analyse, EcritureRapport, puis Terminé (code 0). Deux états d'erreur, ErreurUsage et ErreurFichier, terminent avec le code 1.


## Machines à états

<!--PB-->

### `etat-ligne-journal` : valide, rejetée ou ignorée ?

![etat-ligne-journal](dossier-client-diagrammes/etat-ligne-journal.png)

Une ligne est lue, nettoyée de son `\r`. Si elle est vide, elle est **ignorée sans être comptée**. Sinon elle est découpée : si elle n'a pas 5 champs valides, elle est **rejetée et comptée** ; sinon elle devient une `LogEntry` valide.

### `etat-user-story` : quel cycle de vie pour une story ?

![etat-user-story](dossier-client-diagrammes/etat-user-story.png)

Backlog, puis Prête (critères écrits et story estimée), Dans le sprint, En cours, En revue (pull request), Terminée (CI verte et une approbation). Une story peut retourner de la revue vers En cours, ou du sprint vers le backlog.

### `etat-pull-request` : quel cycle de vie pour une pull request ?

![etat-pull-request](dossier-client-diagrammes/etat-pull-request.png)

Brouillon, Ouverte (CI en cours), CI rouge, En revue, Approuvée, Fusionnée ou Fermée sans fusion. Un push corrige une CI rouge ; une demande de changements renvoie la pull request à l'état Ouverte.

### `etat-fichier-git` : quelle commande change l'état d'un fichier ?

![etat-fichier-git](dossier-client-diagrammes/etat-fichier-git.png)

Non suivi, Indexé (`git add`), Inchangé (`git commit`), Modifié (modification du fichier). `git restore` annule, `git restore --staged` désindexe.

### `etat-execution-ci` : pourquoi une coche verte ou une croix rouge ?

![etat-execution-ci](dossier-client-diagrammes/etat-execution-ci.png)

En attente, Configuration (cmake), Compilation, Tests. Une erreur à n'importe quelle étape donne Échec (croix rouge) ; si 100 % des tests passent, Succès (coche verte).

### `etat-force-brute-ip` : comment l'algorithme décide-t-il d'alerter ?

![etat-force-brute-ip](dossier-client-diagrammes/etat-force-brute-ip.png)

Pour une IP : Aucun échec récent, puis Comptage (1 à 4 échecs dans la fenêtre), puis Alerte émise au 5e échec dans [t, t+60[. Les échecs trop anciens sont oubliés. Les échecs suivants n'émettent pas de deuxième alerte.

### `etat-thread` : quand un thread attend-il ?

![etat-thread](dossier-client-diagrammes/etat-thread.png)

Créé, En exécution, Bloqué quand il attend un mutex ou une place de sémaphore, puis Terminé. Le thread principal attend la fin avec `join()`.

### `etat-connexion-client` : que devient une connexion sur le serveur ?

![etat-connexion-client](dossier-client-diagrammes/etat-connexion-client.png)

Acceptée par `accept()`, En attente d'une place (sémaphore), Servie (message `CYBERLOG pret`, puis une réponse par ligne reçue), Fermée sur `QUIT` ou départ du client. La place est alors rendue.


## Threads et réseau

<!--PB-->

### `uml-sequence-parallele` : que fait chaque thread, et quand rejoint-il `main` ?

![uml-sequence-parallele](dossier-client-diagrammes/uml-sequence-parallele.png)

`main` lance quatre threads, un par règle. Les quatre calculent en parallèle, puis chacun termine avec `join()`. `main` fusionne les quatre vecteurs et trie.

### `uml-sequence-serveur` : que se passe-t-il pour un client ?

![uml-sequence-serveur](dossier-client-diagrammes/uml-sequence-serveur.png)

Le client se connecte ; `accept()` crée une connexion ; un thread prend la place (`acquerir`), envoie l'accueil, répond à chaque ligne en appelant `repondre`, qui incrémente le compteur sous mutex ; sur `QUIT` le thread répond `BYE`, ferme et rend la place (`liberer`).

### `uml-deploiement-reseau` : où est chaque élément ?

![uml-deploiement-reseau](dossier-client-diagrammes/uml-deploiement-reseau.png)

Deux machines clientes envoient du TCP vers le port 5000. Le pare-feu doit laisser passer ce port. Le serveur contient le programme, le sémaphore (au plus N clients servis) et le compteur protégé par un mutex.

### `thread-data-race` : Data race : trois chronologies

![thread-data-race](dossier-client-diagrammes/thread-data-race.png)

deux threads lisent `total` (5) en même temps, calculent 6 chacun, écrivent 6 : un ajout est perdu.

### `thread-mutex` : Mutex : trois chronologies

![thread-mutex](dossier-client-diagrammes/thread-mutex.png)

le second thread attend que le premier ait fini ; `total` vaut 7.

### `thread-semaphore` : Sémaphore : trois chronologies

![thread-semaphore](dossier-client-diagrammes/thread-semaphore.png)

5 voitures, 2 places ; les voitures passent par vagues de 2 (600 ms au total).

### `gantt` : quand fait-on quoi ?

![gantt](dossier-client-diagrammes/gantt.png)

Les 6 séances (8/01, 15/01, 19/01, 22/01 « S3 bis », 26/01, 29/01), les deux sprints (S1 + S2, puis S3 + S3 bis + S4) et les soutenances de la séance S5.

