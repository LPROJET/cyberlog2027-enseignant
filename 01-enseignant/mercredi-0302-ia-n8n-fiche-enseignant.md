# Mercredi 3 février : IA, IA agentique, orchestration, outils gratuits, n8n (1 h, fiche enseignante)

*Hors projet. Salle sans ordinateur étudiant, ton PC et ton vidéoprojecteur, Internet non garanti : **cours conceptuel, aucune démonstration en direct**. Semaine d'évaluation STI du 1er au 3/02 : à vérifier avant de maintenir ce créneau.*

## Fichiers

| Fichier | Usage |
|---|---|
| `diapos-0302-ia-agentique-n8n.pdf` | 19 diapositives |
| `quiz-0302-ia-agentique-n8n.html` | quiz de 8 questions, à ouvrir en local |
| `fiche-eleve-0302-ia-agentique-n8n.pdf` / `.docx` / `.md` | à imprimer |
| ce document | déroulé, vérifications, commandes |

## Déroulé minuté

| Heure | Durée | Contenu | Diapositives |
|---|---|---|---|
| 0:00 | 10 min | IA, LLM, limites, bon prompt | 3 à 5 |
| 0:10 | 15 min | Agent, boucle, outils, MCP | 6 à 8 |
| 0:25 | 15 min | Orchestration, exemple CyberLog, n8n, n8n en Docker | 9 à 12 |
| 0:40 | 10 min | Outils gratuits, confidentialité | 13 à 14 |
| 0:50 | 10 min | Risques OWASP LLM, agent sûr, exercice, quiz (4 questions), bilan | 15 à 19 |

## Ce qui a été vérifié sur le web (décembre 2026) et ce qui ne l'a pas été

- **n8n, licence** : le site de documentation de n8n indique que la licence « Sustainable Use License » est gratuite, s'applique à la version **auto-hébergée**, et autorise l'usage pour des projets personnels, l'apprentissage ou la recherche, et pour l'activité de l'organisation ; elle n'est pas « open source » au sens de l'OSI. Lis la page de la FAQ de licence avant d'aller plus loin que l'usage en classe.
- **n8n avec Docker** : la commande des diapositives est celle de la page n8n/Docker Hub (volume `n8n_data`, port 5678, image `docker.n8n.io/n8nio/n8n`). Elle n'a **pas été exécutée ici**. La documentation de n8n recommande désormais Docker Compose pour une installation durable ; la commande `docker run` sert pour un essai.
- **OWASP Top 10 pour les LLM (2025)** : LLM01 Prompt Injection, LLM02 Sensitive Information Disclosure, LLM03 Supply Chain sont confirmés par plusieurs sources ; « Excessive Agency » est citée comme risque de la liste (numéro LLM06 de ma connaissance, non revérifié). La liste « Top 10 for Agentic Applications » de décembre 2025 est signalée par une source.
- **Outils gratuits** : des articles de 2026 citent Ollama et LM Studio comme IA locale gratuite, et des offres gratuites chez les assistants en ligne. **Je n'ai volontairement donné aucun quota ni prix** : ils changent trop vite. Un article indique que Le Chat de Mistral a été rebaptisé en mai 2026 : vérifie le nom actuel avant le cours.
- **MCP** : décrit de ma connaissance comme un protocole ouvert de connexion d'outils à une IA.

## Commandes pour toi (essai à la maison)

n8n :

```bash
docker volume create n8n_data
docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

Puis `http://localhost:5678`. Pour arrêter : `Ctrl+C` dans le terminal (l'option `--rm` supprime le conteneur ; le volume garde les workflows). Pour tout effacer :

```bash
docker volume rm n8n_data
```

IA locale avec Ollama (après installation depuis le site officiel ; les noms de modèles changent, regarde la liste du site) :

```bash
ollama --version
ollama pull <nom du modèle>
ollama run <nom du modèle>
ollama list
```

## Réponses du quiz

Q1 le plausible, sans vérification · Q2 objectif, outils, boucle · Q3 validation par une personne · Q4 qui fait quoi, dans quel ordre · Q5 un déclencheur · Q6 Prompt Injection · Q7 anonymiser ou modèle local · Q8 trop de droits, sans validation.
