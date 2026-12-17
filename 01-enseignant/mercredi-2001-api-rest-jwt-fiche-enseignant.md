# Mercredi 20 janvier : API REST, JWT, sécurité, OWASP (1 h, fiche enseignante)

*Hors projet CyberLog. Salle sans ordinateur étudiant, ton PC et ton vidéoprojecteur. **Internet non garanti : aucune démonstration ne dépend du réseau.** Sujet à faire confirmer par l'équipe pédagogique.*

## Fichiers

| Fichier | Usage |
|---|---|
| `diapos-2001-api-rest-jwt-securite.pdf` | 23 diapositives à projeter en plein écran |
| `quiz-2001-api-rest-jwt-securite.html` | quiz de 8 questions, à ouvrir **en local** (double-clic), fonctionne hors ligne |
| `fiche-eleve-2001-api-rest-jwt.pdf` / `.docx` / `.md` | à imprimer, 1 par étudiant |
| ce document | déroulé, commandes, réponses |

## Déroulé minuté

| Heure | Durée | Contenu | Diapositives |
|---|---|---|---|
| 0:00 | 15 min | HTTP, REST, verbes, codes de statut | 3 à 6 |
| 0:15 | 10 min | JSON, curl, curl contre Postman, lire une requête | 7 à 9 |
| 0:25 | 15 min | Authentification, autorisation, JWT, parcours du jeton | 10 à 14 |
| 0:40 | 10 min | Sécurité entre API, OWASP 2025, lien avec CyberLog, OWASP API | 15 à 19 |
| 0:50 | 5 min | Exercice « trouvez les failles » + corrigé | 20 à 21 |
| 0:55 | 5 min | Quiz (4 questions de ton choix) et bilan | 22 à 23 |

Si tu es en retard : saute la diapositive OWASP API Security (« pour aller plus loin ») et fais le quiz à 4 questions.

## Démonstrations possibles sans réseau (sur ton PC, avant le cours)

Elles ne servent qu'à toi : montre-les sur les diapositives, ou projette le terminal.

**1. Décoder la charge d'un JWT** (Linux, WSL ou Git Bash ; `openssl` est fourni avec Git for Windows). Jeton d'exemple, créé pour le cours (secret : `secret-de-cours`) :

```bash
T="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiI0MiIsIm5hbWUiOiJhbGljZSIsInJvbGUiOiJldHVkaWFudCIsImlhdCI6MTc2NzIyNTYwMCwiZXhwIjoxNzY3MjI5MjAwfQ.ii-1TkTjkwvdwAo4fQdgWv9yMVQtVMw9Z11C0sjbRLE"
echo "$T" | cut -d. -f1 | tr '_-' '/+' | base64 -d
echo
echo "$T" | cut -d. -f2 | tr '_-' '/+' | base64 -d
```

Résultat attendu : `{"alg":"HS256","typ":"JWT"}` puis `{"sub":"42","name":"alice","role":"etudiant","iat":1767225600,"exp":1767229200}`. Les dates : `iat` = 1er janvier 2026 à 00:00 UTC, `exp` = une heure plus tard.

**2. Recalculer la signature** (essayé sous Linux) :

```bash
printf '%s' "$(echo $T | cut -d. -f1,2)" | openssl dgst -sha256 -hmac 'secret-de-cours' -binary | base64 | tr '+/' '-_' | tr -d '='
echo
echo $T | cut -d. -f3
```

Les deux lignes sont **identiques** : `ii-1TkTjkwvdwAo4fQdgWv9yMVQtVMw9Z11C0sjbRLE`.

**3. Falsifier la charge** : remplacer `etudiant` par `admin` dans la charge, ré-encoder en Base64URL, recalculer la signature avec la commande 2 : elle devient `nQiaXWYqgiweRw01x6X45VejqIQFsyKPjU8ejVnxv6E`, **différente** de celle du jeton. Le serveur refuserait ce jeton.

**4. Exemples de commandes curl** (sur la fiche élève ; à lancer **à la maison** si tu veux les montrer) :

```bash
curl -i https://dummyjson.com/products/1
curl -X POST https://dummyjson.com/auth/login -H "Content-Type: application/json" -d '{"username":"<identifiant>","password":"<mot de passe>"}'
curl https://dummyjson.com/auth/me -H "Authorization: Bearer <accessToken>"
```

## Ce qui n'a pas pu être vérifié (à contrôler de ton côté)

- **DummyJSON** : je n'ai pas pu ouvrir le site depuis mon environnement. Les adresses `/auth/login` et `/auth/me`, les noms `accessToken` et `refreshToken` viennent d'une bibliothèque tierce qui les cite et de ma connaissance du service. **Lis `https://dummyjson.com/docs/auth`**, note l'identifiant et le mot de passe de test, et mets-les sur la fiche à la place des `< >`.
- **OWASP Top 10:2025** : les noms A01 à A04 et A08 à A10 viennent du site officiel de l'OWASP ; A05 Injection, A06 Insecure Design et A07 Authentication Failures viennent de ma connaissance de la liste. À relire sur `https://owasp.org/Top10/2025/`.
- **OWASP API Security Top 10 (2023)** : de ma connaissance, non revérifié.

## Questions probables des étudiants

| Question | Réponse courte |
|---|---|
| Quelle différence entre REST et HTTP ? | HTTP est le protocole ; REST est une manière de nommer et d'utiliser les ressources par-dessus HTTP. |
| Pourquoi pas Postman ? | Aucun problème de l'utiliser ; curl est déjà là, copiable, scriptable. |
| Un JWT est-il sûr ? | Il ne se falsifie pas sans le secret, mais il se lit et il se vole : HTTPS, durée courte, rien de secret dedans. |
| Où stocker le secret de signature ? | Jamais dans le code ni dans Git : variable d'environnement ou coffre-fort. |
| Et CyberLog ? | Le serveur TCP n'a ni authentification ni chiffrement : c'est un point à dire à l'oral (A07, A04). |

## Réponses du quiz (position des bonnes réponses)

Q1 POST · Q2 403 · Q3 en-tête Authorization · Q4 signé, pas chiffré · Q5 Broken Access Control · Q6 empêcher l'écoute · Q7 trop de requêtes · Q8 contrôle d'accès au niveau de l'objet.
