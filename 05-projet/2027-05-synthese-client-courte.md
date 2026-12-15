# CyberLog : synthèse pour le client (version courte)

*Document enseignant · version courte (3 pages) du dossier complet (cahier des charges, analyse et conception). Les schémas complets sont réservés à l'enseignante ; les schémas de classes détaillés sont dans le dossier complet.*

## 1. Le besoin en bref

La société cliente reçoit des journaux de connexion (une ligne : **horodatage ; adresse IP ; utilisateur ; événement**). Elle veut repérer automatiquement les comportements suspects et obtenir un rapport lisible. **CyberLog** lit un journal, applique **quatre règles de détection** (force brute, compromission, connexion hors horaires, adresse sur liste noire), produit un rapport classé par gravité et peut aussi recevoir des lignes d'un serveur de collecte (TCP).

**Périmètre.** Une maquette pédagogique en C++17, sans base de données ni interface graphique, testée sous Linux et Windows par intégration continue. **Hors périmètre** : stockage durable, authentification des clients du serveur, chiffrement (voir « Limites »).

## 2. Qui utilise le système

![Cas d'utilisation](dossier-client-diagrammes/uml-cas-utilisation.png)

L'**analyste SOC** analyse un fichier et produit le rapport (et l'enregistre s'il le souhaite) ; l'**exploitant** consulte les statistiques du serveur ; la **machine cliente** envoie des lignes de journal par le réseau ; **GitHub Actions** compile et teste automatiquement. Quatre acteurs au total.

## 3. Ce que fait le système

| Exigence | Critère mesurable |
|---|---|
| Lire un journal et ignorer les lignes invalides | lignes invalides comptées, jamais d'arrêt |
| Détecter 5 échecs d'une même IP en moins de 60 s | alerte de niveau CRITIQUE ; test de la borne (59 s oui, 60 s non) |
| Produire un rapport trié par niveau décroissant | tests d'ordre ; exemple commenté |
| Supporter de gros journaux | 100 160 lignes analysées en 34,6 ms (20,0 ms en mode parallèle), mesuré sous Linux |
| Recevoir des lignes par le réseau | `rafale 4 20000` → `STATS requetes=80005` |

## 4. Comment c'est construit

![Blocs du système](dossier-client-diagrammes/sysml-bdd.png)

Un cœur de fonctions (lecture, détection, rapport) et **quelques classes ciblées** là où il y a un état à protéger : compteur partagé entre threads, sémaphore, chronomètre. Le serveur se compose du même cœur et d'un protocole texte simple.

![Séquence du serveur](dossier-client-diagrammes/uml-sequence-serveur.png)

Choix assumé : **procédural plutôt que hiérarchie de classes**, plus lisible pour des débutants. L'évolution naturelle (une classe `Regle` et une sous-classe par règle) est décrite et dessinée au paragraphe 4.9 du dossier complet ; elle n'est pas dans le code.

## 5. Qualité, sécurité, organisation

- **Tests** : 79 tests unitaires et d'intégration, 0 avertissement de compilation.
- **Intégration continue** : à chaque proposition de modification, compilation et tests sous Ubuntu et Windows.
- **Données personnelles** : les journaux contiennent des adresses IP et des noms d'utilisateur ; l'exemple fourni est fictif ; le rapport est à conserver et à détruire selon la politique de l'organisation (RGPD, section 6 du dossier complet).
- **Limites de la maquette** : pas d'authentification ni de chiffrement sur le serveur, pas de stockage durable, pas d'essai sous Windows pendant la préparation.
- **Organisation** : Scrum, 14 stories (10 obligatoires, 26 points, et 4 bonus, 11 points), deux sprints, six séances du 8 au 29 janvier 2027.

![Déploiement réseau](dossier-client-diagrammes/uml-deploiement-reseau.png)

## 6. Pour aller plus loin

Le dossier complet de 62 pages (`dossier-client-cahier-des-charges-analyse-conception`) détaille le format du journal, les scénarios, les algorithmes, la concurrence, les décisions de conception D1 à D8, la recette et les risques.
