# Jeu de rôle « le guichet » : les sockets en 20 minutes (mardi 26/01, cours commun)

*Document enseignant. Se joue **sans ordinateur et sans Internet**, avec 14 étudiants (G23B + G14B) dans la salle, après le cours « sockets » et avant la séance S4. Matériel : papier, feutres, 4 chaises, un tableau.*

## Idée

Un guichet de la poste joue le rôle du **serveur CyberLog** : il a une **adresse** (le bâtiment), un **numéro de guichet** (le port), **4 places** assises (le sémaphore) et un **compteur de requêtes** écrit sur un tableau (la variable partagée que protège le mutex). Les **clients** sont les étudiants.

## Correspondance (à écrire au tableau)

| Dans la salle | En réseau | Dans le code C++ |
|---|---|---|
| Le bâtiment (la salle) | adresse IP (`127.0.0.1` : « je reste dans la même salle ») | `127.0.0.1` |
| Le numéro du guichet | le port (5000) | `5000` |
| Le guichetier ouvre son guichet | création du socket, puis `bind` | `socket()`, `bind()` |
| Il affiche « ouvert » | `listen` | `listen()` |
| Il appelle le client suivant | `accept` | `accept()` |
| Le client se présente | `connect` | `connect()` |
| Une question écrite sur un papier | `send` | `send()` |
| La réponse écrite | `recv` | `recv()` |
| Le client dit « au revoir » | `QUIT` puis fermeture | `close` |
| 4 chaises dans la salle d'attente | sémaphore à 4 places | `semaphore` |
| Le compteur au tableau | variable partagée `requetes` | `std::mutex` |
| Le stylo unique | le mutex : un seul écrit à la fois | `lock_guard` |
| Le vigile à l'entrée | pare-feu | règle Windows à autoriser |

## Déroulé (20 minutes)

| Heure | Durée | Scène | Ce qu'on fait |
|---|---|---|---|
| 0:00 | 3 min | Distribution | 1 étudiant **guichetier**, 1 étudiant **vigile**, 12 **clients** numérotés de 1 à 12. Le reste de la correspondance est au tableau. |
| 0:03 | 4 min | Scène 1 : un seul client | Le guichetier « ouvre » (il écrit `5000` sur une affiche), le client 1 se présente, pose une question écrite (`PING`), reçoit la réponse (`PONG`), dit `QUIT`. Le groupe nomme à voix haute les appels (socket, bind, listen, accept, connect, send, recv, close). |
| 0:07 | 4 min | Scène 2 : la file d'attente | Les 12 clients arrivent en même temps. Seules **4 chaises** : les 4 premiers entrent, les autres attendent debout. Quand l'un dit `QUIT`, la chaise est donnée **au premier qui attend**. On compte combien de fois quelqu'un a dû attendre. |
| 0:11 | 5 min | Scène 3 : le compteur partagé | **Sans règle** : les clients assis écrivent tous en même temps sur le tableau « requêtes = ... » (chacun lit le nombre, puis écrit nombre + 1 une fois que l'enseignante a dit « top »). On obtient un total faux. **Avec règle** : un seul stylo, il circule : un seul écrit à la fois. Le total est juste. |
| 0:16 | 3 min | Le vigile | Le vigile refuse l'entrée au client 12 (« pare-feu »). Le groupe dit comment on débloque : autoriser `serveur.exe` pour les réseaux privés. |
| 0:19 | 1 min | Lien avec le projet | « Vendredi en S4, vous lancez `rafale 4 20000 5000` : 4 clients envoient 20 000 messages. Le résultat attendu est `STATS requetes=80005`. » |

**À faire dire aux étudiants en fin de jeu** : « Si le serveur n'avait que 1 chaise, que se passerait-il ? » (les clients passent un par un, en file). « Pourquoi 80005 et pas 80000 ? » (4 × 20 000 messages, plus 5 requêtes de contrôle : `PING`, `STATS`, `QUIT`...).

## Scène 3 en détail (la plus importante)

1. Écrire `requetes = 0` au tableau.
2. Cinq étudiants assis se mettent devant le tableau, chacun avec un feutre.
3. Tu dis « top » : tous **lisent** le nombre, le **retiennent**, puis tu dis « écrivez » : tous effacent et écrivent leur nombre + 1. Résultat : tout le monde a écrit la même valeur : **1 au lieu de 5**.
4. On le dit en mots : « lire, calculer, écrire » ne forme pas une seule opération. C'est la **data race**.
5. Même scène avec **un seul feutre** : un étudiant lit, calcule, écrit, puis passe le feutre. Résultat : 5. C'est le mutex.

## Si tu veux montrer le vrai serveur ensuite (facultatif, sans Internet)

Le serveur et le client tournent sur le **même PC** (`127.0.0.1`) : pas besoin de réseau. Depuis le dossier du projet, déjà compilé :

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
```

Terminal 1 :

```bash
build\serveur.exe 5000 4
```

Terminal 2 :

```bash
build\client.exe
```

Rafale (terminal 3) :

```bash
build\rafale.exe 4 20000 5000
```

Résultat attendu : `STATS requetes=80005`. Si Windows demande d'autoriser `serveur.exe` : réseaux **privés** seulement. Si le port est occupé : `build\serveur.exe 5001 4` et `build\rafale.exe 4 20000 5001`. **Prévois une capture d'écran de secours** de ce résultat, au cas où la démonstration ne marcherait pas.

## À imprimer : les cartes de rôle

Découper : une carte par rôle.

### Carte « Guichetier »

Tu es le serveur. Tu écris le numéro de ton guichet sur l'affiche (**5000**). Tu appelles un client à la fois pour les 4 chaises. Tu réponds par écrit. Tu notes dans le tableau « requêtes » : **un seul stylo** pour ça.

### Carte « Vigile (pare-feu) »

Tu es à la porte. Tu laisses entrer seulement les clients de la liste autorisée (la liste est donnée par l'enseignante). Tu expliques à voix haute pourquoi tu refuses quelqu'un.

### Carte « Client (numéro 1 à 12) »

Tu es un client. Tu connais **l'adresse** (la salle) et **le port** (5000). Tu écris ta question sur un papier (`PING`, `STATS`, `QUIT`). Tu attends la réponse écrite. Si les 4 chaises sont prises, tu attends debout : **tu ne te bats pas, tu attends ton tour**.

## À vérifier avant le cours

- [ ] Le cours « sockets » a eu lieu juste avant (25 minutes, `cours-sockets-resume`).
- [ ] 4 chaises, des feutres de 5 couleurs, un tableau libre.
- [ ] Les cartes sont imprimées et découpées.
- [ ] Capture d'écran de secours de `rafale` (résultat `STATS requetes=80005`).
- [ ] Le planning de ce cours a un minutage de 1 h : cours 25 min + jeu 20 min + QCM 10 min (`qcm-sockets-threads.html`) + annonce S4 5 min. Si tu manques de temps, coupe la scène 2.
