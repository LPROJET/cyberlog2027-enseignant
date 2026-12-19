# Checklist de publication avec les commandes : organisation LPROJET (17 décembre 2026)

*Document enseignant · à cocher dans l'ordre · **toutes les commandes sont dans des blocs à copier** (Word et Markdown ; le PDF est pour l'imprimer). Compte GitHub à utiliser : **`lanaflon`**. Début des cours : **mardi 5 janvier 2027**.*

> Les commandes `git` ont été essayées en local. Les commandes `gh` (GitHub CLI) et les écrans de GitHub **n'ont pas pu être essayés ici** : si une commande `gh` répond autrement, fais la même chose dans le navigateur (chaque étape le dit). Windows : tape les commandes dans **Git Bash** (installé avec Git).

## 0. Ce que contient le paquet

| Dossier | Visibilité sur GitHub |
|---|---|
| `cyberlog2027-correction` | **privé** |
| `cyberlog2027-etudiant` | public, **modèle** |
| `cyberlog2027-ressources` | **public** |
| `cyberlog2027-enseignant` | **privé, jamais public** |
| `wiki-ressources` | wiki public du dépôt ressources |
| `wiki-enseignant` | **jamais dans un wiki public** |
| `lot1` | non publié (copie de travail) |

Tous les commits ont `lanaflon <lanaflon@users.noreply.github.com>` comme auteur et comme committer, sans ligne de co-auteur.

## 1. Préparer le poste (une fois)

- [ ] Git et GitHub CLI sont installés :

```bash
git --version
gh --version
```

- [ ] Tu es connecté avec le **bon compte** (`lanaflon`) :

```bash
gh auth status
gh auth login
```

Si tu as plusieurs comptes sur ce poste : `gh auth switch --user lanaflon`. Sous Windows, si Git garde un ancien mot de passe : *Gestionnaire d'informations d'identification → Informations d'identification Windows → supprimer les lignes `git:https://github.com`*, puis refaire un `git push` (la fenêtre de connexion revient).

- [ ] Ne change **pas** `git config --global` : l'identité est déjà dans les commits. Pour ce que tu feras ensuite dans un dossier de dépôt :

```bash
git config user.name "lanaflon"
git config user.email "lanaflon@users.noreply.github.com"
```

- [ ] L'organisation **LPROJET** existe et tu en es propriétaire :

```bash
gh api orgs/LPROJET/memberships/lanaflon --jq .role
```

La réponse doit être `admin`.

## 2. Dézipper et contrôler

```bash
mkdir -p ~/cyberlog2027
cd ~/cyberlog2027
unzip /chemin/vers/cyberlog2027-tout-LPROJET-17122026.zip
cd cyberlog2027-tout-LPROJET-17122026
ls
```

Sous PowerShell : `Expand-Archive -Path .\cyberlog2027-tout-LPROJET-17122026.zip -DestinationPath .\cyberlog2027`.

- [ ] Contrôle des fichiers (rien ne doit s'afficher après `OK` en trop, aucune ligne `FAILED`) :

```bash
sha256sum -c SHA256SUMS.txt --quiet && echo OK
```

- [ ] Contrôle de chaque dépôt : arbre propre, auteur, branches, pas de dépôt distant.

```bash
for d in cyberlog2027-correction cyberlog2027-etudiant cyberlog2027-ressources cyberlog2027-enseignant; do
  echo "== $d"
  git -C $d status --short | wc -l
  git -C $d log --all --format='%an <%ae>' | sort -u
  git -C $d branch --format='%(refname:short)'
  git -C $d remote
  git -C $d fsck 2>&1 | grep -ci "error\|fatal"
done
```

Attendu pour chaque dépôt : `0` ligne modifiée, **un seul auteur** (`lanaflon`), aucun remote, `0` erreur.

| Dépôt | Branches attendues |
|---|---|
| correction | `main`, `evolution/poo-regles`, `bonus/docker-depart`, `bonus/docker-solution` |
| étudiant | `main`, 3 `fourni/…`, 2 `bonus/…`, 4 `depart-seance-…` (10 en tout) |
| ressources, enseignant | `main` |

## 3. Créer les dépôts GitHub, **vides**

Chaque dépôt doit être créé **sans** README, sans `.gitignore`, sans licence. Dans le navigateur : *LPROJET → New repository*. Avec la CLI :

```bash
gh repo create LPROJET/cyberlog2027-correction --private
gh repo create LPROJET/cyberlog2027-enseignant --private
gh repo create LPROJET/cyberlog2027-etudiant --public
gh repo create LPROJET/cyberlog2027-ressources --public
gh repo create 2027-2CIEL/cyberlog2027-g23b --private
gh repo create 2027-2CIEL/cyberlog2027-g14b --private
```

- [ ] Vérifier que chacun est vide et a la bonne visibilité :

```bash
gh repo list LPROJET --json name,visibility,isEmpty --jq '.[] | [.name, .visibility, .isEmpty] | @tsv'
```

Les dépôts des groupes sont **privés** (seuls les étudiants invités les voient). Le dépôt modèle et le dépôt ressources sont publics.

## 4. Pousser chaque dépôt

Règles : **`--all` pour les branches, jamais `--tags`, `--mirror` ni `--force`** (une étiquette `v…` lance `release.yml`, dont la publication stricte échoue tant qu'il reste des tests en attente).

**a) `cyberlog2027-correction`**

```bash
cd ~/cyberlog2027/cyberlog2027-tout-LPROJET-17122026/cyberlog2027-correction
git remote add origin https://github.com/LPROJET/cyberlog2027-correction.git
git push -u origin main
git push origin --all
git ls-remote --heads origin
```

- [ ] 4 branches ; onglet *Actions* : la CI passe au **vert** (79 tests, 0 en attente ; `evolution/poo-regles` : 83 tests).

**b) `cyberlog2027-etudiant` (modèle)**

