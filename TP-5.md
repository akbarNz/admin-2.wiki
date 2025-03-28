# Configuration d'un serveur web nginx

## 1. Configuration de base

### 1.1 Page par défaut
La page par défaut de nginx s'affiche lorsqu'on accède au site www.l2-2.ephec-ti.be

### 1.2 Configuration
#### Dockerfile
```dockerfile
FROM nginx:latest
COPY nginx.conf /etc/nginx/nginx.conf
```

#### nginx.conf
```nginx
events {
    worker_connections 1024;
}

http {
    # Log configuration
    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';
    access_log  /var/log/nginx/access.log  main;
    error_log   /var/log/nginx/error.log warn;

    # Performance settings
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;
    client_max_body_size 10M;
    keepalive_timeout 65;

    # Main server block
    server {
        listen          80;
        server_name     www.l2-2.ephec-ti.be;
        index           index.html;
        root            /var/www/monsite/html/;
    }
}
```

### 1.3 Déploiement
```bash
docker run -d --name nginx-web-svr -p 80:80 --mount type=bind,source="$(pwd)"/monsite/html/,target=/var/www/monsite/html/ custom-nginx:latest
```

## 2. Virtual Hosting

### 2.1 Configuration du blog
Ajout dans nginx.conf:
```nginx
server {
    listen          80;
    server_name     blog.l2-2.ephec-ti.be;
    index           index.html;
    root            /var/www/monblog/html/;
}
```

**Note**: Rebuild l'image après modification du nginx.conf

### 2.2 Déploiement avec virtual hosts
```bash
docker run -d --name nginx-web-svr -p 80:80 \
    --mount type=bind,source="$(pwd)"/monsite/html/,target=/var/www/monsite/html/ \
    --mount type=bind,source="$(pwd)"/monblog/html/,target=/var/www/monblog/html/ \
    custom-nginx:latest
```

### 2.3 Configuration DNS
```
blog 3600 IN CNAME www.l2-2.ephec-ti.be. ; Alias
```

### 2.4 URLs
- Site principal: http://www.l2-2.ephec-ti.be/
- Blog: http://blog.l2-2.ephec-ti.be/

## 3. Logging
Les logs montrent les accès aux différents virtual hosts:
```
host: "blog.l2-2.ephec-ti.be"
host: "www.l2-2.ephec-ti.be"
```
