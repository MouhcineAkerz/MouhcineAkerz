<p align="center"><img src="terminal.svg" alt="Mouhcine Akerzoul, technicien spécialisé en IA à Casablanca, ouvert aux offres d'emploi. Projets : SmartWaste AI, ENERGIA PRO, Cassandra sur Azure, Hadoop." width="100%"></p>

Je construis des systèmes d'IA qui sortent de l'écran : un modèle de vision, une API, une carte électronique et des moteurs qui travaillent ensemble.

---

#### Projet phare : [SmartWaste AI](https://github.com/darkoon7/SmartWaste-AI) (avec Brahim Halali)

Une poubelle qui trie seule ses déchets en 4 catégories (plastique, papier-carton, métal, autres). Une caméra ESP32-CAM filme le déchet, un classifieur YOLO le reconnaît, puis un plateau mû par 2 servomoteurs tourne et bascule vers le bon bac.

- Classifieur YOLO entraîné sur CPU : **86,4 % de précision** (F1 macro 0,864) sur 2 018 images de test, 12,7 ms par image.
- Backend FastAPI + WebSocket, machine à états, SQLite, tests pytest.
- Interface React + TypeScript avec un jumeau numérique 3D en three.js.
- Firmware ESP32 : servos pilotés par câble USB, chaque commande acquittée.
- Chaîne complète testée sur la vraie carte : caméra, IA, rotation, bascule et enregistrement du cycle.

#### ENERGIA PRO : supervision temps réel d'un parc éolien

Plateforme Big Data et IoT pour 3 éoliennes simulées, montée avec Docker.

- Pipeline événementiel : générateurs Python → MQTT (Mosquitto) → worker ETL → Redis Streams (consumer group) → MongoDB.
- Plus de 129 000 événements traités ; retard du consumer group réduit de 12 898 à 464 messages (environ 96 %).
- Agrégations MongoDB : vent moyen par heure, ratio puissance / vent, énergie quotidienne et totale par éolienne.
- Détection d'une éolienne muette et alerte physique : LED d'un ESP32-CAM pilotée par MQTT.
- Données simulées, pas un vrai parc.

#### Autres projets

- **Cluster Cassandra sur Azure** : 3 nœuds Cassandra et 2 serveurs web Flask sur VMSS, déployés par script (`az` CLI, cloud-init). Terminé.
- **Hadoop MapReduce en Python** : HDFS, mappers et reducers pour agréger des ventes par catégorie et trouver les maxima. Terminé.
- **Pipeline ETL** avec Talend Open Studio : extraction, nettoyage, chargement et indicateurs.

#### Compétences

`Python` `SQL` `NoSQL` `PyTorch / YOLO` `OpenCV` `FastAPI` `React` `TypeScript` `Azure` `Cassandra` `Hadoop` `MongoDB` `Redis` `MQTT` `Docker` `Talend` `Power BI` `ESP32 / Arduino` `Git`

Français, anglais, arabe.
