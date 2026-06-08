



# 1. Lancer l’infrastructure

```
gabriel@WIN-D52PPDAKV0F:~/projet-conteneurisation/web1$ docker compose up -d
WARN[0000] /home/gabriel/projet-conteneurisation/docker-compose.yml: the attribute `version` is obsolete, it will be ignored, please remove it to avoid potential confusion
[+] up 5/5
 ✔ Container db           Running                                       0.0s
 ✔ Container loadbalancer Running                                       0.0s
 ✔ Container web1         Running                                       0.0s
 ✔ Container backup       Running                                       0.0s
 ✔ Container web2         Running                                       0.0s
gabriel@WIN-D52PPDAKV0F:~/projet-conteneurisation/web1$ docker ps
CONTAINER ID   IMAGE           COMMAND                  CREATED        STATUS        PORTS                                         NAMES
ba2fc2038e36   nginx           "/docker-entrypoint.…"   11 hours ago   Up 11 hours   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp       loadbalancer
1ef3a911c88d   nginx           "/docker-entrypoint.…"   11 hours ago   Up 11 hours   0.0.0.0:8081->80/tcp, [::]:8081->80/tcp       web1
81e311b0298e   nginx           "/docker-entrypoint.…"   11 hours ago   Up 11 hours   0.0.0.0:8082->80/tcp, [::]:8082->80/tcp       web2
1f43a89f6817   restic/restic   "sleep infinity"         11 hours ago   Up 11 hours                                                 backup
ea7b0f0f73fc   postgres        "docker-entrypoint.s…"   12 hours ago   Up 12 hours   0.0.0.0:5432->5432/tcp, [::]:5432->5432/tcp   db
gabriel@WIN-D52PPDAKV0F:~/projet-conteneurisation/web1$
```


# 2. Tester les serveurs web individuellement


Web1 :

```
gabriel@WIN-D52PPDAKV0F:~/projet-conteneurisation/web1$ curl http://localhost:8081
<h1>Serveur Web 1</h1>
```

Web2 : 

```
gabriel@WIN-D52PPDAKV0F:~/projet-conteneurisation/web1$ curl http://localhost:8082
<h1>Serveur Web 2</h1>
```

# 3. Tester le load balancer


```
gabriel@WIN-D52PPDAKV0F:/mnt/c/Users/gabri$ for i in {1..10}; do curl -s http://localhost:8080; echo; done
<h1>Serveur Web 2</h1>

<h1>Serveur Web 1</h1>

<h1>Serveur Web 2</h1>

<h1>Serveur Web 1</h1>

<h1>Serveur Web 2</h1>

<h1>Serveur Web 1</h1>

<h1>Serveur Web 2</h1>

<h1>Serveur Web 1</h1>

<h1>Serveur Web 2</h1>

<h1>Serveur Web 1</h1>
```


# 4. Sauvegarde Restic 

```
gabriel@WIN-D52PPDAKV0F:~/projet-conteneurisation$ docker exec backup restic backup /data --repo /backup
using parent snapshot 63fcf81b

Files:           0 new,     5 changed,  1274 unmodified
Dirs:            0 new,     9 changed,    21 unmodified
Added to the repository: 666.382 KiB (92.633 KiB stored)

processed 1279 files, 62.623 MiB in 0:00
snapshot c793ca01 saved
```

```
gabriel@WIN-D52PPDAKV0F:~/projet-conteneurisation$ docker exec -it db psql -U user -d projet -c "INSERT INTO test (nom, valeur) VALUES ('avant_panne', 'test_valeur');"
INSERT 0 1
```


```
gabriel@WIN-D52PPDAKV0F:~/projet-conteneurisation$ docker exec -it db psql -U user -d projet -c "SELECT * FROM test;"
     nom     |   valeur
-------------+-------------
 avant_panne |
 avant_panne |
 avant_panne | test_valeur
(3 rows)
```


# 5. Simulation Panne 


On lance dans une vm : 

```
gabriel@WIN-D52PPDAKV0F:~/projet-conteneurisation$ ./panne.sh
[SIMULATION] Arrêt du serveur web1...
web1
[SIMULATION] Redémarrage du serveur web1...
web1
[OK] Simulation de panne terminée.
```

Avant qu'elle ne se termine, dans une autre vm on lance :

