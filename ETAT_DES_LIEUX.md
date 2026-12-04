# État des lieux — Plateforme de Supervision IoT en Temps Réel

Dernière mise à jour : 4 décembre 2026, après le correctif c2d3485.

## Résumé

Le dépôt public https://github.com/ludovictuekam9-hue/iot-platform contient Compose, les Dockerfiles, le producteur Kafka, Spark Structured Streaming, MongoDB, Airflow, FastAPI, les scripts de vérification, le README et les supports PDF/Word.

Trois corrections publiées sur main dans c2d3485 répondent aux défauts observés : imports PyArrow/PyMongo différés dans le DAG, Spark limité à deux cœurs locaux, contrôles de santé Kafka/Mongo espacés de 30 secondes avec délai de 30 secondes. Docker Desktop a ensuite été redémarré par son option normale, qui précise que conteneurs et paramètres sont conservés. Aucun volume n’a été supprimé.

État vérifié : Kafka, MongoDB, Airflow et l’API étaient healthy; le producteur était actif; Spark a été reconstruit et démarré avec local[2]; kafka-init a terminé avec le code 0; le topic iot.mesures existe. L’API a renvoyé dix capteurs avec des mesures horodatées du 4 décembre à 01:58 UTC depuis le réseau Docker. Les journaux Spark confirment les micro-batches bruts et les agrégats, sans erreur persistante observée. Le point de santé Airflow avait répondu depuis Windows juste après le redémarrage. Lors du dernier contrôle, curl vers 127.0.0.1:3001 et 127.0.0.1:8080 a expiré, alors que les contrôles internes Docker indiquaient healthy. L’accès hôte aux ports publiés reste donc à rétablir.

## Corrections et constats

| Défaut constaté | Correction / résultat |
|---|---|
| Airflow dépassait son délai d’import du DAG (30 s). | Imports lourds déplacés dans les tâches; Airflow est maintenant healthy. Les tâches du DAG restent à vérifier. |
| Spark utilisait local[*], avec forte charge CPU et délais Mongo. | Conteneur reconstruit en local[2], checkpoint conservé; les logs montrent les lots bruts et agrégés, l’API renvoie des mesures récentes. |
| Sondes Kafka/Mongo échouaient sous charge. | Intervalle et timeout à 30 s, période initiale à 90 s; Kafka et Mongo sont maintenant healthy. Les volumes persistants sont restés montés. |

Au démarrage, Mongo a d’abord répondu lentement et les sondes ont expiré; il est ensuite revenu healthy. Kafka a également mis du temps à démarrer. Le producteur a signalé quelques délais de livraison avant que le broker soit prêt, puis ses journaux ont repris le compteur d’envois.

## Validations

- docker compose --env-file .env.example config --quiet : passe.
- node --check tests/verifier.js et node --check tests/comparer_batch_stream.js : passent.
- git diff --check : passe.
- Compilation syntaxique des fichiers Python modifiés : passe lors de la validation des corrections.
- Après redémarrage, docker compose ps -a montrait Kafka, MongoDB, Airflow et API healthy, producteur actif, Spark actif, kafka-init Exited (0).
- La sonde Kafka a listé iot.mesures; /health de l’API a répondu depuis le réseau Docker. Le point de santé Airflow avait répondu depuis Windows immédiatement après le redémarrage; le dernier curl vers les ports hôte 3001 et 8080 a expiré.
- /api/capteurs a renvoyé dix capteurs et des event_time récents le 4 décembre à 01:58 UTC; les logs Spark indiquent des batches bruts/agrégés jusqu’aux IDs 4375/4146. Cela confirme le trajet Kafka → Spark → MongoDB → API à cet instant.
- Spark signale néanmoins des batches plus lents que son intervalle de déclenchement de 5 s (environ 5–11 s dans les logs récents); le débit soutenu sur une journée n’est pas établi. Le port hôte de l’API a renvoyé une réponse vide; la recréation du conteneur n’a pas pu être revalidée côté Windows.
- Les contrôles d’intégration antérieurs (38 cas limites, 8 messages DLQ, doublon neutralisé, 0 doublon de clé et 0 trou dans les fenêtres examinées) sont historiques et ne certifient pas l’état courant. Les événements tardifs injectés empêchent de les présenter comme preuve d’une journée nominale complète.

Le .env local est ignoré par Git. Avant cette mise à jour, main était propre et aligné sur origin/main; seul ce rapport est ajouté au commit de documentation.

## Livrables et identité

Le README décrit le lancement, l’architecture, le traitement, l’API et la démonstration. La présentation de soutenance PDF/Word comporte 10 diapositives et affiche Ludovic Rickel TUEKAM. Ses chiffres sont datés du 28 novembre 2026 et doivent être présentés comme historiques tant qu’une exécution reproductible n’a pas été refaite. Le Word est construit à partir d’images de diapositives.

La branche main et les commits actifs vérifiés sont attribués à Ludovic Rickel TUEKAM avec l’adresse noreply du compte ludovictuekam9-hue.

## Dernières vérifications

1. Rétablir puis vérifier l’accès Windows aux ports publiés 3001 (API) et 8080 (Airflow); les deux requêtes curl ont expiré au dernier contrôle.
2. Surveiller la durée des batches Spark et confirmer que la latence reste faible pendant que le flux continue.
3. Confirmer le chargement du DAG iot_consolidation_quotidienne, puis exécuter le DAG lorsque les données d’une journée UTC complète existent et vérifier le Parquet.

Les corrections sont publiées et le trajet des données a été confirmé. Le transfert des ports hôte, la latence soutenue du traitement et l’exécution du DAG sur une journée complète restent à valider avant de déclarer l’ensemble entièrement certifié.
