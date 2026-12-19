# Cahier de séance : Groupe G14B · S2 (ven. 15/01)

**Sprint 1 : US-01 à US-04, US-10.** Stories du sprint 1 fusionnées dans main, revue R1 (non notée), rétrospective du sprint 1.

Scrum Master du jour : **B2**. Dépôt : `2027-2CIEL/cyberlog2027-g14b`.

## Déroulé conseillé (2 h)

| Minute | Étape |
|---|---|
| 0:00 | Point de séance (10 min) |
| 0:10 | Chaque binôme code sa story du sprint 1 : test d'abord, commit par petite étape |
| 1:00 | Première PR ouverte ; relecture croisée |
| 1:20 | **Revue R1** : 5 min par binôme, niveaux 1 à 4, questions orales |
| 1:40 | Rétrospective du sprint 1 (15 min) puis 5 min de fin |

## À préparer avant la séance

- [ ] Imprimer la grille de revue R1 (1 par binôme) et la grille de rétrospective.
- [ ] Vérifier que les PR de S1 sont fusionnées ou à jour.

## Fin de séance (20 dernières minutes)

- [ ] Fusions faites (Squash and merge, CI verte)
- [ ] Kanban à jour (cartes dans *Terminé*)
- [ ] Diagrammes du jour enregistrés
- [ ] Compte rendu du Scrum Master dans `docs/08-retrospectives.md`

## Tableau d'avancement (à remplir en circulant)

| Binôme | Story | Test écrit ? | Code écrit ? | PR ouverte ? | Blocage / aide donnée |
|---|---|---|---|---|---|
| B1 | US-01 |  |  |  |  |
| B2 | US-02 |  |  |  |  |
| B3 | US-03 |  |  |  |  |
| B4 | US-04, US-10 |  |  |  |  |

Phrase à rappeler aux étudiants : « Bloqué ? Essayez d'abord 15 minutes seuls, puis ouvrez le guide de codage de cette story (étiquette « si bloqué »). Toujours bloqués : levez la main. » Leur historique Git montre qui a codé et qui a recopié.

Chaque binôme a ensuite **une page recto-verso** : recto = mission, ce qu'il faut voir, questions, erreurs ; verso = corrigé commenté.

## Donner le corrigé (commandes Git)

Le corrigé est dans le dépôt **privé** `LPROJET/cyberlog2027-correction` : un commit par story, dont le message se termine par `(US-xx)`. On le donne **après** en avoir parlé au point de séance, on le note au Kanban (« corrigé donné »), et on demande au binôme d'expliquer un cas limite testé avant de valider la story.

**Une fois : préparer un dossier de travail** (côté enseignante, à ne pas partager)

```bash
git clone https://github.com/2027-2CIEL/cyberlog2027-g14b.git
cd cyberlog2027-g14b
git remote add correction https://github.com/LPROJET/cyberlog2027-correction.git
git fetch correction
```

Dossier déjà cloné : `git fetch origin` puis `git fetch correction`. Vérifier `git remote -v` avant de partager un dossier.

**Donner une story à un binôme bloqué.** Condition : les stories qui la précèdent sont déjà dans `main` du groupe (sinon, voir « tout le corrigé » plus bas). Le commit du corrigé se retrouve par son message ; `git restore --source` remplace les fichiers de la story, et `git add` est indispensable.

*B1 : US-01*

```bash
git log --oneline -1 "correction/main^{/US-01}"
git switch -c reprise/us-01 origin/main
git restore --source "correction/main^{/US-01}" -- src/journal.cpp tests/test_journal.cpp
git add src/journal.cpp tests/test_journal.cpp
git commit -m "feat: charger un fichier de logs avec lireFlux (US-01)"
git push -u origin reprise/us-01
```

*B2 : US-02*

```bash
git log --oneline -1 "correction/main^{/US-02}"
git switch -c reprise/us-02 origin/main
git restore --source "correction/main^{/US-02}" -- src/journal.cpp tests/test_journal.cpp
git add src/journal.cpp tests/test_journal.cpp
git commit -m "feat: valider chaque ligne et compter les lignes invalides (US-02)"
git push -u origin reprise/us-02
```

