# Cahier de séance : Groupe G14B · S4 (mar. 26/01)

**Sprint 2, fin : US-14 serveur, revue R2, conception.** US-14 exploitée (serveur, client, rafale), revue R2 (non notée), Doxygen sans avertissement, dossier de conception complet, recette signée.

Scrum Master du jour : **B4**. Dépôt : `2027-2CIEL/cyberlog2027-g14b`.

## Déroulé conseillé (2 h)

| Minute | Étape |
|---|---|
| 0:00 | Point de séance (10 min) |
| 0:10 | US-14 : serveur, client, `rafale 4 20000` ; `serveur` contre `serveur_sans_mutex` |
| 0:50 | **Revue R2** (non notée) : 5 min par binôme |
| 1:10 | Doxygen sans avertissement ; dossier de conception complet |
| 1:30 | Recette jouée en Release, rétrospective du sprint 2 ; page personnelle commencée |

## À préparer avant la séance

- [ ] Le cours commun du mardi 26/01 (sockets, jeu de rôle « guichet », 1 h) est donné avant la séance.
- [ ] Branche `fourni/US-14-serveur-tcp` présente ; pare-feu Windows : autoriser l'application, tester avec `127.0.0.1`.
- [ ] Imprimer la grille R2 (1 par binôme) et la fiche d'exploitation.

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
| B4 | US-14 |  |  |  |  |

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

*B4 : US-14*

```bash
git fetch origin
git switch -c feature/us-14-integration origin/main
git merge origin/fourni/US-14-serveur-tcp
git push -u origin feature/us-14-integration
```

**Donner tout le corrigé de la séance au groupe** : le point de reprise `depart-seance-5`, qui contient le projet corrigé à la fin de cette séance. Voir ce qu'il contient, puis le donner sur une branche neuve :

```bash
git fetch origin
git diff --stat origin/main origin/depart-seance-5
git switch -c reprise/seance-5 origin/depart-seance-5
git push -u origin reprise/seance-5
```

Ouvrir ensuite une pull request depuis cette branche, relue par le binôme suivant. S'il y a un conflit : `git merge --abort`, et reprendre seulement les fichiers manquants (mémo 13, cas A à D).



<!--PB-->

# G14B · B1 · S4 (mar. 26/01) : Sprint 2, fin : US-14 serveur, revue R2, conception

| | |
|---|---|
| Stories du binôme (sprint 2) | US-06 |
| Aujourd'hui | pas de story : diagramme et Doxygen |
| Scrum Master du jour | B4 |
| Sa PR est relue par | B2 ; il relit la PR de B4 |

## Sa mission

- **Dossier de conception : diagrammes du binôme.** Tous les diagrammes du binôme complétés, texte de description, intégrés à docs/03-conception.md. Branche `docs/b1-conception`.
- **Rejouer CR-01 à CR-05 en Release.** Recette : jouer ces cas du cahier (docs/06-cahier-recette.md), preuves à l'appui ; chaque KO devient une issue, un test, une correction. Branche `fix/<sujet>`.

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

# Corrigé commenté : G14B · B1 · S4

## Pas de story aujourd'hui : points de contrôle

- Diagrammes liés aux stories du binôme : etat-ligne-journal, uml-sequence, sysml-ibd, etat-user-story (versions complètes dans `docs/diagrammes/`).
- Doxygen : `doxygen Doxyfile` ne doit afficher aucun avertissement.
- Relire la PR du binôme voisin avec la grille de relecture (`guide-git-github.md`).


<!--PB-->

# G14B · B2 · S4 (mar. 26/01) : Sprint 2, fin : US-14 serveur, revue R2, conception

| | |
|---|---|
| Stories du binôme (sprint 2) | US-05 |
| Aujourd'hui | pas de story : diagramme et Doxygen |
| Scrum Master du jour | B4 |
| Sa PR est relue par | B3 ; il relit la PR de B1 |

## Sa mission

- **Dossier de conception : diagrammes du binôme.** Tous les diagrammes du binôme complétés, texte de description, intégrés à docs/03-conception.md. Branche `docs/b2-conception`.
- **Rejouer CR-06 à CR-10 en Release.** Recette : jouer ces cas du cahier (docs/06-cahier-recette.md), preuves à l'appui ; chaque KO devient une issue, un test, une correction. Branche `fix/<sujet>`.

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

# Corrigé commenté : G14B · B2 · S4

## Pas de story aujourd'hui : points de contrôle

- Diagrammes liés aux stories du binôme : etat-ligne-journal, uml-sequence, sysml-etats, uml-activite (versions complètes dans `docs/diagrammes/`).
- Doxygen : `doxygen Doxyfile` ne doit afficher aucun avertissement.
- Relire la PR du binôme voisin avec la grille de relecture (`guide-git-github.md`).


<!--PB-->

# G14B · B3 · S4 (mar. 26/01) : Sprint 2, fin : US-14 serveur, revue R2, conception

