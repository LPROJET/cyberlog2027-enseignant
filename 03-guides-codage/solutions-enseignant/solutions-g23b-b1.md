# Guide de codage pas à pas : groupe G23B, binôme B1 : solutions (enseignante)

Vous êtes **B1** du groupe G23B. Vos stories : US-01, US-02 (sprint 1), US-06 (sprint 2). **Réservé à l'enseignante.** Chaque solution est celle du dépôt corrigé. Ne la donnez pas : faites lire le test, poser la question, puis laissez le binôme chercher.

**Règles de travail**

- Pilote et copilote : l'un tape, l'autre relit et réfléchit. Échangez les rôles toutes les 30 minutes.
- Un TODO = un petit pas : compilez, lancez les tests de la story, **committez**. Zéro avertissement du compilateur.
- Lisez le test d'abord : un test rouge dit exactement ce qui est attendu. Un test « en attente » n'est pas encore actif : supprimez sa ligne `EN_ATTENTE` quand vous commencez la story.
- Commit : `type: ce qui change (US-xx)` avec `feat`, `fix`, `test`, `docs`, `refactor` ou `chore`. Un commit par petit pas.
- Git en console. Visual Studio sert à ouvrir le dossier, compiler et déboguer.

**Compiler et lancer les tests** (invite *Developer Command Prompt for VS 2022*, dans le dossier du dépôt) :

```
cmake -S . -B build
cmake --build build --config Release
build\Release\tests_unitaires.exe Journal.
```

Si `build\Release\` n'existe pas, essayez `build\tests_unitaires.exe`. `ctest` n'affiche qu'un seul test : c'est normal, tous les tests sont dans un seul exécutable.

**En retard ?** Dites-le au point de séance : les branches `depart-seance-3`, `depart-seance-3bis`, `depart-seance-4` et `depart-seance-5` sont des points de reprise (voir `guide-branches-et-todo.md`).

## US-01 : Charger un fichier de logs (S1 et S2)

**But.** Lire un flux ligne par ligne et construire un vecteur de `LogEntry`.

**Critères d'acceptation.**

- Un flux de 10 lignes valides donne 10 entrées.
- Un flux vide donne 0 entrée, sans erreur.
- Le fichier `data/exemple.log` donne 10 entrées valides et 1 rejet.

**Branche :** `feature/us-01-charger-logs` · **Fichiers :** src/journal.cpp (lireFlux) · **Tests :** Journal.FluxVide, Journal.FichierExemple

**Pour commencer.**

```
git fetch origin --prune
git switch main
git pull
git switch -c feature/us-01-charger-logs
```

### Étape 0 : écrire les tests à trous (TDD)

Dans `tests/test_journal.cpp`, complétez ces tests **avant** le code. Chaque test contient `A_COMPLETER();` : tant que vous ne l'avez pas écrit, il est **en attente** (ni vert ni rouge, la CI reste verte). Dès que vous le remplacez par vos `EXPECT_…`, il devient actif. Inspirez-vous des tests déjà écrits au-dessus. Les tests déjà écrits de la story commencent par `EN_ATTENTE(...)` : **supprimez cette ligne** pour les activer.

- `Journal.FluxAvecUneLigneInvalide` : flux Avec Une Ligne Invalide
- `Journal.LignesVidesEtFinsDeLigneWindows` : lignes Vides Et Fins De Ligne Windows
- `Journal.FichierExemple` : fichier Exemple

```
cmake -S . -B build
cmake --build build --config Release
build\Release\tests_unitaires.exe Journal.
```

### Fonction `lireFlux` (`src/journal.cpp`)

#### Étape 1 : TODO 1

**À faire.** Mettre rejetees à 0.

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe Journal.`.

**Commit.** `feat: lireFlux, TODO 1 (US-01)`

#### Étape 2 : TODO 2

**À faire.** Lire chaque ligne avec std::getline(flux, ligne).

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe Journal.`.

**Commit.** `feat: lireFlux, TODO 2 (US-01)`

#### Étape 3 : TODO 3

**À faire.** Enlever le '\r' final ; ignorer les lignes vides SANS les compter.

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe Journal.`.

**Commit.** `feat: lireFlux, TODO 3 (US-01)`

#### Étape 4 : TODO 4

