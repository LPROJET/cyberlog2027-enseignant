# Répétition à blanc : se mettre à la place d'un étudiant (avant le 5 janvier)

*Document enseignant · complète la checklist de préparation · environ 1 h 30, de préférence le lundi 4 janvier ou le matin du 5.*

Le but : vérifier **du point de vue d'un étudiant** que tout ce qui est promis dans les guides fonctionne vraiment : dépôt, droits, CI, pull request. Une erreur trouvée ici évite de bloquer sept binômes en séance 1.

## 0. Préparer un compte de test

- [ ] Un second compte GitHub (le tien sous un autre e-mail, ou un compte prêté), **membre simple** de l'organisation 2027-2CIEL, sans droit d'administration. C'est lui qui fait la répétition.
- Résultat attendu : ce compte voit l'organisation mais ne peut pas modifier ses réglages.

## 1. Droits de l'organisation (5 min)

- [ ] *Organization settings → Member privileges* : les membres peuvent créer des dépôts **à partir d'un modèle** ou, à défaut, tu crées toi-même les deux dépôts de groupe (étape 3 de la checklist).
- [ ] *Actions → General* : les GitHub Actions sont autorisées pour les dépôts de l'organisation.
- Si une case n'existe pas ou porte un autre nom sur ton interface, note le nom réel : le guide Git des étudiants cite des intitulés à adapter.

## 2. Le dépôt de groupe vu par un étudiant (15 min)

Avec le compte de test :

- [ ] Ouvrir `cyberlog2027-g23b` : il est accessible (sinon : l'invitation *Collaborators* n'est pas partie).
- [ ] Vérifier la présence des branches `fourni/…`, `bonus/…` et `depart-seance-…` (liste *Branches*). Absentes : le `git push g23b --all` n'a pas été fait ; le refaire (jamais `--force`, jamais `--tags`).
- [ ] Cloner en console : `git clone https://github.com/2027-2CIEL/cyberlog2027-g23b.git`.

## 3. Compiler et tester (15 min)

- [ ] Sur un poste Windows avec Visual Studio : ouvrir le dossier, compiler en Release, lancer `tests_unitaires`.
- [ ] Résultat attendu : `79 tests, 0 en echec`. **Cette étape n'a jamais été exécutée sous Windows pendant la préparation** (voir le rapport de cohérence, limites) : c'est la plus importante de la répétition.
- [ ] Lancer `verifier-poste.ps1` (guide `guide-poste-pret`) et vérifier ses messages. Le script PowerShell n'a pas été exécuté pendant la préparation non plus.

## 4. Une pull request complète (30 min)

- [ ] Créer `feature/us-00-essai`, modifier un commentaire dans `src/journal.h`, commiter `docs: essai (US-00)`, pousser.
- [ ] Ouvrir la PR : le **modèle de PR** s'affiche-t-il ?
- [ ] La CI démarre-t-elle ? Deux coches (Ubuntu, Windows) ? Combien de minutes ?
- [ ] Casser volontairement un test, pousser : croix rouge, journal lisible (exercice CI-7 du guide de l'intégration continue).
- [ ] Corriger, pousser : retour au vert tout seul.
- [ ] La **protection de `main`** (1 approbation + les deux vérifications) empêche-t-elle de fusionner sans relecture ? Les deux noms de vérification apparaissent-ils dans la liste ?
- [ ] *Squash and merge* est proposé ; *Delete branch* aussi. Sinon : *Settings → General → Pull Requests* (autoriser le squash, supprimer automatiquement les branches fusionnées).

## 5. Nettoyer

- [ ] Supprimer la branche d'essai et fermer la PR ; ne pas laisser de commit d'essai sur `main`. Si la fusion a été faite, recréer le dépôt de groupe à partir du modèle (5 minutes) plutôt que de réécrire l'historique.
- [ ] Retirer le compte de test des collaborateurs.

## Ce que cette répétition ne remplace pas

Elle ne teste ni Doxygen ni GitHub Pages ni l'import dans TimePerformance : ces trois points restent à valider lors de la première utilisation réelle (voir le rapport de cohérence).