| | |
|---|---|
| Stories du binôme (sprint 2) | US-11 |
| Aujourd'hui | pas de story : diagramme et Doxygen |
| Scrum Master du jour | B4 |
| Sa PR est relue par | B4 ; il relit la PR de B2 |

## Sa mission

- **Dossier de conception : diagrammes du binôme.** Tous les diagrammes du binôme complétés, texte de description, intégrés à docs/03-conception.md. Branche `docs/b3-conception`.
- **Rejouer CR-11 à CR-15 en Release.** Recette : jouer ces cas du cahier (docs/06-cahier-recette.md), preuves à l'appui ; chaque KO devient une issue, un test, une correction. Branche `fix/<sujet>`.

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

# Corrigé commenté : G14B · B3 · S4

## Pas de story aujourd'hui : points de contrôle

- Diagrammes liés aux stories du binôme : (diagramme du binôme au choix), etat-force-brute-ip, uml-classes (versions complètes dans `docs/diagrammes/`).
- Doxygen : `doxygen Doxyfile` ne doit afficher aucun avertissement.
- Relire la PR du binôme voisin avec la grille de relecture (`guide-git-github.md`).


<!--PB-->

# G14B · B4 · S4 (mar. 26/01) : Sprint 2, fin : US-14 serveur, revue R2, conception

| | |
|---|---|
| Stories du binôme (sprint 2) | US-13, US-14 |
| Aujourd'hui | US-14 |
| Scrum Master du jour | B4 |
| Sa PR est relue par | B1 ; il relit la PR de B3 |

## Sa mission

- **US-14 : exploiter le serveur TCP.** Fusionner la branche fournie, lancer serveur et client, rafale 4 20000 (STATS requetes=80005), comparer serveur et serveur_sans_mutex, expliquer sémaphore (4 places) et mutex. Branche `fourni/US-14-serveur-tcp (à fusionner)`.
- **Rejouer CR-16 à CR-21 en Release.** Recette : jouer ces cas du cahier (docs/06-cahier-recette.md), preuves à l'appui ; chaque KO devient une issue, un test, une correction. Branche `fix/<sujet>`.

## Ce que tu dois voir en circulant

- [ ] US-14 : PING → PONG ; LOG valide → OK, invalide → REJET ; STATS ; QUIT → BYE.
- [ ] US-14 : rafale 4 20000 : STATS requetes=80005.
- [ ] US-14 : Avec serveur_sans_mutex : un total inférieur (varie).
- [ ] CI verte sur la PR ; au moins 2 commentaires utiles dans la relecture

## Questions à poser (une par étudiant, à l'oral)

- Quel est le rôle du sémaphore à 4 places ? *(US-14)*
- Pourquoi `STATS requetes=80005` (4 × 20 000 + 5) ? *(US-14)*
- Que perd `serveur_sans_mutex`, et pourquoi sans erreur visible ? *(US-14)*

## Erreurs fréquentes

- Port 5000 déjà utilisé. *(US-14)*
- Croire que « sans mutex » plante : il perd des requêtes sans erreur visible. *(US-14)*

## Si le binôme est bloqué

- Phrase à dire : « Bloqué ? Essayez d'abord 15 minutes seuls, puis ouvrez le guide de codage de cette story (étiquette « si bloqué »). Toujours bloqués : levez la main. »
- Regardez ensuite l'historique Git de la branche : qui a commité quoi, et si le code ressemble mot pour mot au guide.

## Si le binôme est en retard

- Le noter au tableau d'avancement ; proposer le **point de reprise** : branche `fourni/` ou le test déjà complété par un autre binôme.
- Les stories bonus (US-09, US-12) sont les premières à sacrifier. Le mercredi d'accompagnement sert au rattrapage.


<!--PB-->

# Corrigé commenté : G14B · B4 · S4

## US-14 : Exploiter un serveur TCP de collecte

**Tests :** Protocole.* ; en réel : rafale 4 20000. **Lancer :** `tests_unitaires Protocole`.

`app/serveur.cpp (servirClient, fourni)`

```cpp
static void servirClient(socket_t client, int id, Semaphore& places) {
    const std::string nom = "client " + std::to_string(id);
    afficher(nom + " en attente d'une place");
    places.acquerir();                       // attend qu'une place soit libre
    afficher(nom + " servi");

    envoyer_ligne(client, "CYBERLOG pret");
    std::string ligne;
    bool fin = false;
    while (!fin && lireLigneReseau(client, ligne)) {
        envoyer_ligne(client, repondre(ligne, fin, requetes));
    }
    fermer(client);

    places.liberer();                        // rend la place
    afficher(nom + " parti");
}

/// Point d'entrée : accepte les clients et lance un thread par client.
```

**À expliquer (30 s) :** Code fourni. Un thread par client ; le sémaphore limite à 4 clients à la fois ; le compteur de requêtes est protégé par un mutex. Avec `serveur_sans_mutex`, des requêtes se perdent sans erreur visible (≈ 79 967 au lieu de 80 005).

**Diagrammes liés :** uml-sequence-serveur, uml-deploiement-reseau, etat-connexion-client.