*B3 : US-03*

```bash
git log --oneline -1 "correction/main^{/US-03}"
git switch -c reprise/us-03 origin/main
git restore --source "correction/main^{/US-03}" -- src/forcebrute.cpp tests/test_forcebrute.cpp
git add src/forcebrute.cpp tests/test_forcebrute.cpp
git commit -m "feat: détecter la force brute, version simple (US-03)"
git push -u origin reprise/us-03
```

*B4 : US-04*

```bash
git log --oneline -1 "correction/main^{/US-04}"
git switch -c reprise/us-04 origin/main
git restore --source "correction/main^{/US-04}" -- src/regles.cpp tests/test_regles.cpp
git add src/regles.cpp tests/test_regles.cpp
git commit -m "feat: détecter les adresses IP de la liste noire (US-04)"
git push -u origin reprise/us-04
```

Si le binôme a déjà modifié l'un de ces fichiers, comparer d'abord : `git diff origin/<sa-branche> "correction/main^{/US-xx}" -- <fichier>`. Pour US-06, le commit du corrigé contient aussi US-07 et US-08 : le dire au binôme.

**Donner tout le corrigé de la séance au groupe** : le point de reprise `depart-seance-3`, qui contient le projet corrigé à la fin de cette séance. Voir ce qu'il contient, puis le donner sur une branche neuve :

```bash
git fetch origin
git diff --stat origin/main origin/depart-seance-3
git switch -c reprise/seance-3 origin/depart-seance-3
git push -u origin reprise/seance-3
```

Ouvrir ensuite une pull request depuis cette branche, relue par le binôme suivant. S'il y a un conflit : `git merge --abort`, et reprendre seulement les fichiers manquants (mémo 13, cas A à D).



<!--PB-->

# G14B · B1 · S2 (ven. 15/01) : Sprint 1 : US-01 à US-04, US-10

| | |
|---|---|
| Stories du binôme (sprint 1) | US-01 |
| Aujourd'hui | US-01 |
| Scrum Master du jour | B2 |
| Sa PR est relue par | B2 ; il relit la PR de B4 |

## Sa mission

- **US-01 : Charger un fichier de logs.** Test d'abord, un commit par petite étape. Lire un flux ligne par ligne et construire un vecteur de LogEntry. Branche `feature/us-01-charger-logs`.

## Ce que tu dois voir en circulant

- [ ] US-01 : Un flux de 10 lignes valides donne 10 entrées.
- [ ] US-01 : Un flux vide donne 0 entrée, sans erreur.
- [ ] US-01 : Le fichier data/exemple.log donne 10 entrées valides et 1 rejet.
- [ ] CI verte sur la PR ; au moins 2 commentaires utiles dans la relecture

## Questions à poser (une par étudiant, à l'oral)

- Que fait `getline` quand le flux est vide ? *(US-01)*
- Pourquoi ne compte-t-on pas la ligne vide parmi les rejets ? *(US-01)*
- Comment sais-tu que ton test est rouge avant d'écrire le code ? *(US-01)*

## Erreurs fréquentes

- Oublier de gérer le flux vide. *(US-01)*
- Compter la ligne vide comme rejetée. *(US-01)*

## Si le binôme est bloqué

- Phrase à dire : « Bloqué ? Essayez d'abord 15 minutes seuls, puis ouvrez le guide de codage de cette story (étiquette « si bloqué »). Toujours bloqués : levez la main. »
- Regardez ensuite l'historique Git de la branche : qui a commité quoi, et si le code ressemble mot pour mot au guide.

## Si le binôme est en retard

- Le noter au tableau d'avancement ; proposer le **point de reprise** : branche `fourni/` ou le test déjà complété par un autre binôme.
- Les stories bonus (US-09, US-12) sont les premières à sacrifier. Le mercredi d'accompagnement sert au rattrapage.