```bash
cd ~/cyberlog2027/cyberlog2027-tout-LPROJET-17122026/cyberlog2027-etudiant
git remote add origin https://github.com/LPROJET/cyberlog2027-etudiant.git
git push -u origin main
git push origin --all
git ls-remote --heads origin
git ls-remote --tags origin
```

- [ ] 10 branches ; la dernière commande n'affiche **rien** (l'étiquette `v0.0.0` reste en local).
- [ ] La CI de `main` est **verte** au départ : `47 tests, 0 en echec, 38 en attente` (les tests en attente ne sont pas des échecs).

Marquer le dépôt comme modèle (ou : *Settings → General → Template repository*) :

```bash
gh api -X PATCH repos/LPROJET/cyberlog2027-etudiant -F is_template=true --jq .is_template
```

**c) `cyberlog2027-ressources` (public)**

```bash
cd ~/cyberlog2027/cyberlog2027-tout-LPROJET-17122026/cyberlog2027-ressources
git remote add origin https://github.com/LPROJET/cyberlog2027-ressources.git
git push -u origin main
```

- [ ] Facultatif, GitHub Pages (non testé) :

```bash
gh api -X POST repos/LPROJET/cyberlog2027-ressources/pages -f "source[branch]=main" -f "source[path]=/"
```

Adresse : `https://lprojet.github.io/cyberlog2027-ressources/` (quelques minutes). Sinon : *Settings → Pages → Deploy from a branch → `main` → `/ (root)`*.
- [ ] Ouvrir `index.html`, `seances.html`, `presentations.html` et le guide d'un binôme : les liens répondent.

**d) `cyberlog2027-enseignant` (privé, jamais public)**

```bash
cd ~/cyberlog2027/cyberlog2027-tout-LPROJET-17122026/cyberlog2027-enseignant
git remote add origin https://github.com/LPROJET/cyberlog2027-enseignant.git
git push -u origin main
gh repo view LPROJET/cyberlog2027-enseignant --json visibility --jq .visibility
```

- [ ] La dernière commande affiche `PRIVATE`. Aucun étudiant ni collaborateur étudiant.

## 5. Dépôts des groupes `cyberlog2027-g23b` et `cyberlog2027-g14b`

Ils ont été créés vides à l'étape 3. On y pousse les branches du dépôt modèle, **sans étiquette**.

```bash
cd ~/cyberlog2027/cyberlog2027-tout-LPROJET-17122026/cyberlog2027-etudiant
git remote add g23b https://github.com/2027-2CIEL/cyberlog2027-g23b.git
git remote add g14b https://github.com/2027-2CIEL/cyberlog2027-g14b.git
git push g23b --all
git push g14b --all
git ls-remote --heads g23b
git ls-remote --tags g23b
git ls-remote --tags g14b
```

- [ ] 10 branches dans chacun ; les deux `--tags` n'affichent **rien**.
- [ ] Contrôle depuis un clone neuf :

```bash
cd ~/cyberlog2027
git clone https://github.com/2027-2CIEL/cyberlog2027-g23b.git essai-g23b
cd essai-g23b
git branch -a
git log --oneline | head -3
```

- [ ] Le fichier `.github/workflows/ci.yml` est bien là : *Actions* s'exécute sur Ubuntu et Windows.

