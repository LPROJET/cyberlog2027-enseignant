# Mémo CMake pour l'enseignante : comprendre, expliquer, dépanner

*Document enseignant · basé sur le `CMakeLists.txt` réel du projet CyberLog 2027 · toutes les commandes marquées « essayé » ont été exécutées sous Linux (CMake 3.28, g++). Rien n'a été essayé sous Windows ni dans Visual Studio : ces points sont signalés.*

## 1. L'idée en cinq phrases

1. **CMake n'est pas un compilateur.** C'est un *générateur* : à partir de `CMakeLists.txt` il écrit les fichiers qu'un autre outil (Make, Ninja, Visual Studio) utilisera pour compiler.
2. Il travaille en **deux temps** : *configurer* (lire `CMakeLists.txt`, écrire les fichiers de compilation dans un dossier `build/`), puis *compiler* (lancer le compilateur).
3. Le dossier `build/` est **jetable** : on peut le supprimer et le régénérer. Il n'entre jamais dans Git (il est dans le `.gitignore`).
4. Les sources restent à part, dans `src/`, `app/`, `outils/`, `tests/` : c'est la construction **« hors source »** (*out-of-source*).
5. `ctest` n'est pas CMake à proprement parler : c'est l'outil de CMake qui **lance les tests** déclarés par `add_test`.