<!--PB-->

# Corrigé commenté : G14B · B1 · S2

## US-01 : Charger un fichier de logs

**Tests :** Journal.FluxVide, Journal.FichierExemple. **Lancer :** `tests_unitaires Journal`.

`src/journal.cpp (lireFlux)`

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

**À expliquer (30 s) :** Une boucle `std::getline` lit le flux ligne par ligne ; `lireLigne` décide si la ligne est valide ; les lignes vides sont ignorées sans être comptées ; le nombre de rejets sort par la référence `rejetees`.

**Diagrammes liés :** etat-ligne-journal, uml-sequence.



<!--PB-->

# G14B · B2 · S2 (ven. 15/01) : Sprint 1 : US-01 à US-04, US-10

| | |
|---|---|
| Stories du binôme (sprint 1) | US-02 |
| Aujourd'hui | US-02 |
| Scrum Master du jour | B2 |
| Sa PR est relue par | B3 ; il relit la PR de B1 |

## Sa mission

- **US-02 : Ignorer et compter les lignes invalides.** Test d'abord, un commit par petite étape. Rendre lireLigne strict : 5 champs, horodatage entièrement numérique, événement et résultat connus, IP non vide ; compter les rejets. Branche `feature/us-02-lignes-invalides`.

## Ce que tu dois voir en circulant

- [ ] US-02 : Une ligne corrompue sur 11 : 10 entrées, 1 rejet.
- [ ] US-02 : Une ligne vide est ignorée, non comptée.
- [ ] US-02 : \r final accepté (fins de ligne Windows).
- [ ] CI verte sur la PR ; au moins 2 commentaires utiles dans la relecture

## Questions à poser (une par étudiant, à l'oral)

- Pourquoi `stoll` accepte-t-il `123abc`, et comment l'évites-tu ? *(US-02)*
- Pourquoi retirer `\r` ? Que se passe-t-il sur un fichier Windows ? *(US-02)*
- Combien de champs attend `lireLigne` ? *(US-02)*

## Erreurs fréquentes

- Accepter '123abc' comme horodatage. *(US-02)*
- Oublier '\r' : le fichier Windows est rejeté. *(US-02)*

## Si le binôme est bloqué

- Phrase à dire : « Bloqué ? Essayez d'abord 15 minutes seuls, puis ouvrez le guide de codage de cette story (étiquette « si bloqué »). Toujours bloqués : levez la main. »
- Regardez ensuite l'historique Git de la branche : qui a commité quoi, et si le code ressemble mot pour mot au guide.

## Si le binôme est en retard

- Le noter au tableau d'avancement ; proposer le **point de reprise** : branche `fourni/` ou le test déjà complété par un autre binôme.
- Les stories bonus (US-09, US-12) sont les premières à sacrifier. Le mercredi d'accompagnement sert au rattrapage.


<!--PB-->

# Corrigé commenté : G14B · B2 · S2

## US-02 : Ignorer et compter les lignes invalides

**Tests :** Journal.* (11 autres tests). **Lancer :** `tests_unitaires Journal`.

`src/journal.cpp (lireLigne)`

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

**À expliquer (30 s) :** `lireLigne` est stricte : retirer `\r`, découper sur `;` à la main (pas de regex), exactement 5 champs, horodatage entièrement numérique (`estNombre`), événement et résultat connus, IP non vide.

**Diagrammes liés :** etat-ligne-journal, uml-sequence.



<!--PB-->

# G14B · B3 · S2 (ven. 15/01) : Sprint 1 : US-01 à US-04, US-10

| | |
|---|---|
| Stories du binôme (sprint 1) | US-03 |
| Aujourd'hui | US-03 |
| Scrum Master du jour | B2 |
| Sa PR est relue par | B4 ; il relit la PR de B2 |

## Sa mission

- **US-03 : Détecter la force brute (version simple).** Test d'abord, un commit par petite étape. 5 échecs LOGIN de la même IP dans une fenêtre de 60 s : une alerte ELEVEE par IP. Branche `feature/us-03-force-brute`.

