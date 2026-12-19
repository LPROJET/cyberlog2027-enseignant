# Cahier de séance : Groupe G14B · S3 bis (ven. 22/01)

**Sprint 2, milieu : US-13 threads, mutex, sémaphore.** US-13 intégrée, fiche d'expérience remplie (prédire puis observer), ThreadSanitizer lu, diagramme des threads.

Scrum Master du jour : **B3**. Dépôt : `2027-2CIEL/cyberlog2027-g14b`.

## Déroulé conseillé (2 h)

| Minute | Étape |
|---|---|
| 0:00 | Point de séance (10 min, Scrum Master = celui de S3) |
| 0:10 | US-13 : intégrer la branche fournie, `demo_threads`, **prédire puis observer** (fiche d'expérience) |
| 0:50 | ThreadSanitizer : lire la sortie ; avec et sans mutex |
| 1:20 | Les autres binômes : fiche d'expérience, Doxygen, diagramme à jour |
| 1:40 | Fusions, Kanban ; 20 dernières minutes |

## À préparer avant la séance

- [ ] Branche `fourni/US-13-threads-mutex-semaphore` présente dans le dépôt du groupe.
- [ ] Poste avec ThreadSanitizer (Linux ou WSL) ou sortie préparée à montrer : la CI a un job TSAN.
- [ ] Fiche d'expérience (`guide-threads-mutex-semaphore.md`) imprimée.

## Fin de séance (20 dernières minutes)

- [ ] Fusions faites (Squash and merge, CI verte)
- [ ] Kanban à jour (cartes dans *Terminé*)
- [ ] Diagrammes du jour enregistrés
- [ ] Compte rendu du Scrum Master dans `docs/08-retrospectives.md`

## Tableau d'avancement (à remplir en circulant)

| Binôme | Story | Test écrit ? | Code écrit ? | PR ouverte ? | Blocage / aide donnée |
|---|---|---|---|---|---|
| B1 | diagramme + Doxygen |  |  |  |  |
| B2 | diagramme + Doxygen |  |  |  |  |
| B3 | diagramme + Doxygen |  |  |  |  |
| B4 | US-13 |  |  |  |  |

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

**Story fournie** : le corrigé est la branche `fourni/…` du dépôt du groupe, à fusionner dans une branche d'intégration.

*B4 : US-13*

```bash
git fetch origin
git switch -c feature/us-13-integration origin/main
git merge origin/fourni/US-13-threads-mutex-semaphore
git push -u origin feature/us-13-integration
```

**Donner tout le corrigé de la séance au groupe** : le point de reprise `depart-seance-4`, qui contient le projet corrigé à la fin de cette séance. Voir ce qu'il contient, puis le donner sur une branche neuve :

```bash
git fetch origin
git diff --stat origin/main origin/depart-seance-4
git switch -c reprise/seance-4 origin/depart-seance-4
git push -u origin reprise/seance-4
```

Ouvrir ensuite une pull request depuis cette branche, relue par le binôme suivant. S'il y a un conflit : `git merge --abort`, et reprendre seulement les fichiers manquants (mémo 13, cas A à D).



<!--PB-->

# G14B · B1 · S3 bis (ven. 22/01) : Sprint 2, milieu : US-13 threads, mutex, sémaphore

| | |
|---|---|
| Stories du binôme (sprint 2) | US-06 |
| Aujourd'hui | pas de story : diagramme et Doxygen |
| Scrum Master du jour | B3 |
| Sa PR est relue par | B2 ; il relit la PR de B4 |

## Sa mission

- **Terminer le sprint 2 : fiche d'expérience et Doxygen.** Suivre l'expérience de US-13 (demo_threads), terminer la story de S3, documenter en Doxygen, mettre le diagramme du binôme à jour.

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

# Corrigé commenté : G14B · B1 · S3 bis

## Pas de story aujourd'hui : points de contrôle

- Diagrammes liés aux stories du binôme : etat-ligne-journal, uml-sequence, sysml-ibd, etat-user-story (versions complètes dans `docs/diagrammes/`).
- Doxygen : `doxygen Doxyfile` ne doit afficher aucun avertissement.
- Relire la PR du binôme voisin avec la grille de relecture (`guide-git-github.md`).


<!--PB-->

# G14B · B2 · S3 bis (ven. 22/01) : Sprint 2, milieu : US-13 threads, mutex, sémaphore

| | |
|---|---|
| Stories du binôme (sprint 2) | US-05 |
| Aujourd'hui | pas de story : diagramme et Doxygen |
| Scrum Master du jour | B3 |
| Sa PR est relue par | B3 ; il relit la PR de B1 |

## Sa mission

- **Terminer le sprint 2 : fiche d'expérience et Doxygen.** Suivre l'expérience de US-13 (demo_threads), terminer la story de S3, documenter en Doxygen, mettre le diagramme du binôme à jour.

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

# Corrigé commenté : G14B · B2 · S3 bis

## Pas de story aujourd'hui : points de contrôle

- Diagrammes liés aux stories du binôme : etat-ligne-journal, uml-sequence, sysml-etats, uml-activite (versions complètes dans `docs/diagrammes/`).
- Doxygen : `doxygen Doxyfile` ne doit afficher aucun avertissement.
- Relire la PR du binôme voisin avec la grille de relecture (`guide-git-github.md`).


<!--PB-->

# G14B · B3 · S3 bis (ven. 22/01) : Sprint 2, milieu : US-13 threads, mutex, sémaphore

| | |
|---|---|
| Stories du binôme (sprint 2) | US-11 |
| Aujourd'hui | pas de story : diagramme et Doxygen |
| Scrum Master du jour | B3 |
| Sa PR est relue par | B4 ; il relit la PR de B2 |

## Sa mission

- **Terminer le sprint 2 : fiche d'expérience et Doxygen.** Suivre l'expérience de US-13 (demo_threads), terminer la story de S3, documenter en Doxygen, mettre le diagramme du binôme à jour.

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

# Corrigé commenté : G14B · B3 · S3 bis

## Pas de story aujourd'hui : points de contrôle

- Diagrammes liés aux stories du binôme : (diagramme du binôme au choix), etat-force-brute-ip, uml-classes (versions complètes dans `docs/diagrammes/`).
- Doxygen : `doxygen Doxyfile` ne doit afficher aucun avertissement.
- Relire la PR du binôme voisin avec la grille de relecture (`guide-git-github.md`).


<!--PB-->

# G14B · B4 · S3 bis (ven. 22/01) : Sprint 2, milieu : US-13 threads, mutex, sémaphore

| | |
|---|---|
| Stories du binôme (sprint 2) | US-13, US-14 |
| Aujourd'hui | US-13 |
| Scrum Master du jour | B3 |
| Sa PR est relue par | B1 ; il relit la PR de B3 |

## Sa mission

- **US-13 : observer threads, mutex et sémaphore.** Fusionner la branche fournie, lancer demo_threads, prédire puis observer (avec et sans mutex, parking à 2 places), lire ThreadSanitizer, expliquer. Branche `fourni/US-13-threads-mutex-semaphore (à fusionner)`.

## Ce que tu dois voir en circulant

- [ ] US-13 : Même résultat que analyser avec 4 threads.
- [ ] US-13 : 4 threads × 50 000 ajouts = 200 000 avec mutex.
- [ ] US-13 : Jamais plus de 2 threads en même temps avec un sémaphore à 2 places.
- [ ] CI verte sur la PR ; au moins 2 commentaires utiles dans la relecture

## Questions à poser (une par étudiant, à l'oral)

- Prédis le total de 4 threads × 50 000 ajouts sans mutex, puis avec mutex. *(US-13)*
- Pourquoi un résultat juste sans mutex ne prouve-t-il rien ? *(US-13)*
- Quelle différence entre mutex et sémaphore ? *(US-13)*

## Erreurs fréquentes

- Oublier 'join()'. *(US-13)*
- Confondre mutex (un seul) et sémaphore (au plus N). *(US-13)*

## Si le binôme est bloqué

- Phrase à dire : « Bloqué ? Essayez d'abord 15 minutes seuls, puis ouvrez le guide de codage de cette story (étiquette « si bloqué »). Toujours bloqués : levez la main. »
- Regardez ensuite l'historique Git de la branche : qui a commité quoi, et si le code ressemble mot pour mot au guide.

## Si le binôme est en retard

- Le noter au tableau d'avancement ; proposer le **point de reprise** : branche `fourni/` ou le test déjà complété par un autre binôme.
- Les stories bonus (US-09, US-12) sont les premières à sacrifier. Le mercredi d'accompagnement sert au rattrapage.


<!--PB-->

# Corrigé commenté : G14B · B4 · S3 bis

## US-13 : Observer threads, mutex et sémaphore

**Tests :** Parallele.*, Mutex.*, Semaphore.*. **Lancer :** `tests_unitaires Parallele`.

`src/parallele.cpp (fourni)`

```cpp
std::vector<Alerte> analyserEnParallele(const std::vector<LogEntry>& entrees,
                                        const std::vector<std::string>& listeNoire,
                                        int seuil, int fenetre) {
    std::vector<Alerte> forceBrute, listeNoireAlertes, horsHoraires, compromission;

    std::thread t1([&] { forceBrute = detecterForceBrute(entrees, seuil, fenetre); });
    std::thread t2([&] { listeNoireAlertes = detecterListeNoire(entrees, listeNoire); });
    std::thread t3([&] { horsHoraires = detecterHorsHoraires(entrees); });
    std::thread t4([&] { compromission = detecterSuccesApresEchecs(entrees, seuil, fenetre); });

    t1.join();   // on attend la fin de chaque thread AVANT de lire leurs résultats
    t2.join();
    t3.join();
    t4.join();

    std::vector<Alerte> toutes;
    toutes.insert(toutes.end(), forceBrute.begin(), forceBrute.end());
    toutes.insert(toutes.end(), listeNoireAlertes.begin(), listeNoireAlertes.end());
    toutes.insert(toutes.end(), horsHoraires.begin(), horsHoraires.end());
    toutes.insert(toutes.end(), compromission.begin(), compromission.end());
    std::stable_sort(toutes.begin(), toutes.end(), [](const Alerte& a, const Alerte& b) {
        if (a.niveau != b.niveau) return a.niveau > b.niveau;
        return a.horodatage < b.horodatage;
    });
    return toutes;
}
```

`src/compteur.cpp (fourni)`

```cpp
void CompteurProtege::ajouter(int n) {
    std::lock_guard<std::mutex> garde(verrou_);   // verrouille ici, déverrouille à la sortie
    total_ += n;
}

int CompteurProtege::valeur() const {
    std::lock_guard<std::mutex> garde(verrou_);
    return total_;
}
```

**À expliquer (30 s) :** Code fourni. `analyserEnParallele` lance les règles dans des threads (un vecteur par thread, `join` avant la lecture). `CompteurProtege` : le mutex protège le compteur. `Semaphore` : au plus N threads à la fois. Prédire avant d'exécuter ; l'absence d'erreur sans mutex ne prouve rien.

**Diagrammes liés :** thread-data-race, thread-mutex, thread-semaphore.