**À faire.** Appeler lireLigne : si c'est valide, ajouter l'entrée au vecteur, sinon rejetees++.

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe Journal.`.

**Commit.** `feat: lireFlux, TODO 4 (US-01)`

**Solution (corrigé).** Tout le corps de la fonction, d'un bloc :

```cpp
std::vector<LogEntry> lireFlux(std::istream& flux, int& rejetees) {
    std::vector<LogEntry> entrees;
    rejetees = 0;
    std::string ligne;
    while (std::getline(flux, ligne)) {
        if (!ligne.empty() && ligne[ligne.size() - 1] == '\r') {
            ligne.erase(ligne.size() - 1);
        }
        if (ligne.empty()) continue;          // ligne vide : ignorée, non comptée

        LogEntry entree;
        if (lireLigne(ligne, entree)) {
            entrees.push_back(entree);
        } else {
            rejetees++;
        }
    }
    return entrees;
}
```

**Ce qu'il faut leur faire dire.** Boucle `std::getline`, appel de `lireLigne` pour chaque ligne. Ignorer les lignes vides sans les compter.

**Pièges fréquents.** Oublier de gérer le flux vide. Compter la ligne vide comme rejetée.

### Fin de la story

1. Tous les tests `Journal.*` sont verts, zéro avertissement.
2. `git push -u origin feature/us-01-charger-logs`, ouvrez la **pull request** (modèle fourni), liez-la à la story.
3. Complétez les diagrammes liés à la story : etat-ligne-journal, uml-sequence.
4. Votre PR est relue par le binôme **B2**.

**Bloqué ?** Essayez d'abord 15 minutes seuls, puis ouvrez le guide de codage de cette story (étiquette « si bloqué », fichier `US-01`). Toujours bloqués : levez la main.


## US-02 : Ignorer et compter les lignes invalides (S1 et S2)

**But.** Rendre `lireLigne` strict : 5 champs, horodatage entièrement numérique, événement et résultat connus, IP non vide ; compter les rejets.

**Critères d'acceptation.**

- Une ligne corrompue sur 11 : 10 entrées, 1 rejet.
- Une ligne vide est ignorée, non comptée.
- `\r` final accepté (fins de ligne Windows).

**Branche :** `feature/us-02-lignes-invalides` · **Fichiers :** src/journal.cpp (lireLigne) · **Tests :** Journal.* (11 autres tests)

**Pour commencer.**

```
git fetch origin --prune
git switch main
git pull
git switch -c feature/us-02-lignes-invalides
```

### Étape 0 : écrire les tests à trous (TDD)

Dans `tests/test_journal.cpp`, complétez ces tests **avant** le code. Chaque test contient `A_COMPLETER();` : tant que vous ne l'avez pas écrit, il est **en attente** (ni vert ni rouge, la CI reste verte). Dès que vous le remplacez par vos `EXPECT_…`, il devient actif. Inspirez-vous des tests déjà écrits au-dessus. Les tests déjà écrits de la story commencent par `EN_ATTENTE(...)` : **supprimez cette ligne** pour les activer.

- `Journal.TropPeuDeChamps` : trop Peu De Champs
- `Journal.TropDeChamps` : trop De Champs
- `Journal.HorodatageNonNumerique` : horodatage Non Numerique
- `Journal.HorodatagePartiellementNumerique` : horodatage Partiellement Numerique
- `Journal.EvenementInconnu` : evenement Inconnu
- `Journal.ResultatInconnu` : resultat Inconnu
- `Journal.IpVide` : ip Vide
- `Journal.FinDeLigneWindows` : fin De Ligne Windows

```
cmake -S . -B build
cmake --build build --config Release
build\Release\tests_unitaires.exe Journal.
```

### Fonction `lireLigne` (`src/journal.cpp`)

#### Étape 1 : TODO 1

**À faire.** (US-02) Copier la ligne dans une variable et enlever le '\r' final s'il existe.

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe Journal.`.

**Commit.** `feat: lireLigne, TODO 1 (US-02)`

#### Étape 2 : TODO 2

**À faire.** (US-02) Champ 0 : estNombre(...) ; champs 1 et 2 : non vides.

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe Journal.`.

**Commit.** `feat: lireLigne, TODO 2 (US-02)`

#### Étape 3 : TODO 3

**À faire.** (US-02) Champ 3 : LOGIN, LOGOUT, FILE_ACCESS ou SUDO ; champ 4 : SUCCESS ou FAIL.

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe Journal.`.

**Commit.** `feat: lireLigne, TODO 3 (US-02)`

**Solution (corrigé).** Tout le corps de la fonction, d'un bloc :

