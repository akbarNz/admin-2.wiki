# TP2

**Noms des auteurs :** Zebiri Saad, Nzeyimana Akbar
**Date de réalisation :** 19/02/2025  

---

## 1. Les volumes Docker

Les volumes Docker permettent de stocker des données persistantes indépendamment du cycle de vie des containers.

### Les principales commandes utilisées :
```bash
docker volume create nom_du_volume  # Créer un volume
docker volume ls                    # Lister les volumes existants
docker run -v nom_du_volume:/chemin/dans/le/container image  # Monter un volume
docker volume inspect nom_du_volume  # Voir les détails du volume
docker volume rm nom_du_volume       # Supprimer un volume
```

### Types de stockage pour les volumes :
- **Volumes Docker :** Stockés dans `/var/lib/docker/volumes`, ils sont optimisés pour la persistance des données.
- **Bind mounts :** Montent un répertoire de l’hôte dans un container. Utile en dev, mais moins sécurisé.

---

## 2. Les réseaux Docker

### 2.1 Réseau par défaut
- Chaque container a une interface réseau et une IP visible avec :
```bash
docker inspect nom_du_container
ip addr  # Depuis le container (nécessite iproute2)
```
- Les containers en mode bridge peuvent communiquer via leur adresse IP.
- Accès Internet si bien configuré (test : `ping 8.8.8.8`).

**Avantages :** Simple, automatique.  
**Inconvénients :** Pas de résolution DNS entre containers, peu de contrôle.

### 2.2 Réseaux définis par l'utilisateur
Créer un réseau utilisateur pour une meilleure communication et isolation :
```bash
docker network create my-net
docker network ls
docker network inspect my-net
```

- Permet la résolution DNS automatique entre containers du même réseau.
- Plus de flexibilité, sécurité et isolation.
- Nécessite une configuration explicite et une gestion des dépendances.

---

## 3. Docker Compose

Docker Compose permet d’orchestrer plusieurs containers via un fichier `docker-compose.yaml`.

### Commandes essentielles :
```bash
docker-compose up -d  # Démarrer les services
docker-compose down   # Arrêter et supprimer les services
```

- Tous les objets créés (containers, réseaux, volumes) sont préfixés par le nom du projet défini dans `docker-compose.yaml`.

---

## 4. Exercices récapitulatifs

### 4.1 Mise en application simple
Infrastructure créée avec `docker-compose.yaml`. 

**Validation :**
```bash
docker volume ls  # Vérifier les volumes
docker network ls  # Voir les réseaux
docker network inspect my-net  # Inspecter le réseau
docker ps  # Lister les containers actifs
docker exec -it containerA ping containerB  # Tester la communication
```
Captures d’écran réalisées pour validation.

---

### 4.2 Exemple du cours théorique
Infrastructure composée de :
- **Serveur web (Nginx)** exposé sur le port `3000` (bind mount `./src:/app`).
- **Base de données (MySQL)** avec un volume Docker pour la persistance (`db-data`).

**Tests réalisés :**
```bash
docker-compose up -d
docker volume inspect db-data  # Vérifier la persistance
docker exec -it app-web-exemple-db-1 mysql -u root -p  # Tester MySQL
SHOW DATABASES;
curl localhost:3000  # Tester le serveur web
```
Captures d’écran prises en preuve.

---

### 4.3 Exemple du tutoriel Docker
Application Flask avec Redis pour le cache, orchestrée par Docker Compose.

- Containers définis dans `docker-compose.yaml`.
- Communication Flask ↔ Redis via réseau Docker.
- Architecture microservices avec optimisation par cache Redis.

**Nettoyage de l’infrastructure :**
```bash
docker-compose down
```

