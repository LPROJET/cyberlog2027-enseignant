---
title: "Séance bonus Docker : guide de l'enseignante"
subtitle: "Vendredi 5 février 2027, 2 h, en autonomie : préparer, publier, aider, ce qui a été essayé"
lang: fr
---

# Séance bonus Docker : guide de l'enseignante

**Vendredi 5 février 2027, 2 h**, après la séance bonus POO du **mardi 2 février**. Facultative, non notée. Les étudiants travaillent **en autonomie**, en binôme, avec le guide pas à pas (`2027-14-seance-docker-guide-etudiant`), en partant du **corrigé fourni**. Ils n'écrivent pas de C++ : ils écrivent un `Dockerfile`, un `.dockerignore` et un `docker-compose.yml`.

Cette séance ne suppose pas la précédente : un étudiant peut venir le 5 sans être venu le 2.

## 1. Ce qui est préparé

| Où | Quoi |
|---|---|
| Dépôt corrigé (privé), branche `bonus/docker-depart` | le projet corrigé complet, **sans** fichier Docker : le point de départ |
| Dépôt corrigé (privé), branche `bonus/docker-solution` | le départ **plus** `Dockerfile`, `docker-compose.yml`, `.dockerignore` : la solution |
| Dépôt ressources (public) | le guide étudiant (PDF, Word, Markdown) et la page de la séance |
| Dépôt enseignant (privé) | ce guide |
| Wikis | une page `Seance-bonus-Docker` dans chaque wiki |

`bonus/docker-depart` pointe sur le même commit que `main` du corrigé : c'est volontaire, le corrigé est le départ. La branche `bonus/docker-solution` ajoute un seul commit, de lanaflon, avec trois fichiers.

## 2. Avant la séance (cette semaine-là)

1. **Tester Docker sur un poste du lycée**, avec un compte étudiant : `docker --version`, `docker compose version`, `docker run --rm hello-world`. Les droits d'administrateur, WSL2 sous Windows et le pare-feu du lycée sont les trois risques.
2. **Télécharger l'image de base la veille** sur chaque poste : `docker pull ubuntu:24.04`. Vingt postes qui la téléchargent en même temps saturent le réseau.
3. **Tester l'installation du compilateur dans l'image** (`apt-get install g++ cmake make` pendant `docker build`) depuis le réseau du lycée : un proxy peut la bloquer, même quand le téléchargement de l'image passe.
4. Publier la branche de départ dans les dépôts des groupes (section 3), **après** la séance du 2 février.

## 3. Publier la branche de départ

Depuis le dossier du dépôt corrigé (où la branche existe en local) :

```bash
git push https://github.com/2027-2CIEL/cyberlog2027-g23b.git bonus/docker-depart
git push https://github.com/2027-2CIEL/cyberlog2027-g14b.git bonus/docker-depart
```

Vérification :

```bash
git ls-remote https://github.com/2027-2CIEL/cyberlog2027-g23b.git bonus/docker-depart
git ls-remote https://github.com/2027-2CIEL/cyberlog2027-g14b.git bonus/docker-depart
```

Une ligne avec un numéro de commit doit s'afficher pour chacun. Seule `main` est protégée dans les dépôts des groupes : la nouvelle branche n'est pas bloquée.

**Ne publiez pas** `bonus/docker-solution` avant la fin de la séance. Après, vous pouvez la publier de la même façon pour que chacun compare.

Chaque binôme crée sa propre branche : `feature/docker-g23b-b2` (groupe et binôme), pour que deux binômes d'un même dépôt ne se marchent pas dessus.

## 4. Déroulement

| Horaire | Ce qui se passe | Vous |
|---|---|---|
| 0:00 | lire l'introduction, vérifier Docker (étape 0), récupérer la branche (étape 1) | projeter le schéma, donner la consigne, circuler pour les postes |
| 0:10 | `.dockerignore`, première moitié du `Dockerfile` (étapes 2 et 3) | surveiller les premiers `docker build`, souvent longs |
| 0:50 | image finale, serveur lancé, client dans le conteneur (étapes 4 et 5) | demander « pourquoi `127.0.0.1` ? » |
| 1:15 | arrêt du serveur, 10 s puis immédiat (étape 6) | laisser les binômes chronométrer, puis expliquer le signal |
| 1:30 | Docker Compose et rafale (étape 7) | vérifier le total 80005 |
| 1:50 | Git, nettoyage, contrôle final (étape 8) | bilan de 5 minutes en groupe |

Le premier `docker build` est la partie la plus lente de la séance. Si l'image `ubuntu:24.04` et le compilateur ne sont pas déjà en cache, prévoir plus de temps pour l'étape 3 et couper l'étape « pour aller plus loin ».

## 5. Les points à expliquer

