# Cahier de séance : Groupe G14B · S3 (mar. 19/01)

**Sprint 2, début : US-05, US-06, US-11.** US-05 et US-06 codées et fusionnées, US-11 intégrée et expliquée (4 alertes dans l'intégration).

Scrum Master du jour : **B3**. Dépôt : `2027-2CIEL/cyberlog2027-g14b`.

## Déroulé conseillé (2 h)

| Minute | Étape |
|---|---|
| 0:00 | Point de séance (10 min) ; rappel du cours commun d'1 h sur threads, mutex, sémaphore |
| 0:10 | US-05, US-06 codées ; US-11 intégrée et expliquée ; les autres binômes : diagramme + Doxygen |
| 1:20 | Relecture croisée, fusions |
| 1:40 | Intégration : 4 alertes dans `Integration.FichierExemple` ; 20 dernières minutes |

## À préparer avant la séance

- [ ] Le cours commun du mardi 19/01 (threads, mutex, sémaphore, 1 h) est donné avant la séance.
- [ ] Branche `fourni/US-11-succes-apres-echecs` présente dans le dépôt du groupe.
- [ ] Imprimer le tableau d'avancement.

## Fin de séance (20 dernières minutes)

- [ ] Fusions faites (Squash and merge, CI verte)
- [ ] Kanban à jour (cartes dans *Terminé*)
- [ ] Diagrammes du jour enregistrés
- [ ] Compte rendu du Scrum Master dans `docs/08-retrospectives.md`

## Tableau d'avancement (à remplir en circulant)

| Binôme | Story | Test écrit ? | Code écrit ? | PR ouverte ? | Blocage / aide donnée |
|---|---|---|---|---|---|
| B1 | US-06 |  |  |  |  |
| B2 | US-05 |  |  |  |  |
| B3 | US-11 |  |  |  |  |
| B4 | diagramme + Doxygen |  |  |  |  |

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

*B1 : US-06*

```bash
git log --oneline -1 "correction/main^{/US-06}"
git switch -c reprise/us-06 origin/main
git restore --source "correction/main^{/US-06}" -- app/main.cpp src/analyse.cpp src/rapport.cpp src/rapport.h tests/test_integration.cpp tests/test_rapport.cpp tests/test_regles.cpp
git add app/main.cpp src/analyse.cpp src/rapport.cpp src/rapport.h tests/test_integration.cpp tests/test_rapport.cpp tests/test_regles.cpp
git commit -m "feat: assembler les règles, trier les alertes et écrire le rapport (US-06)"
git push -u origin reprise/us-06
```

*B2 : US-05*

```bash
git log --oneline -1 "correction/main^{/US-05}"
git switch -c reprise/us-05 origin/main
git restore --source "correction/main^{/US-05}" -- src/regles.cpp tests/test_regles.cpp
git add src/regles.cpp tests/test_regles.cpp
git commit -m "feat: détecter les connexions hors horaires (US-05)"
git push -u origin reprise/us-05
```

Si le binôme a déjà modifié l'un de ces fichiers, comparer d'abord : `git diff origin/<sa-branche> "correction/main^{/US-xx}" -- <fichier>`. Pour US-06, le commit du corrigé contient aussi US-07 et US-08 : le dire au binôme.

**Story fournie** : le corrigé est la branche `fourni/…` du dépôt du groupe, à fusionner dans une branche d'intégration.

*B3 : US-11*

```bash
git fetch origin
git switch -c feature/us-11-integration origin/main
git merge origin/fourni/US-11-succes-apres-echecs
git push -u origin feature/us-11-integration
```

**Donner tout le corrigé de la séance au groupe** : le point de reprise `depart-seance-3bis`, qui contient le projet corrigé à la fin de cette séance. Voir ce qu'il contient, puis le donner sur une branche neuve :

```bash
git fetch origin
git diff --stat origin/main origin/depart-seance-3bis
git switch -c reprise/seance-3bis origin/depart-seance-3bis
git push -u origin reprise/seance-3bis
```

Ouvrir ensuite une pull request depuis cette branche, relue par le binôme suivant. S'il y a un conflit : `git merge --abort`, et reprendre seulement les fichiers manquants (mémo 13, cas A à D).



<!--PB-->

# G14B · B1 · S3 (mar. 19/01) : Sprint 2, début : US-05, US-06, US-11

| | |
|---|---|
| Stories du binôme (sprint 2) | US-06 |
| Aujourd'hui | US-06 |
| Scrum Master du jour | B3 |
| Sa PR est relue par | B2 ; il relit la PR de B4 |

## Sa mission

- **US-06 : Produire un rapport trié par gravité.** Test d'abord. Assembler les règles, trier les alertes (niveau décroissant, puis date), écrire le rapport (20 alertes détaillées au plus). Branche `feature/us-06-rapport`.

## Ce que tu dois voir en circulant

- [ ] US-06 : CRITIQUE, puis ELEVEE, puis MOYENNE.
- [ ] US-06 : À niveau égal : par date croissante.
- [ ] US-06 : Compteurs Alertes : N (Critique=..., Elevee=..., Moyenne=...).
- [ ] US-06 : Au-delà de 20 : ... (N alertes supplementaires).
- [ ] CI verte sur la PR ; au moins 2 commentaires utiles dans la relecture

## Questions à poser (une par étudiant, à l'oral)

- Pourquoi `stable_sort` et pas `sort` ? *(US-06)*
- Que veut dire `std::ostream&` pour `ecrireRapport` ? Quel avantage pour les tests ? *(US-06)*
- Pourquoi limiter le détail à 20 alertes ? *(US-06)*

## Erreurs fréquentes

- Tri croissant au lieu de décroissant. *(US-06)*
- Oublier la limite de 20. *(US-06)*

## Si le binôme est bloqué

- Phrase à dire : « Bloqué ? Essayez d'abord 15 minutes seuls, puis ouvrez le guide de codage de cette story (étiquette « si bloqué »). Toujours bloqués : levez la main. »
- Regardez ensuite l'historique Git de la branche : qui a commité quoi, et si le code ressemble mot pour mot au guide.

## Si le binôme est en retard

- Le noter au tableau d'avancement ; proposer le **point de reprise** : branche `fourni/` ou le test déjà complété par un autre binôme.
- Les stories bonus (US-09, US-12) sont les premières à sacrifier. Le mercredi d'accompagnement sert au rattrapage.


<!--PB-->

# Corrigé commenté : G14B · B1 · S3

## US-06 : Produire un rapport trié par gravité

**Tests :** Analyser.*, Rapport.*, Integration.*. **Lancer :** `tests_unitaires Analyser`.

`src/analyse.cpp`

```cpp
static bool placerAvant(const Alerte& a, const Alerte& b) {
    if (a.niveau != b.niveau) return a.niveau > b.niveau;   // les plus graves d'abord
    return a.horodatage < b.horodatage;                     // puis les plus anciennes
}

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

`src/rapport.cpp`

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

**À expliquer (30 s) :** `analyser` assemble les règles ; `std::stable_sort` avec `placerAvant` (niveau décroissant, puis date) ; `ecrireRapport` écrit dans un `std::ostream&` : 20 alertes détaillées au plus, puis « N alertes supplémentaires ».

**Diagrammes liés :** sysml-ibd, etat-user-story.



<!--PB-->

# G14B · B2 · S3 (mar. 19/01) : Sprint 2, début : US-05, US-06, US-11

| | |
|---|---|
| Stories du binôme (sprint 2) | US-05 |
| Aujourd'hui | US-05 |
| Scrum Master du jour | B3 |
| Sa PR est relue par | B3 ; il relit la PR de B1 |

## Sa mission

- **US-05 : Détecter les connexions hors horaires.** Test d'abord. Un LOGIN réussi dont l'heure UTC est < 7 ou >= 20 : une alerte MOYENNE par connexion. Branche `feature/us-05-hors-horaires`.

## Ce que tu dois voir en circulant

- [ ] US-05 : 03:00 : alerte.
- [ ] US-05 : 07:00 et 08:00 : non.
- [ ] US-05 : 19:59:59 : non ; 20:00 : oui.
- [ ] US-05 : Un échec ou un LOGOUT : non.
- [ ] CI verte sur la PR ; au moins 2 commentaires utiles dans la relecture

## Questions à poser (une par étudiant, à l'oral)

- Pourquoi 20:00 alerte et 19:59:59 non ? *(US-05)*
- Pourquoi travailler en UTC ? *(US-05)*
- Pourquoi seulement les `LOGIN` réussis ? *(US-05)*

## Erreurs fréquentes

- '<= 7' au lieu de '< 7'. *(US-05)*
- Compter les échecs. *(US-05)*

## Si le binôme est bloqué

- Phrase à dire : « Bloqué ? Essayez d'abord 15 minutes seuls, puis ouvrez le guide de codage de cette story (étiquette « si bloqué »). Toujours bloqués : levez la main. »
- Regardez ensuite l'historique Git de la branche : qui a commité quoi, et si le code ressemble mot pour mot au guide.

## Si le binôme est en retard

- Le noter au tableau d'avancement ; proposer le **point de reprise** : branche `fourni/` ou le test déjà complété par un autre binôme.
- Les stories bonus (US-09, US-12) sont les premières à sacrifier. Le mercredi d'accompagnement sert au rattrapage.


<!--PB-->

# Corrigé commenté : G14B · B2 · S3

## US-05 : Détecter les connexions hors horaires

**Tests :** HorsHoraires.* (7 tests). **Lancer :** `tests_unitaires HorsHoraires`.

`src/regles.cpp (detecterHorsHoraires)`

```cpp
std::vector<Alerte> detecterHorsHoraires(const std::vector<LogEntry>& entrees,
                                         int heureDebut, int heureFin) {
    std::vector<Alerte> alertes;
    for (std::size_t i = 0; i < entrees.size(); i++) {
        const LogEntry& e = entrees[i];
        if (e.evenement == "LOGIN" && e.resultat == "SUCCESS") {
            int heure = heureUtc(e.horodatage);
            if (heure < heureDebut || heure >= heureFin) {
                alertes.push_back(creerAlerte(
                    1, "HorsHoraires", e.ip,
                    "connexion de " + e.utilisateur + " a " + std::to_string(heure) +
                        " h UTC (hors horaires)",
                    e.horodatage));
            }
        }
    }
    return alertes;
}
```

**À expliquer (30 s) :** `heureUtc(t) = (t % 86400) / 3600`. Seul un `LOGIN` réussi compte. Alerte si `heure < 7` ou `heure >= 20` : 19:59:59 passe, 20:00 alerte.

**Diagrammes liés :** sysml-etats, uml-activite.



<!--PB-->

# G14B · B3 · S3 (mar. 19/01) : Sprint 2, début : US-05, US-06, US-11

| | |
|---|---|
| Stories du binôme (sprint 2) | US-11 |
| Aujourd'hui | US-11 |
| Scrum Master du jour | B3 |
| Sa PR est relue par | B4 ; il relit la PR de B2 |

## Sa mission

- **US-11 : intégrer et expliquer.** Fusionner la branche fournie, ajouter l'appel dans analyser, passer Integration.FichierExemple de 3 à 4 alertes, expliquer « rafale » et fenêtre. Branche `fourni/US-11-succes-apres-echecs (à fusionner)`.

## Ce que tu dois voir en circulant

- [ ] US-11 : Un succès de la même IP moins de 60 s après la 5e échec : alerte CRITIQUE.
- [ ] US-11 : Un succès plus tard, d'une autre IP, ou après 4 échecs : aucune alerte.
- [ ] US-11 : Une alerte par IP.
- [ ] CI verte sur la PR ; au moins 2 commentaires utiles dans la relecture

## Questions à poser (une par étudiant, à l'oral)

- Qu'est-ce qu'une « rafale » ? *(US-11)*
- Pourquoi l'intégration passe-t-elle de 3 à 4 alertes ? *(US-11)*
- Pourquoi « moins de 60 s après la fin » de la rafale ? *(US-11)*

## Erreurs fréquentes

- Oublier de mettre à jour 'Integration.FichierExemple' (3 → 4). *(US-11)*
- Confondre « juste après » (< 60 s après la fin de la rafale) et « dans la fenêtre ». *(US-11)*

## Si le binôme est bloqué

- Phrase à dire : « Bloqué ? Essayez d'abord 15 minutes seuls, puis ouvrez le guide de codage de cette story (étiquette « si bloqué »). Toujours bloqués : levez la main. »
- Regardez ensuite l'historique Git de la branche : qui a commité quoi, et si le code ressemble mot pour mot au guide.

## Si le binôme est en retard

- Le noter au tableau d'avancement ; proposer le **point de reprise** : branche `fourni/` ou le test déjà complété par un autre binôme.
- Les stories bonus (US-09, US-12) sont les premières à sacrifier. Le mercredi d'accompagnement sert au rattrapage.


<!--PB-->

# Corrigé commenté : G14B · B3 · S3

## US-11 : Détecter une connexion réussie juste après des échecs

**Tests :** Compromission.*, Integration.FichierExemple (3 alertes deviennent 4). **Lancer :** `tests_unitaires Compromission`.

`src/compromission.cpp (fourni)`

```cpp
std::vector<Alerte> detecterSuccesApresEchecs(const std::vector<LogEntry>& entrees,
                                              int seuil, int fenetre) {
    // 1. Regrouper les horodatages des échecs par adresse IP
    std::map<std::string, std::vector<long long> > echecsParIp;
    for (std::size_t i = 0; i < entrees.size(); i++) {
        if (estEchec(entrees[i])) {
            echecsParIp[entrees[i].ip].push_back(entrees[i].horodatage);
        }
    }

    const std::size_t k = (seuil < 1) ? 1 : static_cast<std::size_t>(seuil);
    std::vector<Alerte> alertes;

    std::map<std::string, std::vector<long long> >::iterator it;
    for (it = echecsParIp.begin(); it != echecsParIp.end(); ++it) {
        const std::string& ip = it->first;
        std::vector<long long>& heures = it->second;
        std::sort(heures.begin(), heures.end());

        // 2. Trouver la fin de la première force brute : le k-ième échec d'une série
        //    répartie sur moins de "fenetre" secondes.
        long long finForceBrute = -1;
        for (std::size_t debut = 0; debut + k <= heures.size(); debut++) {
            if (heures[debut + k - 1] - heures[debut] < fenetre) {
                finForceBrute = heures[debut + k - 1];
                break;
            }
        }
        if (finForceBrute < 0) continue;      // pas de force brute pour cette IP

        // 3. Chercher un LOGIN réussi de la même IP, moins de "fenetre" secondes après
        for (std::size_t i = 0; i < entrees.size(); i++) {
            const LogEntry& e = entrees[i];
            if (e.ip == ip && e.evenement == "LOGIN" && e.resultat == "SUCCESS" &&
                e.horodatage >= finForceBrute && e.horodatage < finForceBrute + fenetre) {
                alertes.push_back(creerAlerte(
                    3, "SuccesApresEchecs", ip,
                    "connexion reussie de " + e.utilisateur + " depuis " + ip +
                        " juste apres " + std::to_string(k) + " echecs (compte compromis ?)",
                    e.horodatage));
                break;                        // une seule alerte par IP
            }
        }
    }
    return alertes;
}
```

**À expliquer (30 s) :** Code fourni. Une « rafale » = au moins 5 échecs d'une IP dans 60 s ; un succès moins de 60 s après la fin de la rafale donne une alerte CRITIQUE. À faire : appeler la règle dans `analyser`, passer le test d'intégration de 3 à 4 alertes.

**Diagrammes liés :** (diagramme du binôme au choix).



<!--PB-->

# G14B · B4 · S3 (mar. 19/01) : Sprint 2, début : US-05, US-06, US-11

| | |
|---|---|
| Stories du binôme (sprint 2) | US-13, US-14 |
| Aujourd'hui | pas de story : diagramme et Doxygen |
| Scrum Master du jour | B3 |
| Sa PR est relue par | B1 ; il relit la PR de B3 |

## Sa mission

- **Diagramme du binôme et Doxygen.** Compléter un diagramme lié à une story du sprint 1 et commenter en Doxygen le code public du binôme. Branche `docs/b4-s3`.

## Ce que tu dois voir en circulant

- [ ] Un diagramme complété (au moins 1) avec son texte de description
- [ ] Doxygen : aucun avertissement sur les fichiers du binôme
- [ ] CI verte sur la PR ; au moins 2 commentaires utiles dans la relecture

## Questions à poser (une par étudiant, à l'oral)

- Quel diagramme as-tu complété, et que représente-t-il dans CyberLog ?
- Que fait le commentaire Doxygen que tu as écrit ?

## Erreurs fréquentes

- Diagramme sans lien avec le code ; commentaire Doxygen qui répète le nom de la fonction.

## Si le binôme est bloqué

- Phrase à dire : « Bloqué ? Essayez d'abord 15 minutes seuls, puis ouvrez le guide de codage de cette story (étiquette « si bloqué »). Toujours bloqués : levez la main. »
- Regardez ensuite l'historique Git de la branche : qui a commité quoi, et si le code ressemble mot pour mot au guide.

## Si le binôme est en retard

- Le noter au tableau d'avancement ; proposer le **point de reprise** : branche `fourni/` ou le test déjà complété par un autre binôme.
- Les stories bonus (US-09, US-12) sont les premières à sacrifier. Le mercredi d'accompagnement sert au rattrapage.


<!--PB-->

# Corrigé commenté : G14B · B4 · S3

## Pas de story aujourd'hui : points de contrôle

- Diagrammes liés aux stories du binôme : etat-execution-ci, etat-pull-request, etat-fichier-git, thread-data-race, thread-mutex, thread-semaphore, uml-sequence-serveur, uml-deploiement-reseau, etat-connexion-client (versions complètes dans `docs/diagrammes/`).
- Doxygen : `doxygen Doxyfile` ne doit afficher aucun avertissement.
- Relire la PR du binôme voisin avec la grille de relecture (`guide-git-github.md`).
