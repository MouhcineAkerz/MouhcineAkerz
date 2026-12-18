<p align="center"><img src="terminal.svg" alt="Mouhcine Akerzoul, technicien spécialisé en IA à Casablanca, certifié IBM et Google. Projets : SmartWaste AI, ENERGIA PRO, Cassandra sur Azure, Hadoop." width="100%"></p>

Je construis des systèmes d'IA qui sortent de l'écran : un modèle de vision, une API, une carte électronique et des moteurs qui travaillent ensemble.

---

#### Projet phare : [SmartWaste AI](https://github.com/darkoon7/SmartWaste-AI) (avec Brahim Halali)

Une poubelle qui trie seule ses déchets en 4 catégories (plastique, papier-carton, métal, autres). Une caméra ESP32-CAM filme le déchet, un classifieur YOLO le reconnaît, puis un plateau mû par 2 servomoteurs tourne et bascule vers le bon bac.

<p align="center">
  <img src="assets/smartwaste-benne.jpg" alt="Rendu 3D de SmartWaste AI : la benne blanche avec ses 4 bacs et la tablette qui affiche « Plastique reconnu »" height="300">
  <img src="assets/smartwaste-plateau.jpg" alt="Rendu 3D en gros plan du plateau rotatif au-dessus des 4 bacs de tri" height="300">
  <br><sub>Rendus 3D de la machine</sub>
</p>

- Classifieur YOLO entraîné sur CPU : **86,4 % de précision** (F1 macro 0,864) sur 2 018 images de test, 12,7 ms par image.
- Backend FastAPI + WebSocket, machine à états, SQLite, tests pytest.
- Interface React + TypeScript avec un jumeau numérique 3D en three.js.
- Firmware ESP32 : servos pilotés par câble USB, chaque commande acquittée.
- Chaîne complète testée sur la vraie carte : caméra, IA, rotation, bascule et enregistrement du cycle.

#### [ENERGIA PRO](https://github.com/MouhcineAkerz/energia-pro) : supervision temps réel d'un parc éolien

Plateforme Big Data et IoT pour 3 éoliennes simulées, montée avec Docker.

- Pipeline événementiel : générateurs Python → MQTT (Mosquitto) → worker ETL → Redis Streams (consumer group) → MongoDB.
- Plus de 129 000 événements traités ; retard du consumer group réduit de 12 898 à 464 messages (environ 96 %).
- Agrégations MongoDB : vent moyen par heure, ratio puissance / vent, énergie quotidienne et totale par éolienne.
- Détection d'une éolienne muette et alerte physique : LED d'un ESP32-CAM pilotée par MQTT.
- Données simulées, pas un vrai parc.

<p align="center"><a href="https://github.com/MouhcineAkerz/energia-pro"><img src="assets/energia-vue-ensemble.jpg" alt="Tableau de bord ENERGIA : puissance, vent moyen et état des 3 turbines" width="85%"></a></p>

#### Autres projets

- **Cluster Cassandra sur Azure** : 3 nœuds Cassandra et 2 serveurs web Flask sur VMSS, déployés par script (`az` CLI, cloud-init). Terminé.
- **[Hadoop MapReduce en Python](https://github.com/MouhcineAkerz/big-data-labs/tree/main/hadoop)** : cluster HDFS + YARN sous Docker, 6 activités (ventes par magasin, par catégorie, maxima), résultats vérifiés par des tests. Terminé.
- **[Cluster Cassandra 3 nœuds sous Docker](https://github.com/MouhcineAkerz/big-data-labs/tree/main/cassandra)** : 3 racks, réplication et lectures en `QUORUM`.
- **Pipeline ETL** avec Talend Open Studio : extraction, nettoyage, chargement et indicateurs.

#### Compétences

`Python` `SQL` `NoSQL` `PyTorch / YOLO` `OpenCV` `FastAPI` `React` `TypeScript` `Azure` `Cassandra` `Hadoop` `MongoDB` `Redis` `MQTT` `Docker` `Talend` `Power BI` `ESP32 / Arduino` `Git`

Français, anglais, arabe.

<details>
<summary><b>In English</b></summary>

AI technician based in Casablanca (IBM and Google certified), working on computer vision, data engineering and IoT.

- **SmartWaste AI**: a bin that sorts its own waste into 4 classes. ESP32-CAM + YOLO classifier (86.4 % accuracy on 2,018 test images, 12.7 ms per image), FastAPI + WebSocket backend, React/TypeScript dashboard with a three.js digital twin, servo-driven sorting tray. Tested end to end on the real board.
- **[ENERGIA PRO](https://github.com/MouhcineAkerz/energia-pro)**: real-time monitoring of 3 simulated wind turbines. MQTT → ETL worker → Redis Streams → MongoDB, 129,000+ events processed, consumer-group lag cut by about 96 %, silent-turbine alert on an ESP32 LED.
- Also: a 3-node Cassandra cluster on Azure, [Hadoop MapReduce and a Dockerised Cassandra cluster](https://github.com/MouhcineAkerz/big-data-labs), a Talend ETL pipeline.

</details>