- **Pourquoi deux étapes dans le Dockerfile.** La première contient le compilateur : lourde. La seconde ne reçoit que les exécutables : légère, sans compilateur, et lancée par un utilisateur sans droits.
- **Pourquoi les tests sont dans le `Dockerfile`.** Une image qui ne passe pas les tests n'est pas construite. C'est l'esprit de l'intégration continue du projet.
- **Pourquoi `docker stop` dure 10 s.** `docker stop` envoie `SIGTERM` au programme n° 1. Le serveur n'a pas de gestionnaire de signal et, comme n° 1 d'un conteneur, il ignore ce signal : après 10 s Docker envoie `SIGKILL` (code 137). Avec `--init` ou `init: true`, un petit processus n° 1 transmet le signal ; le serveur s'arrête par son comportement par défaut (code 143). Un gestionnaire dans le serveur (`std::signal`, arrêt propre des threads) serait plus propre : **le code n'a pas été modifié**.
- **Pourquoi `client` et `rafale` sont sous `network_mode: "service:serveur"`.** Ces deux programmes n'acceptent qu'une adresse IP écrite en chiffres (le client appelle `inet_pton`, la rafale écrit `127.0.0.1` dans le code). Avec ce réglage, ils partagent le réseau du serveur : `127.0.0.1` est le serveur. Un nom de service comme `serveur` ne fonctionnerait pas ; c'est une limite du code actuel, pas de Docker.
- **Ce qu'est `-p 5000:5000`.** Sans lui, le serveur est lancé mais injoignable depuis le poste.

## 6. Ce qui a été essayé ici, et mesuré

Moteur Docker 29.10.1, Compose présent, Ubuntu 24.04, sur le corrigé (79 tests).

| Essai | Résultat |
|---|---|
| `docker build` des deux étapes | réussi, `ctest` : 1/1 passé (le test regroupe tous les tests unitaires) |
| `--target compilation` seul | réussi |
| `docker run -d -p 5000:5000` | serveur en écoute, port publié |
| `docker exec -i serveur client 127.0.0.1 5000` | `CYBERLOG pret`, `STATS`, `BYE` |
| `rafale` depuis le poste vers le port publié | réponse du serveur correcte |
| `docker stop` sans `--init` | **10,2 s**, code de sortie **137** |
| `docker stop` avec `--init` | **0,2 s**, code de sortie **143** |
| `docker compose up -d serveur` puis `docker compose run --rm rafale` | **80005 pour 80005 attendus** |
| `docker compose run --rm -T client` | réponses correctes |
| `docker compose logs`, `docker compose down` | 19 lignes de journal, arrêt en 0,3 s |
| `serveur_sans_mutex`, rafale 8 × 50 000, dans un conteneur | 399 899 et 399 768 pour 400 009 attendus : des requêtes perdues |
| même expérience depuis le poste | 399 950, 399 938 et 399 970 |

Le total attendu vaut le nombre de messages plus une requête de contrôle par client plus une : 80 005 pour 4 clients, 400 009 pour 8.

### Ce qui n'a pas pu être vérifié

- **Le téléchargement de l'image `ubuntu:24.04`** : l'accès à Docker Hub est bloqué dans cet environnement. J'ai fabriqué une image locale du même nom à partir de ce poste Ubuntu 24.04 pour essayer le reste. Les `docker build`, `run`, `stop` et `compose` ci-dessus sont donc réels, **mais** :
  - la ligne `apt-get update && apt-get install g++ cmake make` n'a **pas** été exécutée (le compilateur était déjà dans mon image) ; elle est standard, mais à tester chez vous ;
  - mon image finale contient donc un compilateur, ce que la vraie ne contient pas ; je n'ai pas pu confirmer l'écart de taille entre les deux images ;
  - l'utilisateur `cyberlog` a été créé et vérifié (`uid` système).
- **Docker Desktop sous Windows**, WSL2, PowerShell, Git Bash : non essayés. Les remarques du guide (`winpty`, `-it`) viennent de ma connaissance de ces outils, non d'un essai.
- **`docker run --rm hello-world`** : non essayé (accès bloqué).
- **GitHub** : la publication de la branche suit la forme déjà utilisée pour l'évolution POO, non essayée sur GitHub.
- **Le temps réel de la séance** : les durées sont des estimations, sans essai avec des étudiants.

## 7. Si ça ne se passe pas bien

| Symptôme | Cause probable | Que faire |
|---|---|---|
| `docker build` bloqué sur `apt-get` | proxy du lycée | utiliser la solution `bonus/docker-solution` sur un poste qui passe, ou donner l'image déjà construite : `docker save`/`docker load` |
| Docker Desktop ne démarre pas | WSL2 ou virtualisation absente | travailler à deux sur un poste qui fonctionne |
| build très long | l'image de base n'est pas en cache | laisser tourner, passer à la lecture de l'étape suivante |
| `port is already allocated` | deux conteneurs ou deux binômes sur le même poste | `docker ps`, `docker rm -f`, ou changer le port publié |
| la rafale annonce plus que prévu | le compteur du serveur n'a pas été remis à zéro | `docker compose down` puis `up -d serveur` |
| `the input device is not a TTY` | `-it` dans Git Bash sous Windows | PowerShell, ou `winpty` |
| un binôme a modifié `main` | erreur de branche | voir le guide Git ; `main` est protégée dans les dépôts de groupe |

Plan B si Docker est inutilisable sur les postes : projeter votre propre poste, en suivant le guide étudiant, et laisser les étudiants lire et poser des questions.

## 8. Pour aller plus loin (idées, non essayées)

- Faire résoudre un nom de machine par `client` et `rafale` (`getaddrinfo`) : un vrai réseau Compose avec des noms de service deviendrait possible. Cela demande de modifier le code.
- Un gestionnaire de `SIGTERM` dans le serveur, pour l'arrêt propre, sans `--init`.
- Un job d'intégration continue qui construit l'image et lance les tests.
- Une vérification de santé (`HEALTHCHECK`) qui envoie `PING` et attend `PONG`.

## 9. Commandes de nettoyage après la séance

```bash
docker compose down
docker rm -f serveur sm
docker image prune
docker system df
```

Ne laissez pas d'image ni de conteneur sur les postes partagés du lycée.