## 2. Les trois commandes du projet

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
```

| Élément | Signification |
|---|---|
| `-S .` | **S**ource : le dossier qui contient `CMakeLists.txt` (ici le dossier courant) |
| `-B build` | **B**uild : le dossier où écrire les fichiers générés (créé s'il n'existe pas) |
| `-DNOM=valeur` | **D**éfinit une variable du cache, ici `CMAKE_BUILD_TYPE=Release` |
| `--build build` | demande à CMake de lancer l'outil de compilation (Make, Ninja…) dans `build` |
| `--config Release` | choisit la configuration **pour les générateurs multi-configuration** ; ignoré par Make et Ninja |
| `--test-dir build` | dossier où se trouvent les tests |
| `-C Release` | idem pour `ctest` : configuration à tester (même remarque) |
| `--output-on-failure` | affiche la sortie du programme de test seulement s'il échoue |

**Pourquoi la même configuration à deux endroits ?** Selon le générateur, la configuration (Debug ou Release) se choisit soit à la **configuration** (`-DCMAKE_BUILD_TYPE`, générateurs mono-configuration : Make, Ninja), soit à la **compilation** (`--config`, générateurs multi-configuration : Visual Studio en console). On donne les deux : la commande marche partout. C'est ce que fait la CI.

## 3. `CMakeLists.txt` lu ligne à ligne

| Bloc | Ce qu'il fait | Ce qu'il faut en retenir |
|---|---|---|
| `cmake_minimum_required(VERSION 3.16)` | refuse un CMake plus ancien que 3.16 | version minimale, pas la version utilisée |
| `project(CyberLog LANGUAGES CXX)` | nomme le projet, active le C++ | |
| `set(CMAKE_CXX_STANDARD 17)` + `..._REQUIRED ON` | exige C++17 | sans `REQUIRED`, CMake pourrait retomber sur une version plus ancienne sans prévenir |
| `if(MSVC) add_compile_options(/W4 /utf-8) else() add_compile_options(-Wall -Wextra)` | avertissements maximum, par compilateur | règle de la Definition of Done : zéro avertissement |
| `find_package(Threads REQUIRED)` | cherche la bibliothèque de threads du système | nécessaire pour `std::thread` (US-13, US-14) |
| `file(GLOB SOURCES_METIER CONFIGURE_DEPENDS .../src/*.cpp)` | liste tous les `.cpp` de `src/` | **une story = un fichier dans `src/`** : rien à ajouter dans CMake |
| `add_library(cyberlog_lib ...)` | fabrique une bibliothèque avec tout le code métier | tests et programmes la réutilisent : le code est compilé une seule fois |
| `target_include_directories(cyberlog_lib PUBLIC src)` | `#include "journal.h"` marche partout | `PUBLIC` : vaut aussi pour ceux qui utilisent la bibliothèque |
| `target_link_libraries(cyberlog_lib PUBLIC Threads::Threads)` | relie les threads | |
| `if(WIN32) ... ws2_32` | ajoute Winsock sous Windows | les sockets de US-14 |
| `foreach(source ${SOURCES_OUTILS})` + `add_executable(${nom} ...)` | un fichier de `outils/` = un exécutable du même nom | `generateur`, `banc_essai`, `demo_threads`, `client`, `rafale` ; `get_filename_component(... NAME_WE)` enlève dossier et extension |
| `if(EXISTS app/main.cpp) add_executable(cyberlog ...)` | crée `cyberlog` seulement si le fichier existe | permet au dépôt étudiant, au début, de compiler sans `main.cpp` |
| `if(EXISTS app/serveur.cpp)` : `serveur` et `serveur_sans_mutex` | créés **seulement si** `app/serveur.cpp` existe (branche `fourni/US-14-serveur-tcp`) ; **le même fichier**, compilé deux fois | `target_compile_definitions(... SANS_MUTEX)` définit une macro seulement pour le second : décision D8 du dossier de conception |
| `find_package(Doxygen QUIET)` + `add_custom_target(doc ...)` | crée la cible `doc` si Doxygen est installé | `cmake --build build --target doc` (non essayé ici) |
| `enable_testing()` | active `ctest` | |
| `file(GLOB ... tests/test_*.cpp)` + `add_executable(tests_unitaires tests/main_tests.cpp ...)` | tous les `tests/test_*.cpp`, plus `main_tests.cpp` (le `main` des tests), forment **un seul** programme de tests | une story **ajoute** son fichier de tests |
| `target_compile_definitions(tests_unitaires PRIVATE DATA_DIR="...")` | donne aux tests le chemin du dossier `data/` | c'est ce qui permet `DATA_DIR "/exemple.log"` dans les tests |
| `add_test(NAME tests_unitaires COMMAND tests_unitaires)` | déclare **un** test à `ctest` | voir section 6 |

**`GLOB` et `CONFIGURE_DEPENDS`.** `file(GLOB ...)` fige la liste au moment de la configuration. Avec `CONFIGURE_DEPENDS`, CMake revérifie la liste **à chaque compilation**. Essayé : on crée `tests/test_cmake_essai.cpp`, on relance **seulement** `cmake --build build` : CMake affiche `Configuring done`, compile le nouveau fichier, et `build/tests_unitaires Cmake` donne `1 tests, 0 en echec`. Les étudiants n'ont donc jamais à relancer la configuration pour un nouveau fichier. (La documentation de CMake déconseille `GLOB` pour les gros projets ; c'est un choix pédagogique assumé ici.)

## 4. Ce que contient `build/`

Essayé (générateur Make sous Linux) :

| Élément | Rôle |
|---|---|
| `CMakeCache.txt` | la **mémoire** de CMake : `CMAKE_BUILD_TYPE`, compilateur, générateur… C'est là que `-D` s'enregistre |
| `Makefile`, `CMakeFiles/` | les fichiers générés pour compiler |
| `tests_unitaires`, `cyberlog`, `serveur`, … | les exécutables |
| `libcyberlog_lib.a` | la bibliothèque |
| `Testing/` | les résultats de `ctest` |

**Piège :** `CMakeCache.txt` retient les valeurs. Relancer `cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug` dans un `build` existant **change** le type (essayé : le cache passe de `Release` à `Debug`), mais les exécutables ne sont pas refaits tant qu'on ne recompile pas. Plus simple : **un dossier par configuration** (`build`, `build-debug`, `build-tsan`), comme le fait la CI.

**Pas de configuration dans les sources.** Un `cmake .` lancé à la racine (construction « dans les sources ») crée `CMakeCache.txt` et `CMakeFiles/` à côté de `src/` (essayé). C'est pourquoi le `.gitignore` les exclut, et pourquoi on tape toujours `-S . -B build`.

## 5. Debug et Release

Essayé, lignes de compilation réelles (g++, Make) :

| Configuration | Options ajoutées | Usage |
|---|---|---|
| `Release` | `-O3 -DNDEBUG` | optimisé ; c'est la configuration de la CI et des mesures de performance |
| `Debug` | `-g` | symboles pour le débogueur, sans optimisation ; Visual Studio l'utilise pour les points d'arrêt |

Dans les deux cas : `-std=gnu++17 -Wall -Wextra`. **Remarque :** CMake écrit `gnu++17` et non `c++17`, car les extensions du compilateur sont activées par défaut ; pour du C++17 strict, il faudrait `set(CMAKE_CXX_EXTENSIONS OFF)` (non fait, sans conséquence ici).

Les chiffres de performance du projet (34,6 ms pour 100 160 lignes) sont des mesures en **Release** : en Debug, on ne mesure rien d'utile.

## 6. `ctest` et les tests du projet

Essayé : `ctest -N` affiche `Total Tests: 1` : **un seul test**, `tests_unitaires`. Les 79 tests de `mini_test.h` vivent **à l'intérieur** de ce programme. Conséquences :
- `ctest` dit « 1 test réussi » ou « 1 test échoué » ; le détail est dans la sortie, d'où `--output-on-failure`.
- Pour lancer **une partie**, on appelle le programme avec un filtre : `build/tests_unitaires ForceBrute` (essayé : `12 tests, 0 en echec`) ; `build/tests_unitaires Mutex` donne 3 tests.
- `ctest -V` affiche la commande exacte et toute la sortie.

Erreur classique (essayée) : lancer `ctest` **sans avoir compilé**. Message : `Could not find executable .../build/tests_unitaires`. Il suffit de compiler.

## 7. Cibles utiles

Essayé : `cmake --build build --target help` liste les cibles : `all`, `clean`, `test`, `cyberlog_lib`, `cyberlog`, `serveur`, `serveur_sans_mutex`, `tests_unitaires`, `banc_essai`, `client`, `demo_threads`, `generateur`, `rafale`.

**Les cibles dépendent des fichiers présents.** Dans le dépôt étudiant de départ (essayé), `--target help` ne montre que `cyberlog`, `cyberlog_lib`, `banc_essai`, `generateur` et `tests_unitaires`. `demo_threads` arrive avec la branche `fourni/US-13-threads-mutex-semaphore`, et `serveur`, `serveur_sans_mutex`, `client`, `rafale` avec `fourni/US-14-serveur-tcp`. Un étudiant qui ne trouve pas `build/serveur` n'a donc pas encore fusionné cette branche : ce n'est pas une panne de CMake.

| Besoin | Commande |
|---|---|
| Compiler une seule cible (plus rapide) | `cmake --build build --target tests_unitaires` |
| Compiler en parallèle | `cmake --build build -j4` (ou `--parallel 4`) |
| Tout effacer sauf la configuration | `cmake --build build --target clean` |
| Repartir de zéro | supprimer le dossier `build`, puis les trois commandes |
| Voir les lignes de compilation | `cmake --build build --verbose` |
| Générer la documentation | `cmake --build build --target doc` (si Doxygen est installé ; non essayé) |
| Choisir un autre générateur | `cmake -S . -B build -G Ninja` (essayé avec Ninja : 45 étapes, tout compile) |
| Détecter les accès concurrents | `cmake -S . -B build-tsan -DCMAKE_BUILD_TYPE=Debug -DCMAKE_CXX_FLAGS="-fsanitize=thread -g"` puis `build-tsan/tests_unitaires Mutex` (essayé : 3 tests, 0 en echec) |

## 8. Correspondance avec la CI

| Étape du fichier `ci.yml` | Commande |
|---|---|
| Configurer | `cmake -S . -B build -DCMAKE_BUILD_TYPE=Release` |
| Compiler | `cmake --build build --config Release` |
| Lancer les tests | `ctest --test-dir build -C Release --output-on-failure` |
| Job `threads-sanitizer` | la configuration ThreadSanitizer ci-dessus, puis `tests_unitaires Parallele`, `Mutex`, `Semaphore`, `Protocole` |
| Job `documentation` | `doxygen Doxyfile` (Doxygen n'a jamais été exécuté pendant la préparation) |

## 9. Visual Studio

*D'après la documentation de CMake et de Visual Studio ; **non essayé ici**.*

- **« Ouvrir un dossier »** : Visual Studio reconnaît `CMakeLists.txt`, configure et compile tout seul. Il utilise en général Ninja et range ses fichiers dans `out/build/…` : c'est pourquoi `out/` et `.vs/` sont dans le `.gitignore`.
- La **liste déroulante** (x64-Debug, x64-Release) choisit la configuration. `F5` lance avec le débogueur.
- **En console sous Windows**, `cmake -S . -B build` choisit par défaut le générateur *Visual Studio* (multi-configuration) : il faut alors `--config Release` et `ctest -C Release` (d'où les deux options partout). Les exécutables sont dans `build/Release/`.
- Si la configuration échoue : « Projet > Supprimer le cache et reconfigurer » (équivalent de supprimer `build`).
- Visual Studio peut créer `CMakeSettings.json` ou `CMakeUserPresets.json` ; le `.gitignore` les exclut.

## 10. Erreurs fréquentes

| Message ou symptôme | Cause | Solution |
|---|---|---|
| `Could not find executable .../tests_unitaires` | `ctest` lancé sans compilation | `cmake --build build` d'abord |
| `Test not available without configuration` | générateur multi-configuration sans `-C` | `ctest -C Release` |
| `CMake Error: ... does not appear to contain CMakeLists.txt` | mauvais dossier avec `-S` | se placer à la racine du dépôt |
| `... is not a directory` après `--build` | le dossier de build n'existe pas | lancer d'abord la configuration |
| `undefined reference to 'pthread_...'` | `Threads::Threads` non lié | ne se produit pas ici (déjà lié à `cyberlog_lib`) |
| Un nouveau fichier n'est pas compilé | fichier mal nommé ou mal placé | `src/*.cpp`, `tests/test_*.cpp`, `outils/*.cpp` ; relancer `cmake --build build` |
| `error: ... does not name a type` | `#include` oublié | corriger le fichier source, pas CMake |
| Résultats « bizarres » après changement de compilateur ou de type | cache périmé | supprimer `build` |
| `CMakeCache.txt` ou `CMakeFiles/` apparaissent dans `git status` | `cmake .` lancé à la racine | les supprimer ; ils sont dans le `.gitignore` du projet |

## 11. Démonstration en classe (10 minutes)

1. `cmake -S . -B build -DCMAKE_BUILD_TYPE=Release` : montrer `Configuring done` et le dossier `build/`.
2. `cmake --build build -j4` : montrer les cibles construites.
3. `ctest -N`, puis `ctest --test-dir build -C Release --output-on-failure` : **1 test**, mais `build/tests_unitaires` affiche le détail.
4. Créer `tests/test_essai.cpp` (un `TEST` de 2 lignes), relancer **seulement** `cmake --build build` : le fichier est compilé sans reconfiguration.
5. Supprimer `build` : tout se régénère. Message à faire passer : **le dossier `build/` ne contient rien de précieux.**

## 12. Ce qui n'a pas été vérifié

Tout ce qui touche Windows (générateur Visual Studio, `build/Release/`, Ninja dans Visual Studio, `CMakeSettings.json`), la cible `doc` (Doxygen jamais exécuté), et les messages exacts de CMake sous une autre version que 3.28.
