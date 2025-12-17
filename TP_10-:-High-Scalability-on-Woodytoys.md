

## 1. Architecture Micro-services

### Transformation de l'infrastructure

L'architecture monolithique a été restructurée en une approche micro-services. Cette refactorisation a conduit à la séparation de notre API principale en trois APIs indépendantes.

### Réorganisation des containers

**Architecture des fichiers pour les 3 APIs :**

```
TP09-10/
│
├── services/
│   ├── api_misc/
│   ├── api_orders/
│   ├── api_products/
│   ├── database/
│   ├── front/
│   ├── reverse-proxy/
│   ├── build_push.sh
│   └── docker-compose.yml
└── libs/
    └── ...
```

```yaml
api_misc:
  image: pasrptheoo/woody_api_misc
  restart: always
  networks:
    woody_net:
      aliases:
        - api_misc
  deploy:
    replicas: 1

api_orders:
  image: pasrptheoo/woody_api_orders
  restart: always
  networks:
    woody_net:
      aliases:
        - api_orders
  deploy:
    replicas: 1

api_products:
  image: pasrptheoo/woody_api_products
  restart: always
  networks:
    woody_net:
      aliases:
        - api_products
  deploy:
    replicas: 1
```

### Routage avec Nginx

Le reverse-proxy Nginx a été configuré avec plusieurs blocs `location` permettant d'acheminer les requêtes API vers les micro-services appropriés selon leur endpoint. Les requêtes classiques (non-API), comme l’accès aux pages web ou aux fichiers statiques, sont quant à elles transmises directement au conteneur frontend. :

```nginx
server {
  listen 8080;

  location  /api/misc {
    proxy_pass http://api_misc:5000/;
  }
  location  /api/orders {
    proxy_pass http://api_orders:5000/;
  }
  location  /api/products {
    proxy_pass http://api_products:5000/;
  }

  location  /api/ {
    proxy_pass http://api_misc:5000/;
  }

  location / {
    proxy_pass http://front:80;
    limit_rate 300k;
  }
}
```

## 2. Système de Communication Asynchrone

### Implémentation de la messagerie

Pour prévenir tout blocage de l’API lors du traitement de commandes complexes, un mécanisme de messagerie asynchrone a été mis en place en utilisant Redis en mode Pub/Sub.

Publication des messages : Chaque fois qu’une nouvelle commande est créée, le service api_orders envoie automatiquement un message.

Structure des messages : Les informations sont diffusées sur le canal orders sous forme JSON, contenant notamment l’order_id et le nom du produit concerné.

Consommation des messages : Au lancement, le service api_products initialise un thread dédié qui s’abonne au canal orders. Pour chaque message reçu, il effectue la désérialisation, applique la validation lourde via woody.make_heavy_validation, puis enregistre le résultat grâce à woody.save_order.

**Ajout du service Redis au docker-compose.yml :**

```yaml
redis:
  image: redis:latest
  networks:
    woody_net:
      aliases:
        - redis
  deploy:
    replicas: 3
```

### Implémentation technique

Nous avons utiliser Redis car l'installation de RabiitMQ etait impossible voir corrompu malgré plusieurs tentative. Même si Redis Pub/Sub ne fournit pas les mêmes garanties que RabbitMQ (notamment la persistance des messages), il fait parfaitement l’affaire dans le cadre de ce TP. L’objectif est avant tout de démontrer le passage d’un traitement synchrone à une communication asynchrone, ce que Redis permet sans difficulté.

Seuls deux modifications de code ont été nécessaires :

**Dans api_orders :** transition du traitement synchrone vers asynchrone

```python
# Configuration précédente
- process_order(order_id, product)

# Nouvelle implémentation
+ r.publish("orders", json.dumps({
+   "order_id": order_id,
+   "order":    product
+ }))
```

**Dans api_products :** création d'un listener en arrière-plan

```python
def listen_for_orders():
    pubsub = redis_client.pubsub()
    pubsub.subscribe('orders')
    for msg in pubsub.listen():
        if msg['type']=='message':
            data = json.loads(msg['data'])
            process_order(data["order_id"], data["order"])
```
## Temps apres ajout effectuer avec un time curl: 
- real    0m0.041s
- user    0m0.004s
- sys     0m0.019s

## 3. API Gateway et Sécurisation

### Protection anti-DDoS

Nginx limite chaque IP à 5 requêtes par seconde et renvoie une erreur 429 si la limite est dépassée, protégeant ainsi le service contre les surcharges et abus.

```nginx
limit_req_zone $binary_remote_addr zone=gateway:1m rate=5r/s;

limit_req zone=gateway;
limit_req_status 429;
```

### Tests de validation

**Scénario 1 : Requêtes respectant la limite (intervalle de 0.2s) :**

```bash
theocle@anzeyimavps:~/TP9_10/services/reverse-proxy$ for i in {1..10}; do   curl -s -o /dev/null -w "%{http_code}\n" -L http://localhost:8080/api/ping;  sleep 0.2;  done
200
200
200
200
200
200
200
200
200
200
```

**Scénario 2 : Requêtes dépassant la limite (intervalle de 0.1s) :**

```bash
theocle@anzeyimavps:~/TP9_10/services/reverse-proxy$ for i in {1..10}; do   curl -s -o /dev/null -w "%{http_code}\n" -L http://localhost:8080/api/ping;  sleep 0.1;  done
200
429
200
429
200
429
200
429
200
429
```