# ThreadSanitizer : ce que tu dois préparer pour S3 bis (22/01)

Fiche enseignant · US-13 · moment prévu : de 0:50 à 1:20, « lire la sortie, avec et sans mutex »

## 1. C'est quoi ?

ThreadSanitizer (TSan) est un outil intégré à `g++` et `clang++`. On compile avec `-fsanitize=thread -g` : le programme surveille alors chaque accès à la mémoire pendant qu'il tourne. Il signale une **data race** quand deux threads touchent la même variable, que l'un au moins l'écrit, et qu'aucun mutex ne les ordonne.

**Son intérêt pédagogique** : il détecte la data race à coup sûr, même quand le résultat est juste par chance. Un compteur sans mutex peut afficher 400 000 une fois sur deux, ce qui ne prouve rien. TSan ne s'y trompe pas.

## 2. La preuve, obtenue sur `demo_threads`

J'ai compilé la branche `fourni/US-13` avec TSan sous Linux (g++ 13.3) et lancé `demo_threads`.

  Démonstration                        Résultat                                              TSan
  ------------------------------------ ----------------------------------------------------- ---------------------------------------
  1\. Sans protection (`total++`)      309 979 au lieu de 400 000 : des ajouts sont perdus   **2 alertes « data race »**, ligne 27
  2\. Avec mutex (`CompteurProtege`)   400 000, toujours exact                               **aucune alerte**
  3\. Parking à 2 places (sémaphore)   601 ms : 3 vagues de 200 ms                           aucune alerte

Le chiffre de la démonstration 1 change à chaque lancement. Le code de sortie du programme est 66 quand TSan a trouvé des data races.

## 3. Lire une alerte (extrait de la vraie sortie)

```text
WARNING: ThreadSanitizer: data race               ← l'alerte
  Read of size 4 at 0x7ffc6afa2310 by thread T2:   ← T2 LIT la variable
    #0 operator() outils/demo_threads.cpp:27          ← à cette ligne : total++
  Previous write of size 4 at 0x7ffc6afa2310 by thread T1:   ← T1 l'a ÉCRITE juste avant
    #0 operator() outils/demo_threads.cpp:27
  Thread T2 created by main thread at:
    #2 compteurSansProtection outils/demo_threads.cpp:26   ← là où on a lancé le thread
SUMMARY: ThreadSanitizer: data race outils/demo_threads.cpp:27 in operator()
```

**À dire aux étudiants** : « Même adresse, deux threads, une lecture et une écriture, aucun verrou : voilà une data race. La ligne indiquée est celle qu'il faut protéger. » Montre ensuite que la démonstration 2 ne produit aucune alerte.

## 4. Ce que tu dois préparer avant le 22/01

### Option A : sortie préparée (la plus sûre, aucun réseau)

Projette le fichier `sortie-tsan-demo_threads.txt` fourni avec cette fiche, ou imprime-le. Les étudiants lisent l'alerte et trouvent la ligne.

### Option B : en direct sous Linux ou WSL

Il te faut un poste Linux, ou WSL installé. Depuis le dossier du projet (branche `fourni/US-13-threads-mutex-semaphore`) :

```bash
cmake -S . -B build-tsan -DCMAKE_BUILD_TYPE=Debug -DCMAKE_CXX_FLAGS="-fsanitize=thread -g"
cmake --build build-tsan --target demo_threads
./build-tsan/demo_threads
echo $?
```

Le code de sortie `66` signale que TSan a trouvé des data races.

### Option C : dans la CI GitHub

Le job `threads-sanitizer` lance seulement les tests protégés (`Parallele`, `Mutex`, `Semaphore`, `Protocole`) : il reste vert, il ne montre pas de data race. Il illustre seulement le côté « avec mutex ».

**Sous Windows**, à ma connaissance, ni Visual Studio ni MinGW ne fournissent TSan : les postes des étudiants ne peuvent pas le lancer. C'est pour cela que le cahier de séance prévoit une sortie préparée.

## 5. Pièges

-   TSan ralentit le programme (plusieurs fois plus lent) : ne l'utilise **jamais pour les mesures de performance**.
-   Utilise `-g` : sans lui, l'alerte n'indique pas les lignes.
-   Sur certains noyaux Linux, TSan peut refuser de démarrer (« unexpected memory mapping »). Si cela t'arrive, la commande `sudo sysctl vm.mmap_rnd_bits=28` règle le plus souvent le problème. Je n'ai pas rencontré ce cas ici.
-   La sortie fournie vient de ma machine : les adresses, les numéros de thread et les versions varient chez toi, mais la structure de l'alerte est la même.

**Test à faire avant le 22/01** : lance l'option B une fois sur la machine que tu comptes utiliser, ou choisis l'option A et vérifie que le fichier s'affiche bien sur le vidéoprojecteur.
