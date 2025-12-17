<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Documentation WoodyToys - Déploiement Docker Swarm</h1>
<h2>1. Nouveau service Web pour WoodyToys avec Docker Stack</h2>
<h3>1.1 Découverte du service Web</h3>
<h4>Pourquoi la directive <code>build</code> ne convient-elle pas dans le contexte Docker Swarm ?</h4>
<p>La directive <code>build</code> permet de construire une image à partir de fichiers sources locaux. Cette approche fonctionne parfaitement en environnement de développement, mais présente des limitations majeures avec Docker Swarm :</p>
<ul>
<li><strong>Contexte de build distribué</strong> : En Swarm, les nœuds du cluster ne partagent pas le contexte de build, donc ils ne peuvent pas construire d'images localement</li>
<li><strong>Images pré-construites requises</strong> : Swarm nécessite des images déjà construites et disponibles sur un registre (Docker Hub, registre privé, etc.)</li>
<li><strong>Solution</strong> : Il faut remplacer <code>build</code> par <code>image</code> et publier l'image avant le déploiement</li>
</ul>
<h4>Flux de données du système</h4>
<img width="967" height="334" alt="image" src="https://github.com/user-attachments/assets/2c5eae21-d460-4bdb-9f57-2844f47f0228" />
<p><strong>Description des flux :</strong></p>
<ol>
<li><strong>Client Web → Frontend</strong> : Le client envoie des requêtes HTTP au frontend Nginx. Le frontend affiche l'interface utilisateur et communique avec l'API</li>
<li><strong>Frontend → API Backend</strong> : Le frontend envoie des requêtes à l'API pour récupérer/modifier des données. L'API traite les requêtes et renvoie des réponses (JSON)</li>
<li><strong>API Backend → Base de données</strong> : L'API interroge la DB Postgres pour récupérer/stocker des données (requêtes SQL)</li>
<li><strong>API Backend → Cache Redis</strong> : Afin d'optimiser les performances, l'API vérifie si les données demandées sont présentes dans le cache Redis avant d'interroger la DB</li>
</ol>
<h3>1.2 Déploiement sur Swarm</h3>
<h4>Adaptation du service</h4>
<p><strong>Modifications du docker-compose.yml :</strong></p>
<ul>
<li>Remplacement des directives <code>build</code> par <code>image</code> avec les références aux images publiées sur Docker Hub</li>
<li>Ajout de la directive <code>deploy</code> avec la configuration des replicas pour chaque service</li>
<li>Configuration des réseaux pour la communication inter-services</li>
</ul>
<h4>Script de build et push des images</h4>
<pre><code class="language-bash">#!/bin/bash

set -e

default_version="16"
version=${1:-"$default_version"}

# Build et tag des images
docker build -t pasrptheoo/woody_api_misc:"$version" api_misc
docker tag pasrptheoo/woody_api_misc:"$version" pasrptheoo/woody_api_misc:latest

docker build -t pasrptheoo/woody_api_orders:"$version" api_orders
docker tag pasrptheoo/woody_api_orders:"$version" pasrptheoo/woody_api_orders:latest

docker build -t pasrptheoo/woody_api_products:"$version" api_products
docker tag pasrptheoo/woody_api_products:"$version" pasrptheoo/woody_api_products:latest

docker build -t pasrptheoo/woody_rp:"$version" reverse-proxy
docker tag pasrptheoo/woody_rp:"$version" pasrptheoo/woody_rp:latest

docker build -t pasrptheoo/woody_database:"$version" database
docker tag pasrptheoo/woody_database:"$version" pasrptheoo/woody_database:latest

docker build -t pasrptheoo/woody_front:"$version" front
docker tag pasrptheoo/woody_front:"$version" pasrptheoo/woody_front:latest

# Push des images
docker push pasrptheoo/woody_api_products:"$version"
docker push pasrptheoo/woody_api_products:latest

docker push pasrptheoo/woody_api_orders:"$version"
docker push pasrptheoo/woody_api_orders:latest

docker push pasrptheoo/woody_api_misc:"$version"
docker push pasrptheoo/woody_api_misc:latest

