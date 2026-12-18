# Mercredi 27 janvier : Docker, en lecture (1 h, fiche enseignante)

*Hors projet. Salle sans ordinateur étudiant, ton PC et ton vidéoprojecteur, Internet non garanti. **Aucune démonstration en direct** : tout est lu sur les diapositives. Cette heure prépare la séance bonus autonome du vendredi 5 février.*

## Fichiers

| Fichier | Usage |
|---|---|
| `diapos-2701-docker.pdf` | 20 diapositives |
| `quiz-2701-docker.html` | quiz de 8 questions, à ouvrir en local |
| `fiche-eleve-2701-docker.pdf` / `.docx` / `.md` | à imprimer, avec toutes les commandes |
| `2027-15-seance-docker-guide-enseignante.md` | guide de la séance du 5/02 (avant, pendant, après) |
| `2027-14-seance-docker-guide-etudiant.md` | pas à pas des étudiants pour le 5/02 |

## Déroulé minuté

| Heure | Durée | Contenu | Diapositives |
|---|---|---|---|
| 0:00 | 10 min | « Chez moi, ça marche », machine virtuelle ou conteneur | 3 à 4 |
| 0:10 | 15 min | Mots, cycle, commandes de base | 5 à 7 |
| 0:25 | 15 min | Lire le Dockerfile de CyberLog (étapes 1 et 2) | 8 à 11 |
| 0:40 | 10 min | Lancer, ports, Compose, arrêt propre, sécurité | 12 à 16 |
| 0:50 | 10 min | Exercice de lecture, quiz (4 questions), annonce du 5/02 | 17 à 20 |

## Ce que tu dois faire avant le 5 février (sur un poste du lycée, avec un compte étudiant)

Le détail est dans le guide enseignant Docker (`2027-15`). L'essentiel, à copier :

```bash
docker --version
docker compose version
docker run --rm hello-world
docker pull ubuntu:24.04
```

Les droits d'administrateur, WSL2 sous Windows et le pare-feu du lycée sont les trois risques. Teste aussi que l'installation du compilateur passe pendant `docker build` : un proxy peut la bloquer.

**Publier la branche de départ, après la séance du 2/02** (depuis le dossier du dépôt corrigé ; **vérifie l'identité des commits avant de publier dans `2027-2CIEL`**) :

```bash
git push https://github.com/2027-2CIEL/cyberlog2027-g23b.git bonus/docker-depart
git push https://github.com/2027-2CIEL/cyberlog2027-g14b.git bonus/docker-depart
git ls-remote https://github.com/2027-2CIEL/cyberlog2027-g23b.git bonus/docker-depart
```

**Ne publie pas** `bonus/docker-solution` avant la fin de la séance du 5/02.

## Remarques

- Le contenu technique (Dockerfile, Compose, valeurs 137/143, `STATS requetes=80005`) vient du guide étudiant Docker existant, dont les commandes ont été essayées sous Linux sur le projet corrigé. **Les écrans de Docker Desktop sous Windows n'ont pas pu être vérifiés.**
- Les diapositives montrent une version raccourcie du fichier Compose (le service `serveur` seul) ; la version complète, avec `rafale` et `client`, est dans le guide étudiant.
- Le lien avec l'OWASP 2025 (diapositive 16) est une proposition de rapprochement pédagogique, pas une règle de l'OWASP.

## Réponses du quiz

Q1 recette figée / programme lancé · Q2 Dockerfile · Q3 le noyau · Q4 relie les ports · Q5 compiler puis livrer léger · Q6 la construction s'arrête · Q7 moindre privilège · Q8 `--init`.
