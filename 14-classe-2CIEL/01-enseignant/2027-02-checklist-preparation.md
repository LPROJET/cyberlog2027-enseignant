# Checklist de préparation avant le 5 janvier 2027

*Document enseignant · lot 1 · à faire dans l'ordre, de préférence entre le 21 décembre et le 4 janvier. Cocher chaque case quand le résultat attendu est constaté.*

Les étapes 1 à 5 se font **chez toi, sur ton poste** ; les étapes 6 à 10 se font **dans la salle**, idéalement le lundi 4 janvier ou le matin du 5.

## 1. Archiver 2026 (15 min)

- [ ] Faire la partie A de la section 4 du récapitulatif dans les quatre anciens dépôts : étiquette `v2026`, renommage en `-2026`, archivage.
- Résultat attendu : `git tag` affiche `v2026` ; les dépôts apparaissent « Archived » sous leur nom en `-2026`.
- Si ça échoue : `git status` doit être propre ; sinon, ne continue pas.

## 2. Vérifier ton identité Git (5 min)

- [ ] Ouvrir un terminal et taper `git config user.name`.
- Résultat attendu : `lanaflon`.
- Si ce n'est pas le cas : `git config --global user.name "lanaflon"`.

## 3. Publier les dépôts 2027, puis créer ceux des groupes (45 min)

- [ ] Publier `cyberlog2027-correction` (privé) et `cyberlog2027-etudiant` avec les zips (partie B de la section 4 du récapitulatif). Cocher *Template repository* sur le dépôt étudiant.
- [ ] Sur GitHub, dans `LPROJET`, créer `cyberlog2027-g23b` et `cyberlog2027-g14b` **vides**, puis y pousser les branches du dépôt `cyberlog2027-etudiant` : `git push g23b --all` et `git push g14b --all` (sans `--tags`, sans `--force`) ; les branches `fourni/` et `bonus/` sont nécessaires.
- [ ] Vérifier que `.github/workflows/ci.yml` et `release.yml` sont présents dans les dépôts de groupe.
- Résultat attendu : les deux dépôts contiennent `CMakeLists.txt`, le dossier `tests`, le dossier `docs` et les 5 branches `fourni/` et `bonus/`.
- Pourquoi c'est toi qui les crées : c'est une étape où une erreur bloque tous les étudiants ; mieux vaut qu'elle soit faite une seule fois, par toi, avant.

## 4. Vérifier la CI (20 min)

- [ ] Ouvrir l'onglet **Actions** du dépôt `cyberlog2027-g23b`.
- [ ] Lancer le workflow `ci.yml` manuellement s'il n'a pas démarré (**Run workflow**), ou pousser un petit commit.
- Résultat attendu : la compilation Linux et Windows est verte. **Les tests sont rouges : c'est voulu** (38 tests « à trous » ou code à écrire). Si la CI affiche une erreur de compilation, c'est un vrai problème.
- Le job *Documentation* (Doxygen) n'a jamais été exécuté avant : s'il affiche des avertissements, note-les, ils ne bloquent rien.
- Si l'une est rouge : copie le message d'erreur et envoie-le moi ; je ne peux pas deviner la cause sans le journal.
- À savoir : la tâche Windows (MSVC) et le code réseau n'ont jamais été exécutés sous Windows. Si elle est rouge, ce n'est pas forcément ta faute : copie le message.

## 5. Inviter les collaborateurs (10 min, mardi pendant la pause)

- [ ] Préparer la liste des identifiants GitHub (questionnaire de mardi).
- [ ] Ajouter chaque étudiant dans l'organisation, puis donner l'accès au dépôt de son groupe (*Settings → Collaborators* du dépôt).
- Résultat attendu : chaque étudiant reçoit un mail d'invitation.

## 6. Répétition à blanc dans la salle (45 min, avec le poste le plus ancien)

L'objectif est de trouver les problèmes avant les étudiants. Ouvre ce document et suis exactement le jour 1 du guide pas à pas.

- [ ] Ouvrir Visual Studio 2022.
- [ ] Cloner en console : `cd C:\projets` puis `git clone https://github.com/2027-2CIEL/cyberlog2027-g23b.git`, puis *Fichier → Ouvrir → Dossier…* dans Visual Studio.
- [ ] Choisir *x64-Release*, puis *Générer → Tout générer*.
- Résultat attendu : compilation sans erreur.
- [ ] Dans le terminal : `out\build\x64-Release\tests_unitaires.exe Demo`.
- Résultat attendu : quatre tests `[  OK  ]` et la ligne `4 tests, 0 en echec`.
- [ ] Créer une branche, un fichier, un commit, un `git push`, une Pull Request.
- Résultat attendu : deux contrôles de CI apparaissent sur la Pull Request.

| Si | Alors |
|---|---|
| Visual Studio manque du composant CMake | Demander à l'administrateur de l'école d'installer *Outils CMake C++ pour Windows* **avant** le 5/01. |
| L'accès à GitHub est bloqué | Contacter l'administrateur réseau le jour même. Plan B : la séance se déroule en clonant depuis une clé USB. |
| Les droits administrateur manquent | Idem : à demander avant. |

## 7. Prendre les captures d'écran (30 min, pendant la répétition)

Je ne peux pas produire de captures de Visual Studio. Prends-les toi-même, avec l'outil Capture d'écran de Windows (`Win+Maj+S`), dans un dossier `captures`. Nomme-les : `01-cloner.png`, `02-sortie-cmake.png`, `03-liste-demarrage.png`, `04-tests-ok.png`, `05-terminal-git.png`, `06-pull-request.png`. Je les intégrerai ensuite aux fiches des étudiants si tu me les envoies.

- [ ] Six captures prises.

## 8. Imprimer les documents (20 min)

- [ ] Questionnaire de présentation : un par étudiant (annexe A du guide pas à pas), soit 14 exemplaires et 2 de secours.
- [ ] Feuille de rotation du Scrum Master : un exemplaire par groupe.
- [ ] Tableau d'avancement par binôme : un exemplaire par groupe.
- [ ] Grille de revue R1 : un exemplaire par binôme à passer le 15/01, soit 4 par groupe maximum.
- [ ] Grille de rétrospective : un exemplaire par groupe.

## 9. Préparer ta salle (10 min, le 5/01)

- [ ] Écrire au tableau : le plan de la séance, les adresses des dépôts.
- [ ] Avoir ton poste prêt, avec le guide pas à pas ouvert.

## 10. Dernières vérifications (la veille)

- [ ] Les deux dépôts de groupes `cyberlog2027-g23b` et `-g14b` existent, avec leurs branches `fourni/` et `bonus/`.
- [ ] Le modèle `cyberlog2027-etudiant` est marqué *Template repository*.
- [ ] Les impressions sont prêtes.
- [ ] Les étudiants ont reçu le guide Git (à lire avant le 5/01) ; le guide Doxygen sert à la mini-leçon de 15 min du 8/01.
- [ ] Tu sais où est la liste des identifiants GitHub des étudiants.

## Si tu es en retard sur cette checklist

| Étape | Peut être faite plus tard | Impact |
|---|---|---|
| 1 | Oui, avant toute modification du code | Aucun tant que les anciens dépôts ne sont pas écrasés |
| 3 | Non | Les étudiants ne peuvent pas cloner |
| 4 | Oui, avant vendredi | La CI sert à partir du 8/01 |
| 7 | Oui | Les fiches seront moins illustrées |
| 8 | Partiellement | Le questionnaire peut être recopié au tableau |