```
gabriel@WIN-D52PPDAKV0F:/mnt/c/Users/gabri$ date +%s; while ! curl -s http://localhost:8080 >/dev/null; do sleep 1; done; date +%s
1780895693
1780895696
```

On sait que le RTO dure 3 secondes maintenant.


# 6. Simulation panne de Base de données 


```
gabriel@WIN-D52PPDAKV0F:~/projet-conteneurisation$ docker exec -it db psql -U user -d projet -c \
"INSERT INTO test (nom, valeur) VALUES ('avant_panne', 'restic_test');"
INSERT 0 1
```

```
gabriel@WIN-D52PPDAKV0F:~/projet-conteneurisation$ docker exec -it db psql -U user -d projet -c "SELECT * FROM test;"
     nom     |      valeur
-------------+------------------
 Gabriel     | avant_sauvegarde
 avant_panne | test_valeur
 avant_panne | restic_test
(3 rows)
```

```
gabriel@WIN-D52PPDAKV0F:~/projet-conteneurisation$ docker exec backup restic backup /data --repo /backup
using parent snapshot c793ca01

Files:         304 new,     8 changed,   967 unmodified
Dirs:            1 new,     8 changed,    21 unmodified
Added to the repository: 21.764 MiB (3.779 MiB stored)

processed 1279 files, 62.600 MiB in 0:01
snapshot de932ed7 saved
```

```
gabriel@WIN-D52PPDAKV0F:~/projet-conteneurisation$ docker compose down
docker volume rm projet-conteneurisation_dbdata
docker compose up -d
WARN[0000] /home/gabriel/projet-conteneurisation/docker-compose.yml: the attribute `version` is obsolete, it will be ignored, please remove it to avoid potential confusion
[+] down 6/6
 ✔ Container db                            Removed                      0.9s
 ✔ Container backup                        Removed                     10.6s
 ✔ Container loadbalancer                  Removed                      1.1s
 ✔ Container web1                          Removed                      0.9s
 ✔ Container web2                          Removed                      1.1s
 ✔ Network projet-conteneurisation_default Removed                      0.3s
projet-conteneurisation_dbdata
WARN[0000] /home/gabriel/projet-conteneurisation/docker-compose.yml: the attribute `version` is obsolete, it will be ignored, please remove it to avoid potential confusion
[+] up 7/7
 ✔ Network projet-conteneurisation_default Created                      0.1s
 ✔ Volume projet-conteneurisation_dbdata   Created                      0.0s
 ✔ Container db                            Started                      1.1s
 ✔ Container loadbalancer                  Started                      1.0s
 ✔ Container backup                        Started                      1.1s
 ✔ Container web2                          Started                      1.0s
 ✔ Container web1                          Started                      1.1s
```

```
gabriel@WIN-D52PPDAKV0F:~/projet-conteneurisation$ docker exec -it backup sh
/ # restic restore latest --repo /backup --target /restore
repository cc14a1b5 opened (version 2, compression level auto)
created new cache in /root/.cache/restic
[0:00] 100.00%  8 / 8 index files loaded
restoring snapshot de932ed7 of [/data] at 2026-06-08 06:45:10.193745008 +0000 UTC by root@1f43a89f6817 to /restore
Summary: Restored 1309 files/dirs (62.600 MiB) in 0:00
/ # exit
```

```
gabriel@WIN-D52PPDAKV0F:~/projet-conteneurisation$ docker exec -it backup sh -c "cp -r /restore/data/* /data/"
```

```
gabriel@WIN-D52PPDAKV0F:~/projet-conteneurisation$ docker exec -it backup sh -c "chown -R 999:999 /data"
```


```
gabriel@WIN-D52PPDAKV0F:~/projet-conteneurisation$ docker stop db
db
```

```
gabriel@WIN-D52PPDAKV0F:~/projet-conteneurisation$ docker exec -it backup sh -c "rm -rf /data/*"
docker exec -it backup sh -c "cp -r /restore/data/* /data/"
docker exec -it backup sh -c "chown -R 999:999 /data"
```

```
gabriel@WIN-D52PPDAKV0F:~/projet-conteneurisation$ docker start db
db
```

```
gabriel@WIN-D52PPDAKV0F:~/projet-conteneurisation$ docker exec -it db psql -U user -d projet -c "SELECT * FROM test;"
     nom     |      valeur
-------------+------------------
 Gabriel     | avant_sauvegarde
 avant_panne | test_valeur
 avant_panne | restic_test
(3 rows)
```