**Ajouter les étudiants** (droit d'écriture) : G23B = 6 étudiants (3 binômes), G14B = 8 étudiants (4 binômes). Remplace `LOGIN` par l'identifiant GitHub de chacun (les étudiants sont déjà membres de l'organisation ; pour les lister : `gh api orgs/LPROJET/members --jq '.[].login'`) :

```bash
gh api -X PUT repos/2027-2CIEL/cyberlog2027-g23b/collaborators/LOGIN -f permission=push
gh api -X PUT repos/2027-2CIEL/cyberlog2027-g14b/collaborators/LOGIN -f permission=push
```

L'étudiant reçoit une invitation par e-mail : il doit l'accepter (tu le vérifies à l'écran le 5/01). À faire **avant le 5/01**. Dans le navigateur : *Settings → Collaborators → Add people*.

## 6. Réglages des dépôts de groupe (dans le navigateur)

- [ ] *Actions* activées.
- [ ] Faire une **pull request d'essai** (répétition à blanc, document `2027-04`) : les noms des vérifications n'apparaissent qu'après une première exécution de la CI. Pour l'ouvrir :

```bash
cd ~/cyberlog2027/essai-g23b
git switch -c essai/pr-test
git commit --allow-empty -m "chore: pull request d'essai"
git push -u origin essai/pr-test
gh pr create --base main --title "Essai" --body "Pull request d'essai"
```

- [ ] *Settings → Branches* (ou *Rulesets*) : protéger **`main` seulement** : pull request obligatoire, 1 approbation, vérifications `construire-et-tester (ubuntu-latest)` et `construire-et-tester (windows-latest)` obligatoires. Les branches `bonus/…` et suivantes restent libres.
- [ ] *Squash and merge* seul autorisé ; suppression automatique des branches fusionnées (facultatif).
- [ ] Fermer la pull request d'essai sans la fusionner :

```bash
gh pr close essai/pr-test --delete-branch
```

- [ ] Suivre une exécution de la CI :

```bash
gh run list -R 2027-2CIEL/cyberlog2027-g23b --limit 5
gh run watch -R 2027-2CIEL/cyberlog2027-g23b
```

- [ ] `release.yml` se déclenche sur les étiquettes `v*` : **ne jamais pousser d'étiquette** dans un dépôt de groupe. Pour l'essayer, utilise un dépôt de test, jamais celui des étudiants.

## 7. Les wikis

- [ ] Activer le wiki du dépôt ressources :

```bash
gh repo edit LPROJET/cyberlog2027-ressources --enable-wiki
```

- [ ] Créer la **première page à la main** dans le navigateur (*Wiki → Create the first page*, enregistrer) : GitHub ne crée le dépôt du wiki qu'à ce moment. Puis :

```bash
cd ~/cyberlog2027
git clone https://github.com/LPROJET/cyberlog2027-ressources.wiki.git wiki-pub
cp -r cyberlog2027-tout-LPROJET-17122026/wiki-ressources/* wiki-pub/
cd wiki-pub
git add .
git commit -m "docs: pages du wiki public"
git push origin HEAD
```

- [ ] Ouvrir le wiki : les images s'affichent, la barre latérale est là, les liens `[[…]]` répondent.

- [ ] Wiki de l'enseignante : **seulement** sur le dépôt **privé** `cyberlog2027-enseignant`, si ton plan GitHub permet un wiki privé (à vérifier). Même démarche avec `cyberlog2027-enseignant.wiki.git` et `wiki-enseignant`. Sinon : le garder en local. **Jamais** dans le wiki d'un dépôt public.

## 8. Avant le mardi 5 janvier

- [ ] Archiver les quatre dépôts 2026 (chacun dans son dossier) :

```bash
git switch main
git pull
git tag -a v2026 -m "CyberLog 2026 : version figée"
git push origin v2026
```

Puis sur GitHub : *Settings → General → Repository name* : ajouter `-2026`, puis en bas *Archive this repository*.

- [ ] Ton dossier de travail pour chaque groupe (une fois) :

```bash
cd ~/cyberlog2027
git clone https://github.com/2027-2CIEL/cyberlog2027-g23b.git travail-g23b
git clone https://github.com/2027-2CIEL/cyberlog2027-g14b.git travail-g14b
cd travail-g23b
git config user.name "lanaflon"
git config user.email "lanaflon@users.noreply.github.com"
cd ../travail-g14b
git config user.name "lanaflon"
git config user.email "lanaflon@users.noreply.github.com"
```

- [ ] Lire le **guide enseignant pas à pas v5**, faire la **répétition à blanc** (`2027-04`), imprimer (questionnaire, rotation du Scrum Master, tableau d'avancement, grilles, rétrospective).
- [ ] Tester sur un poste de la salle : Visual Studio ou compilateur, CMake, Git, et `docker run --rm hello-world` (séance du 5/02). **La salle n'a pas d'ordinateurs d'étudiants et Internet n'est pas garanti** : tous les supports s'ouvrent hors connexion.
- [ ] Constituer les binômes à la fin de la séance du 5/01 (annexe B du guide).

## 9. Publications pendant le projet

Ces commandes se tapent **depuis le dossier du dépôt corrigé** (`cyberlog2027-correction`). Dans les dépôts des groupes, seule `main` est protégée : les nouvelles branches ne sont pas bloquées.

**Branche d'évolution POO** (après les soutenances du 29/01, avant le 2/02)

```bash
cd ~/cyberlog2027/cyberlog2027-tout-LPROJET-17122026/cyberlog2027-correction
git switch evolution/poo-regles
git push https://github.com/2027-2CIEL/cyberlog2027-g23b.git evolution/poo-regles
git push https://github.com/2027-2CIEL/cyberlog2027-g14b.git evolution/poo-regles
git switch main
```

Vérification :

```bash
git ls-remote https://github.com/2027-2CIEL/cyberlog2027-g23b.git evolution/poo-regles
git ls-remote https://github.com/2027-2CIEL/cyberlog2027-g14b.git evolution/poo-regles
```

**Départ de la séance Docker** (après le 2/02, avant le 5/02)

```bash
cd ~/cyberlog2027/cyberlog2027-tout-LPROJET-17122026/cyberlog2027-correction
git push https://github.com/2027-2CIEL/cyberlog2027-g23b.git bonus/docker-depart
git push https://github.com/2027-2CIEL/cyberlog2027-g14b.git bonus/docker-depart
```

Vérification :

```bash
git ls-remote https://github.com/2027-2CIEL/cyberlog2027-g23b.git bonus/docker-depart
git ls-remote https://github.com/2027-2CIEL/cyberlog2027-g14b.git bonus/docker-depart
```

**Solution Docker** (après la séance du 5/02, **pas avant**)

```bash
cd ~/cyberlog2027/cyberlog2027-tout-LPROJET-17122026/cyberlog2027-correction
git push https://github.com/2027-2CIEL/cyberlog2027-g23b.git bonus/docker-solution
git push https://github.com/2027-2CIEL/cyberlog2027-g14b.git bonus/docker-solution
```

Vérification :

```bash
git ls-remote https://github.com/2027-2CIEL/cyberlog2027-g23b.git bonus/docker-solution
```

**Corrigé complet** (après les notes rendues, **pas avant**)

```bash
cd ~/cyberlog2027/cyberlog2027-tout-LPROJET-17122026/cyberlog2027-correction
git switch main
git push https://github.com/2027-2CIEL/cyberlog2027-g23b.git main:corrige-complet
git push https://github.com/2027-2CIEL/cyberlog2027-g14b.git main:corrige-complet
```

Vérification :

```bash
git ls-remote https://github.com/2027-2CIEL/cyberlog2027-g23b.git corrige-complet
git ls-remote https://github.com/2027-2CIEL/cyberlog2027-g14b.git corrige-complet
```

Donner le point de reprise d'une story à un binôme (cahier de séance, section « Donner le corrigé ») : le corrigé d'une story ne se donne qu'après discussion au point de séance.

## 10. Si `git push` est refusé

| Message | Cause | Solution |
|---|---|---|
| `Repository not found` | nom ou propriétaire faux, ou dépôt non créé | `git remote -v`, puis `git remote set-url origin <bonne adresse>` |
| `Permission denied` / `403` | mauvais compte ou pas de droit | `gh auth status`, `gh auth switch --user lanaflon`, vérifier ton rôle dans LPROJET |
| `fetch first` / `rejected` | le dépôt GitHub n'est **pas** vide | le supprimer et le recréer vide (**jamais** `--force`) |
| `remote origin already exists` | commande déjà tapée | `git remote set-url origin <adresse>` |
| `refusing to allow … to create or update workflow` | le jeton n'a pas le droit `workflow` | `gh auth refresh -s workflow` |

## 11. Ne jamais faire

- [ ] `git push --force`, `git push --mirror`, `git push --tags` ou toute étiquette dans un dépôt de groupe.
- [ ] Rendre `cyberlog2027-correction` ou `cyberlog2027-enseignant` public, y inviter un étudiant, ou les mettre dans `2027-2CIEL`.
- [ ] Publier `wiki-enseignant`, `bonus/docker-solution` ou `corrige-complet` avant leur date.
- [ ] Laisser un remote `correction` dans un dossier que des étudiants peuvent copier.
- [ ] Ajouter des fichiers Visual Studio (`.vs`, `.sln`, `.vcxproj`), Code::Blocks (`.cbp`, `.layout`) ou des binaires : le `.gitignore` les exclut.

## 12. Ce qui n'a pas pu être vérifié ici

Tout ce qui se passe sur GitHub : création des dépôts, `gh`, protection de `main`, CI réelle (Actions), Pages, wikis, invitations. Windows, Visual Studio, Code::Blocks et Doxygen (la tâche `documentation` de la CI). Si un menu GitHub porte un autre nom, cherche le mot voisin dans la même page.