docker push pasrptheoo/woody_rp:"$version"
docker push pasrptheoo/woody_rp:latest

docker push pasrptheoo/woody_front:"$version"
docker push pasrptheoo/woody_front:latest

docker push pasrptheoo/woody_database:"$version"
docker push pasrptheoo/woody_database:latest
</code></pre>
<h4>Commande de déploiement</h4>
<pre><code class="language-bash">docker stack deploy -c docker-compose.yml woodytoys
</code></pre>
<h3>1.3 Observations et analyses des limitations</h3>
<h4>Analyse des performances</h4>
<p><strong>Problème identifié :</strong> Chargement lent dû à une image volumineuse (5.0 MB) observé via les DevTools du navigateur.</p>
<p><strong>Méthode de mesure :</strong> Utilisation de la commande <code>time wget -r</code> pour mesurer les performances de téléchargement 👍 :</p>
<ul>
<li>`time` : mesure le temps total d'exécution</li>
<li>`wget` : télécharge le site</li>
<li>`-r` : télécharge récursivement toutes les ressources (page, images, CSS, JS, …)</li>
</ul>
<p><strong>Résultats initiaux :</strong></p>
<ul>
<li>Temps total : 16s</li>
<li>Fichiers téléchargés : 2 fichiers, 4.8M</li>
<li>Débit : 307 KB/s</li>
</ul>
<h4>Campagne de mesure</h4>
<p><strong>Méthodologie :</strong></p>
<ul>
<li>Utilisation de <code>time wget -r</code> pour des mesures reproductibles</li>
<li>Tests avant et après modifications du nombre de répliques</li>
<li>Configurations testées : 1, 2, et 3 répliques pour les services API et Frontend</li>
<li>Enregistrement du temps total, nombre de fichiers et taille téléchargée</li>
</ul>
<h4>Résultats comparatifs</h4>

Configuration | Temps réel | Temps utilisateur | Temps système | Débit
-- | -- | -- | -- | --
1 replica | 19.141s | 0.032s | 0.068s | 307 KB/s
2 replicas | 19.115s | 0.026s | 0.066s | 307 KB/s
3 replicas | 19.127s | 0.029s | 0.067s | 307 KB/s


<h4>Analyse critique</h4>
<p><strong>L'augmentation du nombre de répliques ne résout pas les problèmes de performance.</strong> Les différences observées sont négligeables et restent dans la marge d'erreur des mesures.</p>
<p><strong>Limitations des tests :</strong></p>
<ul>
<li>Le goulot d'étranglement principal est la taille de l'image (4.8M)</li>
<li>Les répliques n'améliorent pas le débit de téléchargement d'un fichier statique</li>
<li>Les conditions de test ne représentent pas une charge réelle avec plusieurs utilisateurs simultanés</li>
</ul>
<h3>1.4 Améliorations possibles au niveau Docker Swarm</h3>
<p><strong>Au-delà des répliques, plusieurs optimisations sont possibles :</strong></p>
<h4>Health Checks pour l'API</h4>
<pre><code class="language-yaml">healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:5000/api/ping"]
  interval: 30s
  timeout: 10s
  retries: 3
</code></pre>
<ul>
<li>Vérification automatique du bon fonctionnement de l'API</li>
<li>Redémarrage automatique en cas de dysfonctionnement</li>
<li>Amélioration de la disponibilité du service</li>
</ul>
<h4>Contraintes de placement pour la base de données</h4>
<pre><code class="language-yaml">deploy:
  placement:
    constraints:
      - node.labels.storage == ssd
      - node.role == manager
</code></pre>
<ul>
<li>Assure que la DB est déployée sur un nœud avec des ressources adéquates</li>
<li>Améliore la stabilité et les performances de stockage</li>
</ul>
<h2>2. Mise en place d'un cache Redis</h2>
<h3>2.1 Configuration du service Redis</h3>
<h4>Ajout dans docker-compose.yml</h4>
<pre><code class="language-yaml">redis:
  image: redis:latest
  networks:
    woody_net:
      aliases:
        - redis
  deploy:
    replicas: 3
