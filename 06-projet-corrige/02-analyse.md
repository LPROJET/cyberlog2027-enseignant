# 02 - Analyse du besoin (corrigé)

L'analyse part du cahier des charges (`01-cahier-des-charges.md`) et répond à la question : **que doit faire le système, vu de l'extérieur ?**

## 1. Acteurs et cas d'utilisation
Voir `diagrammes/uml-cas-utilisation.png` et `descriptions.md`.
| Acteur | Cas d'utilisation |
|---|---|
| Analyste SOC | Analyser un fichier de logs ; Produire le rapport ; Enregistrer le rapport |
| GitHub Actions (système) | Compiler et tester automatiquement |
| Machine cliente (système) | Envoyer des lignes de journal par le réseau |
| Exploitant | Consulter les statistiques du serveur |

## 2. Scénario : « Analyser un fichier de logs »
- **Préconditions** : un fichier de journal existe. **Acteur** : analyste SOC.
- **Nominal** : 1) l'analyste lance `cyberlog fichier.log` ; 2) le système lit et valide le journal ; 3) il applique les quatre règles ; 4) il trie les alertes ; 5) il affiche le rapport.
- **Variantes** : 1a) options `--seuil`, `--fenetre`, `--parallele` ; 2a) fichier introuvable : message, code 1 ; 2b) fichier vide : rapport sans alerte ; 5a) un second argument : le rapport est écrit dans ce fichier.

## 3. Scénario : « Envoyer des lignes par le réseau »
- **Acteur** : machine cliente. **Précondition** : le serveur écoute.
- **Nominal** : 1) la machine se connecte ; 2) le serveur répond `CYBERLOG pret` ; 3) la machine envoie `LOG ...` ; 4) le serveur répond `OK` ou `REJET` ; 5) `QUIT`, `BYE`.
- **Variantes** : 1a) toutes les places sont prises : la connexion attend une place ; 3a) commande inconnue : `ERREUR commande inconnue`.

## 4. Exigences et traçabilité
Voir `diagrammes/sysml-exigences.png` : les 15 exigences EX-01 à EX-15, chacune reliée à un cas de recette et à un bloc qui la satisfait.

## 5. Modèle du domaine
- **LogEntry** : horodatage, IP, utilisateur, événement, résultat.
- **Alerte** : niveau (3, 2, 1), règle, IP, message, horodatage.
- **Règle** : fonction qui transforme des `LogEntry` en `Alerte`.
- **Rapport** : synthèse (compteurs, durée, détail).

## 6. Corrigé des questions de l'extrait de journal (séance 1)
1. **10 lignes valides, 1 invalide** (la dernière).
2. L'IP **203.0.113.7** : 5 échecs `LOGIN` en 8 s sur `root` et `admin` (attaque par dictionnaire). `203.0.113.66` est dans la liste noire du client.
3. `1767236400 % 86400 = 10800` s, soit **03:00 UTC** (connexion de `bob`).
4. Une connexion **réussie** de `root` depuis `203.0.113.7` juste après les échecs : le compte est probablement compromis (US-11).
5. Il faut fixer un **seuil** et une **fenêtre** : trop bas, faux positifs ; trop haut, attaques lentes manquées (US-12).

## 7. Questions d'analyse à poser à votre équipe
- Qu'est-ce qu'une alerte « utile » pour un analyste ? Un faux positif coûte quoi ?
- Pourquoi une alerte par IP et non une alerte par ligne pour la force brute ?
- Que perd-on si le serveur n'authentifie pas ses clients ? (voir section 7 du cahier des charges)
