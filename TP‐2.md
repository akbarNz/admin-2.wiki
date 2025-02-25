# TP2

**Noms des auteurs :** Zebiri Saad, Nzeyimana Akbar
**Date de réalisation :** 19/02/2025  

---

## 1. Gestion des volumes Docker

Les volumes Docker servent à conserver des données au-delà du cycle de vie des containers.

### Commandes essentielles :
- `docker volume create nom_du_volume` : permet de créer un nouveau volume.
- `docker volume ls` : affiche la liste des volumes existants.
- `docker run -v nom_du_volume:/chemin/dans/le/container image` : attache un volume à un container.
- `docker volume inspect nom_du_volume` : affiche les informations détaillées du volume.
- `docker volume rm nom_du_volume` : supprime le volume spécifié.

### Types de stockage :

- **Volumes Docker :**
  - Gérés automatiquement par Docker et stockés dans `/var/lib/docker/volumes`.
  - Conçus pour la persistance indépendante de l’hôte avec des performances optimisées.

- **Bind mounts :**
  - Permettent d'associer un répertoire précis de l’hôte à un container.
  - Très utiles en environnement de développement, mais potentiellement moins sécurisés et moins portables.

---

## 2. Les réseaux Docker

### 2.1. Réseau par défaut
Chaque container possède une interface réseau avec une adresse IP attribuée automatiquement. Ces informations sont disponibles via :

```bash
docker inspect nom_du_container
ip addr  # exécutée à l'intérieur du container (nécessite iproute2)
```

- Communication entre containers possible seulement via leurs adresses IP.
- Par défaut, Docker n'offre pas la résolution DNS entre containers sur ce réseau.
- Généralement, les containers ont un accès Internet grâce au mode bridge et à la passerelle NAT Docker, vérifiable avec `ping 8.8.8.8`.

**Points forts :** configuration automatique et simplicité.  
**Points faibles :** Pas de résolution de noms, contrôle limité des règles de communication.

### 2.2. Réseaux personnalisés
Créer un réseau personnalisé améliore l’isolation et la communication inter-container.

Création et vérification :
```bash
docker network create my-net
docker network ls
docker network inspect my-net
```

- Autorise la résolution DNS automatique entre containers appartenant au même réseau.
- Offre une sécurité accrue, une isolation des services et un meilleur contrôle des règles de communication, mais requiert une configuration manuelle plus poussée.

---

## 3. Docker Compose
Docker Compose simplifie la gestion et l’orchestration des containers via un fichier `docker-compose.yaml` décrivant clairement les services, volumes et réseaux.

Commandes essentielles :
```bash
docker-compose up -d  # Lancement des services en arrière-plan
docker-compose down   # Arrêt et nettoyage des ressources
```

- Les ressources créées (containers, réseaux, volumes) portent en préfixe le nom du projet défini dans `docker-compose.yaml`.

---

## 4. Exercices récapitulatifs

### 4.1. Mise en application simple

Infrastructure mise en œuvre avec le fichier `docker-compose.yaml`.

Validation effectuée grâce aux commandes :
- `docker volume ls`
- `docker network ls` et `docker network inspect`
- `docker ps`
- `docker exec -it containerA ping containerB`

Des captures d’écran ont été prises pour prouver l’installation correcte.

---

### 4.2. Exemple issu du cours théorique

Cette infrastructure utilise à la fois des volumes Docker et des bind mounts :

- **Serveur web (Nginx)** : bind mount (`./src:/app`), accessible sur le port 3000.
- **Base de données (MySQL)** : utilise un volume Docker (`db-data`) pour stocker les données persistantes et une variable d’environnement pour configurer le mot de passe root.

Vérifications réalisées :
```bash
docker-compose up -d
docker volume inspect db-data
docker exec -it app-web-exemple-db-1 mysql -u root -p  # puis exécuter SHOW DATABASES;
curl localhost:3000
```

Captures d’écran prises comme preuve.

---

## 4.3. Exemple du tutoriel Docker
Mise en œuvre d'une application Python avec Flask utilisant Redis comme cache via Docker Compose.

Observations clés :
- Configuration centralisée dans `docker-compose.yaml`.
- Communication Flask ↔ Redis via le réseau Docker.
- Mise en cache Redis pour optimiser les performances d’une architecture microservices.

Nettoyage effectué à la fin :
```bash
docker-compose down
```

