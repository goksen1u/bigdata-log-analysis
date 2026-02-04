# Architecture distribuée pour l’analyse de logs web

Projet réalisé dans le cadre du Master 2 Sciences des Données (IDMC).

##  Objectif
Mettre en place une architecture Big Data distribuée permettant :
- le stockage de logs web dans HDFS
- des traitements batch et streaming avec Apache Spark
- la persistance des résultats dans MongoDB
- la visualisation via Mongo Express

##  Architecture
- Docker Compose
- HDFS (NameNode / DataNode)
- Apache Spark (Master / Worker)
- MongoDB
- Mongo Express

##  Traitements implémentés
### Batch
- Top 10 des produits les plus consultés
- Répartition des codes HTTP

### Streaming
- Détection des erreurs HTTP 404 / 500 en temps réel
- Fenêtres glissantes et watermark

## Lancement
```bash
docker compose up -d