## Ce que tu dois voir en circulant

- [ ] US-03 : 5 échecs en 40 s : 1 alerte.
- [ ] US-03 : 4 échecs : aucune.
- [ ] US-03 : 5 échecs en 59 s : alerte ; en 60 s : aucune (fin exclue).
- [ ] US-03 : Journal dans le désordre : même résultat.
- [ ] CI verte sur la PR ; au moins 2 commentaires utiles dans la relecture

## Questions à poser (une par étudiant, à l'oral)

- Pourquoi 5 échecs en 59 s alertent et en 60 s non ? *(US-03)*
- À quoi sert le `std::set` des IP déjà signalées ? *(US-03)*
- Le journal est dans le désordre : pourquoi le résultat ne change pas ? *(US-03)*

## Erreurs fréquentes

- Fenêtre fermée à droite ('<=') : le cas 60 s échoue. *(US-03)*
- Compter les 'SUCCESS'. *(US-03)*
- Une alerte par échec au lieu d'une par IP. *(US-03)*

## Si le binôme est bloqué

- Phrase à dire : « Bloqué ? Essayez d'abord 15 minutes seuls, puis ouvrez le guide de codage de cette story (étiquette « si bloqué »). Toujours bloqués : levez la main. »
- Regardez ensuite l'historique Git de la branche : qui a commité quoi, et si le code ressemble mot pour mot au guide.

## Si le binôme est en retard

- Le noter au tableau d'avancement ; proposer le **point de reprise** : branche `fourni/` ou le test déjà complété par un autre binôme.
- Les stories bonus (US-09, US-12) sont les premières à sacrifier. Le mercredi d'accompagnement sert au rattrapage.


<!--PB-->

# Corrigé commenté : G14B · B3 · S2

## US-03 : Détecter la force brute (version simple)

**Tests :** ForceBrute.* (10 tests). **Lancer :** `tests_unitaires ForceBrute`.

`src/forcebrute.cpp`

```cpp
std::vector<Alerte> detecterForceBruteSimple(const std::vector<LogEntry>& entrees,
                                             int seuil, int fenetre) {
    std::vector<Alerte> alertes;
    std::vector<std::string> ipDejaSignalees;

    for (std::size_t i = 0; i < entrees.size(); i++) {
        const LogEntry& e = entrees[i];
        if (!estEchec(e) || contient(ipDejaSignalees, e.ip)) continue;

        // Combien d'échecs de la même IP dans [e.horodatage, e.horodatage + fenetre[ ?
        int compte = 0;
        for (std::size_t j = 0; j < entrees.size(); j++) {
            const LogEntry& autre = entrees[j];
            if (estEchec(autre) && autre.ip == e.ip &&
                autre.horodatage >= e.horodatage &&
                autre.horodatage < e.horodatage + fenetre) {
                compte++;
            }
        }

        if (compte >= seuil) {
            alertes.push_back(creerAlerte(
                2, "ForceBrute", e.ip,
                std::to_string(compte) + " echecs de connexion en " +
                    std::to_string(fenetre) + " s depuis " + e.ip,
                e.horodatage));
            ipDejaSignalees.push_back(e.ip);
        }
    }
    return alertes;
}
```

**À expliquer (30 s) :** Pour chaque échec, on compte les échecs de la même IP dans la fenêtre `[t, t+60[` (fin exclue). Un `std::set` mémorise les IP déjà signalées : une alerte par IP. Complexité O(n²), à comparer avec US-09.

**Diagrammes liés :** etat-force-brute-ip, uml-classes.



<!--PB-->

# G14B · B4 · S2 (ven. 15/01) : Sprint 1 : US-01 à US-04, US-10

| | |
|---|---|
| Stories du binôme (sprint 1) | US-04, US-10 |
| Aujourd'hui | US-04, US-10 |
| Scrum Master du jour | B2 |
| Sa PR est relue par | B1 ; il relit la PR de B3 |

