# Cahier de séance S5 : les soutenances (ven. 29/01)

**Soutenances individuelles de 10 minutes, en français, sans anglais.** La page personnelle de chaque étudiant est notée ; la page commune du binôme est conservée. Les élèves qui attendent restent dans la salle.

## Déroulé conseillé pour un étudiant (10 min)

| Minute | Étape |
|---|---|
| 0-1 | présentation : story, binôme, rôle |
| 1-5 | démonstration de sa story (programme lancé, un test) et lecture d'un diagramme |
| 5-10 | questions (voir ci-dessous) et décision de conception expliquée |

## Avant le premier passage

- [ ] Feuilles de passage affichées (G23B : 6 étudiants, 60 min ; G14B : 8 étudiants, 80 min, à ajuster)
- [ ] Grilles de soutenance imprimées (1 par étudiant)
- [ ] Poste prêt : `cyberlog`, `serveur`, `client`, `rafale`, dépôt du groupe ouvert
- [ ] Chronomètre
- [ ] Pages personnelles accessibles

## Banque de questions par story

**US-01 : Charger un fichier de logs**

- Que fait `getline` quand le flux est vide ?
- Pourquoi ne compte-t-on pas la ligne vide parmi les rejets ?
- Comment sais-tu que ton test est rouge avant d'écrire le code ?

**US-02 : Ignorer et compter les lignes invalides**

- Pourquoi `stoll` accepte-t-il `123abc`, et comment l'évites-tu ?
- Pourquoi retirer `\r` ? Que se passe-t-il sur un fichier Windows ?
- Combien de champs attend `lireLigne` ?

**US-03 : Détecter la force brute (version simple)**

- Pourquoi 5 échecs en 59 s alertent et en 60 s non ?
- À quoi sert le `std::set` des IP déjà signalées ?
- Le journal est dans le désordre : pourquoi le résultat ne change pas ?
- Quelle est la complexité de ta version ? Que proposerait US-09 ?

**US-04 : Détecter une IP de la liste noire**

- Une alerte par ligne ou par IP ? Pourquoi ?
- Pourquoi un `std::set` plutôt qu'un vecteur ?
- Que renvoie la règle avec une liste noire vide ?

**US-05 : Détecter les connexions hors horaires**

- Pourquoi 20:00 alerte et 19:59:59 non ?
- Pourquoi travailler en UTC ?
- Pourquoi seulement les `LOGIN` réussis ?

**US-06 : Produire un rapport trié par gravité**

- Pourquoi `stable_sort` et pas `sort` ?
- Que veut dire `std::ostream&` pour `ecrireRapport` ? Quel avantage pour les tests ?
- Pourquoi limiter le détail à 20 alertes ?

**US-11 : Détecter une connexion réussie juste après des échecs**

- Qu'est-ce qu'une « rafale » ?
- Pourquoi l'intégration passe-t-elle de 3 à 4 alertes ?
- Pourquoi « moins de 60 s après la fin » de la rafale ?

**US-13 : Observer threads, mutex et sémaphore**

- Prédis le total de 4 threads × 50 000 ajouts sans mutex, puis avec mutex.
- Pourquoi un résultat juste sans mutex ne prouve-t-il rien ?
- Quelle différence entre mutex et sémaphore ?
- Que signale ThreadSanitizer ?

**US-14 : Exploiter un serveur TCP de collecte**

- Quel est le rôle du sémaphore à 4 places ?
- Pourquoi `STATS requetes=80005` (4 × 20 000 + 5) ?
- Que perd `serveur_sans_mutex`, et pourquoi sans erreur visible ?
- Pourquoi tester avec `127.0.0.1` ?

**US-10 : Intégration continue**

- Que signifient les deux coches (Linux, Windows) ?
- Que fais-tu quand la CI est rouge ?
- Pourquoi ne pas pousser directement sur `main` ?

## Questions transversales (cybersécurité, RGPD, Git)

- Pourquoi un journal de connexions est-il une donnée personnelle ? Que dit le RGPD sur la durée de conservation ?
- Pourquoi ne désactive-t-on jamais la vérification TLS ?
- À quoi sert une PR relue ? Que ferais-tu face à un conflit de merge ?
- Que montre la CI que tes tests locaux ne montrent pas ?

## Après la dernière soutenance

- Reporter les notes de la grille ; points de la page commune du binôme à décider.
- Vérifier que tous les dépôts portent le tag `v1.0.0`.

## Donner le corrigé complet (après les soutenances)

À faire **après** les soutenances du 29/01 et après la dernière note : le corrigé complet, avec tout son historique, est publié sur une branche de chaque dépôt de groupe. Depuis le dossier du dépôt corrigé (`cyberlog2027-correction`, branche `main`) :

```bash
git push https://github.com/2027-2CIEL/cyberlog2027-g23b.git main:corrige-complet
git push https://github.com/2027-2CIEL/cyberlog2027-g14b.git main:corrige-complet
```

Vérification : `git ls-remote https://github.com/2027-2CIEL/cyberlog2027-g23b.git corrige-complet` affiche une ligne avec un numéro de commit. Les étudiants le lisent avec :

```bash
git fetch origin
git switch corrige-complet
git log --oneline
git show --stat <numéro du commit de la story>
```

Le dossier de conception et les diagrammes complets du corrigé sont dans cette branche : ne la publier qu'une fois les notes rendues.
