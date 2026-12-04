# État des lieux — Plateforme de Supervision IoT en Temps Réel

Dernière mise à jour : 4 décembre 2026, 00:53 UTC

## Résumé

Le dépôt contient les six services attendus (Kafka, producteur, Spark Structured Streaming, MongoDB, Airflow et FastAPI), les tests, le README et les supports de soutenance PDF et Word. Le README donne désormais l’adresse réelle du dépôt et décrit correctement l’état attendu des services (`a231ecd`). La configuration Compose et les contrôles statiques ont passé lors du dernier contrôle local.

L’état d’exécution actuel n’est pas entièrement certifié : Docker Desktop affiche les conteneurs principaux actifs et les journaux du producteur montrent des publications récentes, mais les commandes Docker CLI échouent par une erreur 500 du moteur et les requêtes locales à l’API ont expiré lors de la dernière vérification. Il faut donc distinguer ces signaux visibles des contrôles d’intégration qui exigent un accès Docker fonctionnel.

## État observé le 4 décembre 2026

| Composant | Observation | Conclusion |
|---|---|---|
| Docker Desktop | L’interface indique « Engine running ». La liste affiche producteur, Spark, Kafka, MongoDB, API et Airflow actifs. `service-kafka-init` est arrêté, ce qui est normal après création du topic. Les statistiques Docker ont brièvement affiché 0 CPU disponible / 0 B, alors que le total des conteneurs dépassait 400 % : télémétrie incohérente. | L’interface est accessible, mais le statut du moteur doit être recoupé avec le CLI. |
| Docker CLI | `docker compose ps` a échoué avec HTTP 500 sur l’API Docker Desktop Linux Engine v1.54. Un contrôle court supplémentaire de `docker version`/Compose n’a pas donné de réponse exploitable. | Blocage actuel pour les tests d’intégration via CLI. Aucun redémarrage ni suppression de conteneur/volume effectué. |
| Producteur Kafka | Dans Docker Desktop, les journaux montrent des envois continus. À 00:48:02 UTC, le compteur affichait 1 324 800 mesures envoyées; des anomalies simulées apparaissaient aussi dans les lignes récentes. | Le producteur émet actuellement selon ses journaux. Cela ne prouve pas à lui seul que Spark écrit les mêmes événements dans MongoDB. |
| Spark Structured Streaming | Conteneur affiché actif; charge CPU momentanément élevée (environ 250–316 % dans l’interface observée). Les journaux Spark n’ont pas pu être recueillis pendant cette vérification. | Traitement en cours non confirmé de bout en bout. |
| MongoDB | Conteneur affiché actif. Des mesures interrogées lors d’un contrôle antérieur portaient des dates d’avril 2026, incohérentes avec les événements récents du producteur. | La fraîcheur des données stockées reste à vérifier dès que l’API/CLI répond. |
| API FastAPI | Les contrôles précédents avaient obtenu `/health` en HTTP 200 et 10 capteurs par `/api/capteurs`. Le contrôle le plus récent sur `http://localhost:3001/health` a expiré après 5 secondes. | Santé précédemment observée, mais indisponibilité ou lenteur actuelle à éclaircir. |
| Airflow | Le contrôle antérieur de `/health` avait renvoyé la métabase et le scheduler `healthy` en 3,269 s. | Santé observée auparavant; aucun nouveau contrôle concluant aujourd’hui. |
| Consolidation quotidienne | Le rapport de contrôle antérieur ne trouvait pas de consolidation quotidienne. | Pas de preuve qu’un DAG ait produit un Parquet complet. |

## Validations locales déjà réussies

- `docker compose config --quiet` avec le fichier `.env` local : passe.
- Compilation syntaxique en mémoire des 7 fichiers Python applicatifs et de test : passe.
- `node --check tests/verifier.js` : passe.
- `node --check tests/comparer_batch_stream.js` : passe.
- `git diff --check` avant les dernières publications : passe.
- Le README a été corrigé pour utiliser `https://github.com/ludovictuekam9-hue/iot-platform.git` et ne pas présenter tous les conteneurs comme « healthy ». Le commit `a231ecd` a été poussé sur `main`.

Des contrôles d’intégration effectués avant la présente panne d’accès Docker avaient également réussi : scénario de cas limites (38 messages publiés/confirmés), 8 messages mal formés retrouvés en DLQ, doublon contrôlé neutralisé, 0 doublon de clé métier et 0 trou dans les fenêtres examinées. Ces résultats sont historiques : ils ne certifient pas l’état courant. Le compteur de fenêtres comprenait des événements tardifs injectés et ne démontrait pas à lui seul une cadence nominale durable.

## Livrables et documentation

- README : démarrage, architecture, questions de conception, API et démonstration.
- Rapport de soutenance : PDF et Word de 10 diapositives. La page de garde utilise « Ludovic Rickel TUEKAM » et indique que la date de soutenance n’est pas communiquée. Le document Word est composé d’images de diapositives, pas de texte directement éditable.
- Les chiffres de démonstration dans le support sont des résultats datés du 28 novembre 2026; ils doivent être présentés comme historiques, sauf nouvelle exécution reproductible.

## Actions restantes

1. Rétablir l’accès Docker CLI (erreur 500) et relever les journaux Spark/Kafka/Mongo sans effacer les volumes.
2. Vérifier qu’un événement récent du producteur traverse Spark et apparaît dans MongoDB; contrôler la dernière date d’événement via l’API ou mongosh.
3. Confirmer la charge CPU et l’état de santé après récupération du moteur. Éviter de conclure à un traitement sain à partir des seuls points verts de l’interface.
4. Effectuer, si le délai de rendu le permet, une journée UTC complète puis lancer/contrôler le DAG Airflow, les contrôles qualité, le backfill de trois jours et les fichiers Parquet idempotents. Aucun résultat de journée complète n’est établi ici.
5. Actualiser les chiffres du support après une nouvelle exécution, ou conserver explicitement leur date historique.

## GitHub

Le dépôt associé est `https://github.com/ludovictuekam9-hue/iot-platform`. Le dernier correctif README a été poussé par l’utilisateur. L’historique actif de `main` a été remplacé par un commit unique qui attribue explicitement l’état publié à Ludovic Rickel TUEKAM. Cela ne prétend pas réattribuer les anciens travaux : les anciennes révisions ne font plus partie de l’historique actif. GitHub peut conserver temporairement des objets inaccessibles via des liens directs ou ses caches.