## Sa mission

- **US-04 : Détecter une IP de la liste noire.** Test d'abord, un commit par petite étape. Un événement venant d'une IP de la liste noire : une alerte CRITIQUE par IP. Branche `feature/us-04-liste-noire`.
- **US-10 : vérifier la CI et provoquer un test rouge.** La CI est fournie. Voir les coches Linux et Windows sur la première PR, casser un test sur une branche, lire le journal, corriger.

## Ce que tu dois voir en circulant

- [ ] US-04 : IP vue 3 fois : 1 alerte.
- [ ] US-04 : IP non listée : aucune.
- [ ] US-04 : Liste vide : aucune.
- [ ] US-10 : Une PR affiche les coches Linux et Windows.
- [ ] US-10 : Un test cassé donne une croix rouge, la fusion est déconseillée.
- [ ] CI verte sur la PR ; au moins 2 commentaires utiles dans la relecture

## Questions à poser (une par étudiant, à l'oral)

- Une alerte par ligne ou par IP ? Pourquoi ? *(US-04)*
- Pourquoi un `std::set` plutôt qu'un vecteur ? *(US-04)*
- Que renvoie la règle avec une liste noire vide ? *(US-04)*
- Que signifient les deux coches (Linux, Windows) ? *(US-10)*
- Que fais-tu quand la CI est rouge ? *(US-10)*
- Pourquoi ne pas pousser directement sur `main` ? *(US-10)*

## Erreurs fréquentes

- Une alerte par ligne au lieu d'une par IP. *(US-04)*
- Pousser sur 'main' directement. *(US-10)*
- Ne pas lire le journal d'une exécution en échec. *(US-10)*

## Si le binôme est bloqué

- Phrase à dire : « Bloqué ? Essayez d'abord 15 minutes seuls, puis ouvrez le guide de codage de cette story (étiquette « si bloqué »). Toujours bloqués : levez la main. »
- Regardez ensuite l'historique Git de la branche : qui a commité quoi, et si le code ressemble mot pour mot au guide.

## Si le binôme est en retard

- Le noter au tableau d'avancement ; proposer le **point de reprise** : branche `fourni/` ou le test déjà complété par un autre binôme.
- Les stories bonus (US-09, US-12) sont les premières à sacrifier. Le mercredi d'accompagnement sert au rattrapage.


<!--PB-->

# Corrigé commenté : G14B · B4 · S2

## US-04 : Détecter une IP de la liste noire

**Tests :** ListeNoire.* (3 tests). **Lancer :** `tests_unitaires ListeNoire`.

`src/regles.cpp (detecterListeNoire)`

```cpp
std::vector<Alerte> detecterListeNoire(const std::vector<LogEntry>& entrees,
                                       const std::vector<std::string>& listeNoire) {
    std::vector<Alerte> alertes;
    std::vector<std::string> ipDejaSignalees;

    for (std::size_t i = 0; i < entrees.size(); i++) {
        const LogEntry& e = entrees[i];
        if (contient(listeNoire, e.ip) && !contient(ipDejaSignalees, e.ip)) {
            alertes.push_back(creerAlerte(3, "ListeNoire", e.ip,
                                          "adresse IP de la liste noire : " + e.ip,
                                          e.horodatage));
            ipDejaSignalees.push_back(e.ip);
        }
    }
    return alertes;
}
```

**À expliquer (30 s) :** Un `std::set<std::string>` pour la liste noire et un second pour les IP déjà signalées : une alerte CRITIQUE par IP, même vue 3 fois.

**Diagrammes liés :** etat-pull-request, etat-fichier-git.

## US-10 : Intégration continue

**Tests :** CI verte sur la première PR. **Lancer :** `tests_unitaires CI`.

**À expliquer (30 s) :** La CI (`ci.yml`) compile et teste sur Linux et Windows : deux coches sur la PR. Un test rouge donne une croix ; on lit le journal, on corrige, on repousse.

**Diagrammes liés :** etat-execution-ci.

