# Donner le corrigé d'une story à un binôme : procédure

*Document enseignant, **ne pas donner aux étudiants** · compte GitHub : `svetlanapoplavskaya-collab` (propriétaire de LPROJET et de 2027-2CIEL) · à taper dans **Git Bash***

**Le principe.** Le corrigé est dans le dépôt privé `LPROJET/cyberlog2027-correction`. Le groupe travaille dans `2027-2CIEL/cyberlog2027-g23b` ou `-g14b`. On prend les fichiers d'une story dans le corrigé, et on les envoie sur une **branche `reprise/us-NN`** du dépôt du groupe. Le groupe la fusionne ensuite comme n'importe quelle branche.

## 1. Une fois : préparer un dossier de travail (poste enseignante, à ne jamais laisser aux étudiants)

```bash
gh auth status
```

- [ ] le compte actif est `svetlanapoplavskaya-collab` (sinon `gh auth login`)

```bash
cd ~ && mkdir -p cyberlog2027-classe && cd cyberlog2027-classe
git clone https://github.com/2027-2CIEL/cyberlog2027-g23b.git
cd cyberlog2027-g23b
git config user.name "svetlanapoplavskaya-collab"
git config user.email "366960618+svetlanapoplavskaya-collab@users.noreply.github.com"
git remote add correction https://github.com/LPROJET/cyberlog2027-correction.git
git remote set-url --push correction "envoi-interdit"
git fetch correction
git remote -v
```

> **Note : annuler la protection.** La commande `git remote set-url --push correction "envoi-interdit"` ne modifie que ce dossier de travail (son fichier `.git/config`), jamais GitHub. Pour revenir à l'envoi normal : `git config --unset remote.correction.pushurl`. Pour modifier le dépôt de correction lui-même, travaille dans un **clone séparé** de `LPROJET/cyberlog2027-correction`, pas dans ce dossier de groupe.

- [ ] `origin` pointe vers `2027-2CIEL/cyberlog2027-g23b`, `correction` vers `LPROJET/cyberlog2027-correction` en lecture ; son adresse d'envoi (`push`) est `envoi-interdit`, donc aucun `git push correction` ne peut partir par erreur
- [ ] `git branch -r` montre `correction/main`, `correction/evolution/poo-regles`, `correction/bonus/docker-depart`, `correction/bonus/docker-solution`

Pour le groupe G14B, remplace `g23b` par `g14b`.

## 2. Pour chaque story à donner

Les commandes exactes de chaque story sont dans `tableau-corrections-par-US.md`. Avant de les taper :

- [ ] les stories précédentes sont dans `main` du groupe (`git fetch origin` puis `git log --oneline origin/main`)
- [ ] aucune modification locale (`git status --short` ne répond rien)
- [ ] tu es bien dans le dépôt du **groupe** (`git remote -v` : `origin` = `2027-2CIEL/…`)

Après le `git push`, dis au binôme : « la branche `reprise/us-NN` est dans votre dépôt, ouvrez une pull request ou fusionnez-la, puis relisez le code et le test ».

## 3. Ne jamais faire

- `git push correction …` ou pousser une branche `correction/*` vers un dépôt de groupe
- `git push --force`, `--tags`, `--mirror`, `--all`
- laisser le remote `correction` dans un dossier cloné sur un poste que les étudiants utilisent : à la fin de la séance, `git remote remove correction` ou supprime le dossier

## 4. Contrôle après la séance

```bash
git remote remove correction && git remote -v
```

- [ ] il ne reste que `origin`