```cpp
bool lireLigne(const std::string& ligne, LogEntry& entree) {
    // 1. Enlever le '\r' final des fichiers créés sous Windows
    std::string texte = ligne;
    if (!texte.empty() && texte[texte.size() - 1] == '\r') {
        texte.erase(texte.size() - 1);
    }

    // 2. Il faut exactement 5 champs
    std::vector<std::string> champs = decouper(texte, ';');
    if (champs.size() != 5) return false;

    // 3. Vérifier chaque champ
    if (!estNombre(champs[0])) return false;
    if (champs[1].empty() || champs[2].empty()) return false;

    const std::string& evenement = champs[3];
    if (evenement != "LOGIN" && evenement != "LOGOUT" &&
        evenement != "FILE_ACCESS" && evenement != "SUDO") {
        return false;
    }
    const std::string& resultat = champs[4];
    if (resultat != "SUCCESS" && resultat != "FAIL") return false;

    // 4. Tout est correct : remplir l'entrée
    entree.horodatage = std::stoll(champs[0]);
    entree.ip = champs[1];
    entree.utilisateur = champs[2];
    entree.evenement = evenement;
    entree.resultat = resultat;
    return true;
}
```

**Ce qu'il faut leur faire dire.** Retirer `\r`, découper sur `;`, vérifier chaque champ. `std::stoll` accepte `123abc` : vérifier que **tout** le texte est numérique (`estNombre`).

**Pièges fréquents.** Accepter `123abc` comme horodatage. Oublier `\r` : le fichier Windows est rejeté.

### Fin de la story

1. Tous les tests `Journal.*` sont verts, zéro avertissement.
2. `git push -u origin feature/us-02-lignes-invalides`, ouvrez la **pull request** (modèle fourni), liez-la à la story.
3. Complétez les diagrammes liés à la story : etat-ligne-journal, uml-sequence.
4. Votre PR est relue par le binôme **B2**.

**Bloqué ?** Essayez d'abord 15 minutes seuls, puis ouvrez le guide de codage de cette story (étiquette « si bloqué », fichier `US-02`). Toujours bloqués : levez la main.


## US-06 : Produire un rapport trié par gravité (S3)

**But.** Assembler les règles, trier les alertes (niveau décroissant, puis date), écrire le rapport (20 alertes détaillées au plus).

**Critères d'acceptation.**

- CRITIQUE, puis ELEVEE, puis MOYENNE.
- À niveau égal : par date croissante.
- Compteurs `Alertes : N (Critique=..., Elevee=..., Moyenne=...)`.
- Au-delà de 20 : `... (N alertes supplementaires)`.

**Branche :** `feature/us-06-rapport` · **Fichiers :** src/analyse.cpp, src/rapport.cpp · **Tests :** Analyser.*, Rapport.*, Integration.*

**Pour commencer.**

```
git fetch origin --prune
git switch main
git pull
git switch -c feature/us-06-rapport
```

### Étape 0 : écrire les tests à trous (TDD)

Dans `tests/test_rapport.cpp`, complétez ces tests **avant** le code. Chaque test contient `A_COMPLETER();` : tant que vous ne l'avez pas écrit, il est **en attente** (ni vert ni rouge, la CI reste verte). Dès que vous le remplacez par vos `EXPECT_…`, il devient actif. Inspirez-vous des tests déjà écrits au-dessus. Les tests déjà écrits de la story commencent par `EN_ATTENTE(...)` : **supprimez cette ligne** pour les activer.

- `Rapport.DetailDeLaPremiereAlerte` : detail De La Premiere Alerte
- `Rapport.LimiteLeDetailA20Alertes` : limite Le Detail A20 Alertes
- `Rapport.PasDeLigneSupplementaireA20Alertes` : pas De Ligne Supplementaire A20 Alertes
- `Analyser.JournalVide` : journal Vide

```
cmake -S . -B build
cmake --build build --config Release
build\Release\tests_unitaires.exe Rapport.
```

### Fonction `analyser` (`src/analyse.cpp`)

#### Étape 1 : TODO 1

**À faire.** Lancer detecterForceBrute(entrees, seuil, fenetre), detecterListeNoire et detecterHorsHoraires, et ajouter toutes les alertes dans un même vecteur (insert).

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe Rapport.`.

**Commit.** `feat: analyser, TODO 1 (US-06)`

#### Étape 2 : TODO 2

**À faire.** Écrire une fonction  static bool placerAvant(const Alerte& a, const Alerte& b) (niveau le plus grave d'abord, puis horodatage le plus ancien) au-dessus de analyser.

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe Rapport.`.

**Commit.** `feat: analyser, TODO 2 (US-06)`

#### Étape 3 : TODO 3

