# 07 - Performance : mesurer, comprendre, optimiser (corrigé)

## 1. Exigence
EX-08 : analyser 100 000 lignes en moins de 2 s (compilation **Release**).

## 2. Méthode
- Journaux fabriqués par `generateur` (même contenu pour la même taille) ; `banc_essai fichier.log` lance la version simple et la version rapide et affiche les temps (`std::chrono`).
- Release (`-O2`), **3 mesures, valeur médiane** (la première peut être faussée par le cache).
- Machine : conteneur Linux de l'enseignant. Vos chiffres seront différents ; **la forme de la courbe** compte.

## 3. Prédiction (avant de mesurer)
La version simple compare chaque échec à toutes les lignes : **O(n²)**. Si n double, le temps devrait être multiplié par **4**.

## 4. Mesures
| Lignes | Simple (ms) | Rapide (ms) | Rapport | Alertes simple / rapide |
|---|---|---|---|---|
| 5 008 | 4.5 | 0.16 | 28 | 1 / 1 |
| 10 016 | 38.9 | 0.32 | 123 | 2 / 2 |
| 20 032 | 306.8 | 0.76 | 404 | 4 / 4 |
| 40 064 | 1 652.6 | 1.15 | 1 440 | 8 / 8 |
| 80 128 | 6 526.6 | 2.36 | 2 766 | 16 / 16 |

## 5. Lecture
- Le temps de la version simple est multiplié par 8,6 puis 7,9 puis 5,4 puis 3,9 quand n double : le facteur se rapproche de **4** (quadratique) après un début plus élevé (effets de cache) : prédiction confirmée.
- La version rapide double à peu près quand n double : **quasi linéaire**.
- Mêmes alertes : le test `Performance.VersionRapideIdentiqueALaVersionSimple` le prouve.
- 100 000 lignes : `Duree d'analyse : 34.6 ms` (séquentiel) et **20.0 ms** avec `--parallele`. EX-08 est satisfaite (CR-14). Avec 4 threads, le gain est modeste : l'analyse est déjà courte, et créer des threads a un coût.

## 6. Conclusion à rédiger par l'équipe
1. Votre prédiction était-elle juste ?
2. Quel gain pour 80 000 lignes ?
3. Pourquoi garder la version simple ? (oracle du test d'équivalence)
4. Pourquoi est-il dangereux d'optimiser sans test ?
5. Que se passe-t-il en Debug ? (essayez sur 10 000 lignes)
6. Pourquoi la version parallèle ne divise-t-elle pas le temps par 4 ?

## 7. Mesure en CI
L'étape *Banc d'essai* conserve le résultat dans l'artefact `resultats`. Les temps varient : les tests automatiques emploient donc des seuils **très larges**.
