# Config du projet

L’objectif du projet est de déployer une architecture multi‑conteneurs avec Docker Compose.
Elle inclut :

Deux serveurs web Nginx (web1 et web2), chacun exposant un site statique différent.

Un load balancer Nginx, configuré via loadbalancer.conf, qui répartit les requêtes entre web1 et web2.

Une base de données PostgreSQL, persistée via un volume Docker.

Un conteneur Restic, destiné à effectuer des sauvegardes du volume de la base de données.

Un script de simulation de panne (panne.sh), permettant d’arrêter puis redémarrer web1 pour tester la tolérance aux pannes.

Cette architecture permet de démontrer la mise en place d’un load balancing, la persistance des données, et la gestion de la haute disponibilité.


### Docker Compose :

```
version: '3.9'

services:
  web1:
    image: nginx
    container_name: web1
    volumes:
      - ./web1:/usr/share/nginx/html
    ports:
      - "8081:80"

  web2:
    image: nginx
    container_name: web2
    volumes:
      - ./web2:/usr/share/nginx/html
    ports:
      - "8082:80"

  db:
    image: postgres
    container_name: db
    environment:
      POSTGRES_PASSWORD: password
      POSTGRES_USER: user
      POSTGRES_DB: projet
    ports:
      - "5432:5432"
    volumes:
      - dbdata:/var/lib/postgresql

  backup:
    image: restic/restic
    container_name: backup
    environment:
      RESTIC_PASSWORD: "backup123"
    volumes:
      - ./backup:/backup
      - dbdata:/data
    entrypoint: ["sh", "-c", "echo '0 * * * * restic backup /data --repo /backup' | crond -f -L /dev/stdout"]

  loadbalancer:
    image: nginx
    container_name: loadbalancer
    ports:
      - "8080:80"
    volumes:
      - ./loadbalancer.conf:/etc/nginx/nginx.conf

volumes:
  dbdata:
```

### Load Balancer Conf :

```
gabriel@WIN-D52PPDAKV0F:~/projet-conteneurisation$ cat loadbalancer.conf
events {}

http {
  upstream backend {
    server web1:80;
    server web2:80;
  }

  server {
    listen 80;

    location / {
      proxy_pass http://backend;
    }
  }
}
```

### Script Panne :

```
gabriel@WIN-D52PPDAKV0F:~/projet-conteneurisation$ cat panne.sh
#!/bin/bash

echo "[SIMULATION] Arrêt du serveur web1..."
docker stop web1

sleep 5

echo "[SIMULATION] Redémarrage du serveur web1..."
docker start web1

echo "[OK] Simulation de panne terminée."
gabriel@WIN-D52PPDAKV0F:~/projet-conteneurisation$
```


### docker ps de tout les conteneurs : 

```
gabriel@WIN-D52PPDAKV0F:~/projet-conteneurisation$ docker ps
CONTAINER ID   IMAGE           COMMAND                  CREATED          STATUS          PORTS                                         NAMES
ba2fc2038e36   nginx           "/docker-entrypoint.…"   3 seconds ago    Up 2 seconds    0.0.0.0:8080->80/tcp, [::]:8080->80/tcp       loadbalancer
1ef3a911c88d   nginx           "/docker-entrypoint.…"   3 seconds ago    Up 2 seconds    0.0.0.0:8081->80/tcp, [::]:8081->80/tcp       web1
81e311b0298e   nginx           "/docker-entrypoint.…"   3 seconds ago    Up 2 seconds    0.0.0.0:8082->80/tcp, [::]:8082->80/tcp       web2
1f43a89f6817   restic/restic   "sleep infinity"         3 seconds ago    Up 2 seconds                                                  backup
ea7b0f0f73fc   postgres        "docker-entrypoint.s…"   35 minutes ago   Up 35 minutes   0.0.0.0:5432->5432/tcp, [::]:5432->5432/tcp   db
gabriel@WIN-D52PPDAKV0F:~/projet-conteneurisation$
```


