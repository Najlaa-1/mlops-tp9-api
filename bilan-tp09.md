# TP09 - Bilan

## Mesures (etapes 6 et 7)
| Mesure | req/s | mediane | p95 |
|---|---|---|---|
| Modele charge une seule fois | 13 | 71.8 ms | 135.7 ms |
| Modele recharge a chaque appel | 5 | 204.2 ms | 272.8 ms |
| 1 processus, 20 clients | 14 | 1358.2 ms | 1920.0 ms |
| 2 processus, 20 clients | 24 | 786.7 ms | 1205.2 ms |

## Securite (etapes 9 a 16)
| Pratique | Attaque | Brouillon | Version securisee |
|---|---|---|---|
| 1 HTTPS | espion | Cle et donnees visibles | Trafic chiffre |
| 2 Cle API | dictionnaire | Cle faible admin | Cle aleatoire, rejet 401 |
| 3 Secrets | docker history | Secret expose | Secret hors image |
| 4 Validation | entrees piegees | Entrees invalides acceptees ou erreur 500 | HTTP 422 |
| 5 Limite de debit | 100 requetes | 100 HTTP 200 | 54 HTTP 200 et 46 HTTP 429 |
| 6 Erreurs discretes | montant = abc | HTTP 500, 5578 caracteres avec debug | HTTP 422, 151 caracteres |
| 7 Sans privileges | touch dans models/ | root, ecriture autorisee | app, Permission denied |
| 8 Journal | lecture des logs | Cle et donnees visibles | ID, version, probabilite et duree |