**À faire.** Trier avec std::stable_sort(debut, fin, placerAvant).

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe Rapport.`.

**Commit.** `feat: analyser, TODO 3 (US-06)`

**Solution (corrigé).** Tout le corps de la fonction, d'un bloc :

```cpp
std::vector<Alerte> analyser(const std::vector<LogEntry>& entrees,
                             const std::vector<std::string>& listeNoire,
                             int seuil, int fenetre) {
    std::vector<Alerte> toutes;

    std::vector<Alerte> a = detecterForceBrute(entrees, seuil, fenetre);
    toutes.insert(toutes.end(), a.begin(), a.end());

    a = detecterListeNoire(entrees, listeNoire);
    toutes.insert(toutes.end(), a.begin(), a.end());

    a = detecterHorsHoraires(entrees);
    toutes.insert(toutes.end(), a.begin(), a.end());

    a = detecterSuccesApresEchecs(entrees, seuil, fenetre);
    toutes.insert(toutes.end(), a.begin(), a.end());

    std::stable_sort(toutes.begin(), toutes.end(), placerAvant);
    return toutes;
}
```

### Fonction `ecrireRapport` (`src/rapport.cpp`)

#### Étape 4 : TODO 1

**À faire.** Compter les alertes par niveau (3, 2, 1).

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe Rapport.`.

**Commit.** `feat: ecrireRapport, TODO 1 (US-06)`

#### Étape 5 : TODO 2

**À faire.** Écrire l'en-tête : "=== Rapport CyberLog ===", lignes analysées et rejetées, ligne "Alertes : N (Critique=.., Elevee=.., Moyenne=..)", la durée avec std::fixed << std::setprecision(1), puis "--- Detail ---".

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe Rapport.`.

**Commit.** `feat: ecrireRapport, TODO 2 (US-06)`

#### Étape 6 : TODO 3

**À faire.** Écrire les maxDetails premières alertes : [NIVEAU] t=... ip=... regle : message

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe Rapport.`.

**Commit.** `feat: ecrireRapport, TODO 3 (US-06)`

#### Étape 7 : TODO 4

**À faire.** S'il y en a davantage : "... (N alertes supplementaires)".

**Vérifier.** Compilez (zéro avertissement), lancez `tests_unitaires.exe Rapport.`.

**Commit.** `feat: ecrireRapport, TODO 4 (US-06)`

**Solution (corrigé).** Tout le corps de la fonction, d'un bloc :

```cpp
void ecrireRapport(std::ostream& sortie, const std::vector<Alerte>& alertes,
                   int lignesLues, int lignesRejetees, double dureeMs, int maxDetails) {
    // Compter les alertes par niveau
    int critique = 0, elevee = 0, moyenne = 0;
    for (std::size_t i = 0; i < alertes.size(); i++) {
        if (alertes[i].niveau == 3) critique++;
        else if (alertes[i].niveau == 2) elevee++;
        else moyenne++;
    }

    sortie << "=== Rapport CyberLog ===\n";
    sortie << "Lignes analysees : " << lignesLues << "\n";
    sortie << "Lignes rejetees : " << lignesRejetees << "\n";
    sortie << "Alertes : " << alertes.size() << " (Critique=" << critique
           << ", Elevee=" << elevee << ", Moyenne=" << moyenne << ")\n";
    sortie << "Duree d'analyse : " << std::fixed << std::setprecision(1) << dureeMs << " ms\n";
    sortie << "--- Detail ---\n";

    int affichees = 0;
    for (std::size_t i = 0; i < alertes.size() && affichees < maxDetails; i++) {
        const Alerte& a = alertes[i];
        sortie << "[" << nomNiveau(a.niveau) << "] t=" << a.horodatage << " ip=" << a.ip
               << " " << a.regle << " : " << a.message << "\n";
        affichees++;
    }
    if (static_cast<int>(alertes.size()) > maxDetails) {
        sortie << "... (" << (static_cast<int>(alertes.size()) - maxDetails)
               << " alertes supplementaires)\n";
    }
}
```

**Ce qu'il faut leur faire dire.** `std::stable_sort` avec une fonction de comparaison. `ecrireRapport` écrit dans un `std::ostream&`.

**Pièges fréquents.** Tri croissant au lieu de décroissant. Oublier la limite de 20.

### Fin de la story

1. Tous les tests `Rapport.*` sont verts, zéro avertissement.
2. `git push -u origin feature/us-06-rapport`, ouvrez la **pull request** (modèle fourni), liez-la à la story.
3. Complétez les diagrammes liés à la story : sysml-ibd, etat-user-story.
4. Votre PR est relue par le binôme **B2**.

**Bloqué ?** Essayez d'abord 15 minutes seuls, puis ouvrez le guide de codage de cette story (étiquette « si bloqué », fichier `US-06`). Toujours bloqués : levez la main.