</code></pre>
<h3>2.2 Adaptation du code backend Flask</h3>
<pre><code class="language-python">from flask import Flask, request
from flask_cors import CORS
import redis
import woody

app = Flask('my_api')
cors = CORS(app)

r = redis.Redis(host='redis', port=6379, db=0)

@app.get('/api/ping')
def ping():
    return 'ping'
</code></pre>
<h3>2.3 Mesures de performances avec cache</h3>
<h4>Résultats comparatifs</h4>
<p><strong>Sans cache (première requête) :</strong></p>
<pre><code>real    0m18.151s
user    0m0.001s
sys     0m0.010s
</code></pre>
<p><strong>Avec cache (requête suivante) :</strong></p>
<pre><code>real    0m3.090s
user    0m0.011s
sys     0m0.000s
</code></pre>
<h2>3. CDN (Content Delivery Network)</h2>
<h3>3.1 Mise en œuvre</h3>
<p><strong>Note :</strong> La mise en place d'un CDN n'a pas été réalisée dans le cadre de ce projet pour des raisons budgétaires (refus d'utiliser une carte bancaire pour ce cours).</p>
<h3>3.2 Bénéfices théoriques d'un CDN</h3>
<h4>Avantages attendus</h4>
<ul>
<li><strong>Réduction du temps de chargement</strong> : Distribution géographique des ressources</li>
<li><strong>Décharge du serveur frontend</strong> : Les ressources statiques sont servies par le CDN</li>
<li><strong>Meilleure réactivité de l'application</strong> : Latence réduite grâce à la proximité géographique</li>
<li><strong>Scalabilité améliorée</strong> : Gestion automatique des pics de trafic</li>
<li><strong>Haute disponibilité</strong> : grâce à la réplication mondiale, une panne locale n’empêche pas l’accès aux ressources.</li>
</ul>
<h4>Conclusion</h4>
<p>L'utilisation d'un CDN est une solution efficace pour améliorer les performances des ressources statiques, complétant les autres optimisations mises en place (répliques et cache Redis).</p>
<h2>4. Optimisation de la base de données</h2>
<h3>4.1 Solution recommandée : Réplication Master-Slave</h3>
<h4>Description</h4>
<p>Configuration d'une base de données principale (Master) qui gère toutes les opérations d'écriture, et une ou plusieurs bases de données secondaires (Slaves) qui sont des copies synchronisées du Master et qui gèrent les opérations de lecture.</p>
<h4>Avantages</h4>
<ul>
<li><strong>Répartition de charge</strong> : Séparation des opérations de lecture et d'écriture</li>
<li><strong>Amélioration des performances</strong> : Les requêtes de lecture sont distribuées sur plusieurs serveurs</li>
<li><strong>Haute disponibilité</strong> : Haute disponibilité : si le Master tombe, les lectures restent possibles sur les Slaves, et avec un mécanisme de failover un Slave peut être promu Master pour rétablir aussi les écritures.</li>
<li><strong>Scalabilité horizontale</strong> : possibilité d’ajouter facilement de nouveaux Slaves pour absorber davantage de requêtes de lecture et mieux supporter la montée en charge.</li>
</ul>
<h4>Inconvénients</h4>
<ul>
<li><strong>Complexité de configuration</strong> : Mise en place et maintenance plus complexes</li>
<li><strong>Latence de synchronisation</strong> : délai, généralement très court mais parfois perceptible en cas de charge, entre l’écriture d’une donnée sur le Master et sa disponibilité en lecture sur les Slaves.</li>
<li><strong>Coût infrastructure</strong> : Nécessite des ressources supplémentaires</li>
</ul>
<h4>Particularités</h4>
<ul>
<li><strong>Cohérence éventuelle</strong> : Les données peuvent être temporairement incohérentes entre Master et Slaves</li>
<li><strong>Gestion des pannes</strong> : Nécessite une stratégie de basculement (failover) en cas de panne du Master, afin qu’un des esclaves soit promu en Master pour continuer les opérations d’écriture.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>