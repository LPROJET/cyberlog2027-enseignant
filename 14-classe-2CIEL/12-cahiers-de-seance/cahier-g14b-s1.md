# Cahier de séance : Groupe G14B · S1 (ven. 8/01)

**Backlog, répartition, conception, Doxygen, premier test.** Backlog estimé, dépôt du groupe prêt, stories réparties par niveau, diagrammes de cadrage, première story commencée.

Scrum Master du jour : **B1**. Dépôt : `2027-2CIEL/cyberlog2027-g14b`.

## Déroulé conseillé (2 h)

| Minute | Étape |
|---|---|
| 0:00 | Accueil, point de séance (5 min, Scrum Master B1 : seul moment où l'on explique la règle) |
| 0:05 | Rattrapage Git / Visual Studio pour ceux qui n'ont pas fini le 5/01 : clone, compiler, `tests_unitaires` (10 min) |
| 0:15 | Backlog : lecture de `exemple.log` et du cahier des charges, estimation des stories avec le Product Owner (15 min) |
| 0:30 | Distribution des stories par binôme, selon le niveau (10 min) |
| 0:40 | Conception : diagrammes de cadrage collectifs (10 min) |
| 0:50 | Pause (10 min) |
| 1:00 | Mini-leçon Doxygen : commenter une fonction (15 min) |
| 1:15 | Premier test « à trous » complété, branche `feature/` (15 min) |
| 1:30 | Tests de la première story (20 min) |
| 1:50 | Bilan, Kanban à jour (10 min) |

## À préparer avant la séance

- [ ] Le modèle `cyberlog2027-etudiant` est marqué *Template repository* et contient toutes les branches `fourni/` et `bonus/`.
- [ ] L'organisation 2027-2CIEL existe, les étudiants ont donné leur identifiant GitHub (questionnaire).
- [ ] Imprimer : tableau d'avancement (1 par groupe), rotation du Scrum Master.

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

**Tout le corrigé du sprint 1** : il n'y a pas de point de reprise avant la séance 3. Donner les stories une à une (commandes ci-dessus), dans l'ordre US-01, US-02, US-03, US-04.



<!--PB-->

# G14B · B1 · S1 (ven. 8/01) : Analyse, backlog, dépôt

| | |
|---|---|
| Stories du binôme (sprint 1) | US-01 |
| Aujourd'hui | US-01 |
| Scrum Master du jour | B1 |
| Sa PR est relue par | B2 ; il relit la PR de B4 |

## Sa mission

- **Créer le dépôt du groupe.** Depuis le modèle cyberlog2027-etudiant dans l'organisation 2027-2CIEL, nom cyberlog2027-g14b ; ajouter les binômes et l'enseignante ; tableau Kanban et issues.
- **Première story : branche et premier test.** Cloner, ouvrir le dossier dans Visual Studio, compiler, lancer tests_unitaires, créer la branche de US-01 et compléter un premier test « à trous ». Branche `feature/us-01-charger-logs`.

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

# Corrigé commenté : G14B · B1 · S1

## Premier test à compléter (US-01)

Fichier `tests/test_journal.cpp`. Premier test du corrigé :

```cpp
TEST(Journal, FluxVide) {
    std::istringstream flux("");
    int rejetees = 99;
    std::vector<LogEntry> entrees = lireFlux(flux, rejetees);
    EXPECT_EQ(0, static_cast<int>(entrees.size()));
    EXPECT_EQ(0, rejetees);
}
```

**À expliquer :** Une boucle `std::getline` lit le flux ligne par ligne ; `lireLigne` décide si la ligne est valide ; les lignes vides sont ignorées sans être comptées ; le nombre de rejets sort par la référence `rejetees`.

**Lancer :** `tests_unitaires Journal` (ou `tests_unitaires` en entier ; 38 tests sont « en attente » au départ : ni verts ni rouges, la CI reste verte).


<!--PB-->

# G14B · B2 · S1 (ven. 8/01) : Analyse, backlog, dépôt

| | |
|---|---|
| Stories du binôme (sprint 1) | US-02 |
| Aujourd'hui | US-02 |
| Scrum Master du jour | B1 |
| Sa PR est relue par | B3 ; il relit la PR de B1 |

## Sa mission

- **Première story : branche et premier test.** Cloner, ouvrir le dossier dans Visual Studio, compiler, lancer tests_unitaires, créer la branche de US-02 et compléter un premier test « à trous ». Branche `feature/us-02-lignes-invalides`.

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

# Corrigé commenté : G14B · B2 · S1

## Premier test à compléter (US-02)

Fichier `tests/test_journal.cpp`. Premier test du corrigé :

```cpp
TEST(Journal, LigneValide) {
    LogEntry e;
    EXPECT_TRUE(lireLigne("1767225600;192.168.1.10;alice;LOGIN;FAIL", e));
    EXPECT_EQ(1767225600LL, e.horodatage);
    EXPECT_EQ("192.168.1.10", e.ip);
    EXPECT_EQ("alice", e.utilisateur);
    EXPECT_EQ("LOGIN", e.evenement);
    EXPECT_EQ("FAIL", e.resultat);
}
```

**À expliquer :** `lireLigne` est stricte : retirer `\r`, découper sur `;` à la main (pas de regex), exactement 5 champs, horodatage entièrement numérique (`estNombre`), événement et résultat connus, IP non vide.

**Lancer :** `tests_unitaires Journal` (ou `tests_unitaires` en entier ; 38 tests sont « en attente » au départ : ni verts ni rouges, la CI reste verte).


<!--PB-->

# G14B · B3 · S1 (ven. 8/01) : Analyse, backlog, dépôt

| | |
|---|---|
| Stories du binôme (sprint 1) | US-03 |
| Aujourd'hui | US-03 |
| Scrum Master du jour | B1 |
| Sa PR est relue par | B4 ; il relit la PR de B2 |

## Sa mission

- **Première story : branche et premier test.** Cloner, ouvrir le dossier dans Visual Studio, compiler, lancer tests_unitaires, créer la branche de US-03 et compléter un premier test « à trous ». Branche `feature/us-03-force-brute`.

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

# Corrigé commenté : G14B · B3 · S1

## Premier test à compléter (US-03)

Fichier `tests/test_forcebrute.cpp`. Premier test du corrigé :

```cpp
TEST(ForceBrute, CinqEchecsEn40Secondes) {
    std::vector<Alerte> a = detecterForceBruteSimple(echecs({0, 10, 20, 30, 40}));
    ASSERT_EQ(1, nb(a));
    EXPECT_EQ(2, a[0].niveau);
    EXPECT_EQ("10.0.0.1", a[0].ip);
    EXPECT_EQ(0LL, a[0].horodatage);
}
```

**À expliquer :** Pour chaque échec, on compte les échecs de la même IP dans la fenêtre `[t, t+60[` (fin exclue). Un `std::set` mémorise les IP déjà signalées : une alerte par IP. Complexité O(n²), à comparer avec US-09.

**Lancer :** `tests_unitaires ForceBrute` (ou `tests_unitaires` en entier ; 38 tests sont « en attente » au départ : ni verts ni rouges, la CI reste verte).


<!--PB-->

# G14B · B4 · S1 (ven. 8/01) : Analyse, backlog, dépôt

| | |
|---|---|
| Stories du binôme (sprint 1) | US-04, US-10 |
| Aujourd'hui | US-04 |
| Scrum Master du jour | B1 |
| Sa PR est relue par | B1 ; il relit la PR de B3 |

## Sa mission

- **Première story : branche et premier test.** Cloner, ouvrir le dossier dans Visual Studio, compiler, lancer tests_unitaires, créer la branche de US-04 et compléter un premier test « à trous ». Branche `feature/us-04-liste-noire`.

## Ce que tu dois voir en circulant

- [ ] US-04 : IP vue 3 fois : 1 alerte.
- [ ] US-04 : IP non listée : aucune.
- [ ] US-04 : Liste vide : aucune.
- [ ] CI verte sur la PR ; au moins 2 commentaires utiles dans la relecture

## Questions à poser (une par étudiant, à l'oral)

- Une alerte par ligne ou par IP ? Pourquoi ? *(US-04)*
- Pourquoi un `std::set` plutôt qu'un vecteur ? *(US-04)*
- Que renvoie la règle avec une liste noire vide ? *(US-04)*

## Erreurs fréquentes

- Une alerte par ligne au lieu d'une par IP. *(US-04)*

## Si le binôme est bloqué

- Phrase à dire : « Bloqué ? Essayez d'abord 15 minutes seuls, puis ouvrez le guide de codage de cette story (étiquette « si bloqué »). Toujours bloqués : levez la main. »
- Regardez ensuite l'historique Git de la branche : qui a commité quoi, et si le code ressemble mot pour mot au guide.

## Si le binôme est en retard

- Le noter au tableau d'avancement ; proposer le **point de reprise** : branche `fourni/` ou le test déjà complété par un autre binôme.
- Les stories bonus (US-09, US-12) sont les premières à sacrifier. Le mercredi d'accompagnement sert au rattrapage.


<!--PB-->

# Corrigé commenté : G14B · B4 · S1

## Premier test à compléter (US-04)

Fichier `tests/test_regles.cpp`. Premier test du corrigé :

```cpp
TEST(ListeNoire, UneAlerteMemeSiVueTroisFois) {
    std::vector<std::string> liste;
    liste.push_back("203.0.113.66");
    std::vector<LogEntry> v;
    for (long long t = 0; t < 3; t++) v.push_back(creer(t, "203.0.113.66", "guest", "FILE_ACCESS", "SUCCESS"));
    std::vector<Alerte> a = detecterListeNoire(v, liste);
    ASSERT_EQ(1, nb(a));
    EXPECT_EQ(3, a[0].niveau);
}
```

**À expliquer :** Un `std::set<std::string>` pour la liste noire et un second pour les IP déjà signalées : une alerte CRITIQUE par IP, même vue 3 fois.

**Lancer :** `tests_unitaires ListeNoire` (ou `tests_unitaires` en entier ; 38 tests sont « en attente » au départ : ni verts ni rouges, la CI reste verte).
