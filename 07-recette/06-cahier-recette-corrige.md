# 06 - Cahier de recette (corrigé, joué)

Recette jouée en Release (`-O2`), `cyberlog` lancé depuis la racine du dépôt. **Attendu** rédigé avant l'exécution, **obtenu** copié de l'écran.

| ID | Exigence | Objectif | Commande | Attendu | Obtenu | Statut | Test automatique |
|---|---|---|---|---|---|---|---|
| CR-01 | EX-01, EX-02 | Lire l'exemple | `cyberlog data/exemple.log` | 10 lignes, 1 rejet | `Lignes analysees : 10`, `Lignes rejetees : 1` | OK | `Journal.FichierExemple` |
| CR-02 | EX-03 | Force brute | idem | ligne `[ELEVEE] ... ForceBrute` | `[ELEVEE] t=1767254405 ip=203.0.113.7 ForceBrute : 5 echecs de connexion en 60 s depuis 203.0.113.7` | OK | `Integration.FichierExemple` |
| CR-03 | EX-03 | 5 échecs en 59 s | `cyberlog data/limite_59.log` | 1 alerte | `Alertes : 1 (Critique=0, Elevee=1, Moyenne=0)` | OK | `ForceBrute.LimiteA59Secondes` |
| CR-04 | EX-03 | 5 échecs en 60 s | `cyberlog data/limite_60.log` | aucune alerte | `Alertes : 0 (Critique=0, Elevee=0, Moyenne=0)` | OK | `ForceBrute.LimiteA60SecondesExclue` |
| CR-05 | EX-04 | Liste noire | idem CR-01 | `[CRITIQUE] ... ListeNoire` | `[CRITIQUE] t=1767254500 ip=203.0.113.66 ListeNoire : adresse IP de la liste noire : 203.0.113.66` | OK | `ListeNoire.*` |
| CR-06 | EX-05 | Hors horaires | idem | bob à 3 h | `[MOYENNE] t=1767236400 ip=10.0.0.5 HorsHoraires : connexion de bob a 3 h UTC (hors horaires)` | OK | `HorsHoraires.AlerteA3h` |
| CR-07 | EX-06 | Tri | idem | CRITIQUE, ELEVEE, MOYENNE | ordre constaté : CRITIQUE (x2), ELEVEE, MOYENNE | OK | `Analyser.TriParNiveauDecroissant` |
| CR-08 | EX-07 | Limite de 20 alertes | `cyberlog data/beaucoup_alertes.log` | `Alertes : 25`, mention des 5 en plus | `Alertes : 25 (Critique=0, Elevee=0, Moyenne=25)` ; `... (5 alertes supplementaires)` | OK | `Rapport.LimiteLeDetailA20Alertes` |
| CR-09 | EX-07 | Rapport dans un fichier | `cyberlog data/exemple.log rapport.txt` | écran vide, fichier créé | écran vide ; `rapport.txt` créé | OK | - |
| CR-10 | EX-09 | Fichier introuvable | `cyberlog inconnu.log` | message sur `std::cerr`, code 1 | `Erreur : impossible d'ouvrir inconnu.log` ; code 1 | OK | - |
| CR-11 | EX-10 | Fichier vide | `cyberlog data/vide.log` | 0 ligne, 0 alerte, code 0 | `Lignes analysees : 0`, `Alertes : 0 (...)` ; code 0 | OK | `Integration.FichierVide` |
| CR-12 | EX-11 | Fins de ligne Windows | `cyberlog data/crlf.log` | même rapport que CR-01 | 10 lignes, 1 rejet, 4 alertes | OK | `Integration.FichierAvecFinsDeLigneWindows` |
| CR-13 | EX-09 | Sans argument | `cyberlog` | usage sur `std::cerr`, code 1 | `Erreur : il faut indiquer le fichier du journal` + `Usage : cyberlog <fichier.log> [rapport.txt] [--seuil N] [--fenetre S] [--parallele]` ; code 1 | OK | `Arguments.FichierManquant` |
| CR-14 | EX-08 | 100 000 lignes < 2 s | `generateur 100000 g.log` puis `cyberlog g.log` | `Duree d'analyse` < 2000 ms | 100 160 lignes ; `Duree d'analyse : 34.6 ms` | OK | `Performance.*` |
| CR-15 | EX-12 | Succès après échecs | `cyberlog data/exemple.log` | `[CRITIQUE] ... SuccesApresEchecs` | `[CRITIQUE] t=1767254420 ip=203.0.113.7 SuccesApresEchecs : connexion reussie de root depuis 203.0.113.7 juste apres 5 echecs (compte compromis ?)` | OK | `Compromission.*` |
| CR-16 | EX-13 | Options | `cyberlog --seuil 6 data/exemple.log` | la force brute disparaît | `Alertes : 2 (Critique=1, Elevee=0, Moyenne=1)` ; `--seuil 0` : `Erreur : --seuil attend un nombre entier positif`, code 1 | OK | `Arguments.*`, `Compromission.SeuilEtFenetrePersonnalises` |
| CR-17 | EX-14 | Dialogue réseau | `serveur 5000`, puis `client` : `PING`, `LOG <ligne valide>`, `LOG abc`, `QUIT` | `PONG`, `OK`, `REJET`, `BYE` | conforme | OK | `Protocole.*` |
| CR-18 | EX-14 | Commande inconnue | idem : `HELLO` | `ERREUR commande inconnue` | conforme | OK | `Protocole.CommandeInconnue` |
| CR-19 | EX-15 | 4 clients simultanés | `serveur 5000` ; `rafale 4 20000 5000` | `STATS requetes=80005` | `reponse du serveur : STATS requetes=80005` | OK | `Protocole.LeCompteurProtegeResisteAuxThreads` |
| CR-20 | EX-15 | Expérience sans mutex | `serveur_sans_mutex 5000` ; `rafale 4 20000 5000` | valeur **inférieure** à 80005 (à expliquer) | `STATS requetes=79967` (varie d'une exécution à l'autre) | OK (expérience) | - |
| CR-21 | EX-13 | Mode parallèle | `cyberlog --parallele data/exemple.log` | même rapport que CR-01 | `Alertes : 4 (Critique=2, Elevee=1, Moyenne=1)` | OK | `Parallele.*` |

**Lire le code retour** : `echo %ERRORLEVEL%` (cmd), `echo $LASTEXITCODE` (PowerShell), `echo $?` (bash).
**Pour chaque KO** : issue `bug` (étapes, attendu, obtenu) → test unitaire qui échoue → correction → cas rejoué.

## Bilan
21 cas joués sous Linux, 21 OK. **Les cas réseau (CR-17 à CR-20) n'ont pas été rejoués sous Windows** : c'est à faire par l'équipe (pare-feu : autoriser l'application ; utiliser `127.0.0.1`).
