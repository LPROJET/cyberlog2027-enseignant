# Mémo : le wiki GitHub du mini-projet Cyber

*Document enseignant · deux dossiers de pages sont prêts : `wiki-ressources` (pour les étudiants) et `wiki-enseignant` (pour vous). Les commandes Git ont été essayées sur un dépôt local ; **rien n'a été essayé sur GitHub** : les étapes dans le navigateur viennent de mes connaissances de GitHub et sont à vérifier à l'écran.*

## 1. Ce qu'est un wiki GitHub

Chaque dépôt peut avoir un wiki : des pages en Markdown, avec un menu latéral. Le wiki est **un dépôt Git à part**, dont l'adresse se termine par `.wiki.git`. On le modifie donc de deux façons : dans le navigateur, ou avec Git (clone, modification, commit, push), comme le reste du projet.

| Dépôt | Adresse du wiki |
|---|---|
| ressources (public) | `https://github.com/LPROJET/cyberlog2027-ressources.wiki.git` |
| enseignant (privé) | `https://github.com/LPROJET/cyberlog2027-enseignant.wiki.git` |

## 2. Règle de sécurité : qui voit quoi

- **Le wiki d'un dépôt public est public.** Dans `cyberlog2027-ressources`, on ne publie que le dossier `wiki-ressources`.
- Le dossier `wiki-enseignant` contient vos mémos : ne le copiez **jamais** dans le wiki du dépôt public.
- Le wiki d'un dépôt privé est privé. D'après mes connaissances, il faut un plan GitHub qui le permet : si l'onglet *Wiki* n'est pas disponible sur `cyberlog2027-enseignant`, gardez vos mémos en fichiers (c'est déjà le cas) et n'utilisez pas `wiki-enseignant`.

## 3. Ce qui est préparé

| Page | Contenu |
|---|---|
| `Home` | accueil : séances, commandes, équipe |
| `_Sidebar`, `_Footer` | menu latéral et pied de page, affichés sur toutes les pages |
| `Seance-1` à `Seance-5`, `Seance-3-bis` | une page par séance : objectif, documents (liens vers les PDF du dépôt), pages à lire |
| `Git-illustre` | le mémo illustré (schémas du projet, dossier `images/`) |
| `Git-et-GitHub` | le mémo des commandes Git des étudiants |
| `CMake` | le mémo CMake des étudiants |
| `Fiche-de-survie-Git-CMake`, `Poste-pret`, `Equipes-et-roles`, `Branches-et-points-de-reprise` | les guides correspondants |
| `Depannage` | les tableaux d'erreurs CMake et le cas « git push refusé » |

Le dossier `wiki-enseignant` ajoute : commandes Git par dépôt, CMake détaillé, séance bonus et ce mémo. Les pages sont générées à partir des documents du dépôt : si un document change, on régénère les pages (je m'en charge).

Les schémas du mémo illustré sont dans le dossier `images/` du wiki (affichage à vérifier à l'écran : c'est le point le moins sûr). Les liens entre pages s'écrivent `[[Texte|Nom-de-la-page]]` ; les documents (PDF, Word) sont des liens vers le dépôt, car un wiki n'affiche pas les PDF.

## 4. Étape 1 : activer le wiki (navigateur, une seule fois)

1. Ouvrez le dépôt, puis **Settings**, section **Features**, et cochez **Wikis**.
2. Ouvrez l'onglet **Wiki**, cliquez **Create the first page**, laissez le titre `Home`, tapez un mot, **Save page**.
3. Cette création est obligatoire : tant qu'elle n'est pas faite, `git clone` du wiki échoue avec `Repository not found`.
4. Droits d'écriture : dans les réglages du wiki, choisissez de **réserver la modification aux collaborateurs** du dépôt (l'intitulé exact peut varier) si vous ne voulez pas que n'importe qui modifie les pages d'un dépôt public.

## 5. Étape 2 : publier les pages avec Git

Le dossier `wiki-ressources` du paquet contient les pages ; copiez-le à côté de l'endroit où vous clonez. Dans un terminal (Git Bash, ou PowerShell avec Git) :

```bash
git clone https://github.com/LPROJET/cyberlog2027-ressources.wiki.git
cd cyberlog2027-ressources.wiki
git config user.name "lanaflon"
git config user.email "lanaflon@users.noreply.github.com"
cp -r ../wiki-ressources/* .
git status
git add -A
git commit -m "docs: wiki des étudiants (pages par séance, Git, CMake)"
git push origin HEAD
```

Sous PowerShell, remplacez la copie par `Copy-Item -Recurse ..\wiki-ressources\* .`.

| Commande | Rôle |
|---|---|
| `git clone …wiki.git` | télécharge le wiki (il contient seulement `Home.md` créé à l'étape 1) |
| `git config user.name/email` | fixe l'auteur des commits de ce dépôt : `lanaflon` |
| `cp …` | copie les pages ; `Home.md` est remplacé par le nouvel accueil |
| `git status` | liste les fichiers modifiés et ajoutés : vérifiez qu'il n'y a que des `.md` et le dossier `images/` (des `.png`) |
| `git add -A` puis `git commit` | enregistre les pages |
| `git push origin HEAD` | envoie la branche courante ; on évite d'écrire `main` ou `master`, car le nom dépend du wiki |

**Vérification :** ouvrez l'onglet *Wiki* : le menu latéral doit s'afficher, et les liens `[[…]]` doivent s'ouvrir. Un lien en rouge signale un nom de page qui ne correspond à aucun fichier.

Pour le wiki privé, mêmes commandes avec `cyberlog2027-enseignant.wiki.git` et le dossier `wiki-enseignant`.

## 6. Mettre à jour

```bash
cd cyberlog2027-ressources.wiki
git pull --rebase
cp -r ../wiki-ressources/* .
git add -A
git commit -m "docs: mise à jour du wiki"
git push origin HEAD
```

`git pull --rebase` d'abord : si quelqu'un a modifié une page dans le navigateur, son changement est récupéré avant le vôtre. Si Git signale un conflit, résolvez-le comme pour une story (voir le mémo des commandes par dépôt), puis `git rebase --continue`.

## 7. Revenir en arrière

| Besoin | Commande |
|---|---|
| Annuler le dernier envoi sans réécrire l'historique | `git revert HEAD` puis `git push origin HEAD` |
| Supprimer une page | `git rm Nom-de-la-page.md`, commit, push |
| Retrouver une page effacée | `git log -- Nom-de-la-page.md`, puis `git restore --source <commit>^ Nom-de-la-page.md` |

## 8. Wiki ou page web (GitHub Pages) ?

Le dépôt a déjà `index.html` et d'autres pages, prévues pour GitHub Pages. Le wiki est plus simple à lire tous les jours et à corriger en ligne ; la page web est plus fidèle à la mise en page des documents. Rien n'oblige à publier les deux : ne gardez que ce que vous voulez entretenir. Dans les deux cas, les documents de référence restent les fichiers du dépôt.

## 9. Ce qui a été vérifié, ce qui ne l'a pas été

- **Vérifié :** la séquence clone, copie, `status`, `add`, `commit`, `push origin HEAD`, puis la mise à jour avec `pull --rebase`, sur un dépôt local ; l'existence de la page cible de chaque lien `[[…]]` ; l'absence de document enseignant dans `wiki-ressources`.
- **Non vérifié :** l'activation du wiki, les intitulés exacts des réglages, le rendu du menu latéral, les droits d'écriture, la disponibilité du wiki privé selon votre plan, le comportement de `git push` face au vrai serveur GitHub.
