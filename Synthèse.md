# Synthèse du projet

L’infrastructure finale repose sur 5 conteneurs Docker interconnectés :

web1 : serveur Nginx affichant “Serveur Web 1”

web2 : serveur Nginx affichant “Serveur Web 2”

loadbalancer : Nginx configuré en reverse proxy, répartissant la charge entre web1 et web2

db : base PostgreSQL contenant la table test(nom, valeur)

backup : serveur de sauvegarde utilisant Restic

L’ensemble est orchestré via docker-compose, ce qui permet un déploiement reproductible et cohérent.

```
             ┌──────────────┐
             │ loadbalancer │
             └───────┬──────┘
         ┌───────────┴───────────┐
         │                       │
   ┌────────────┐         ┌────────────┐
   │   web1     │         │   web2     │
   └────────────┘         └────────────┘

             ┌──────────────┐
             │     db       │
             └──────────────┘

             ┌──────────────┐
             │   backup     │
             └──────────────┘
```

Objectif atteint :  
→ Deux serveurs web fonctionnels
→ Une base de données opérationnelle
→ Un load balancer assurant la résilience
→ Un serveur de sauvegarde isolé et sécurisé

# Stratégie de sauvegarde
La sauvegarde repose sur deux mécanismes complémentaires :

## 1. Sauvegarde des fichiers (Restic)
Restic est installé dans le conteneur backup

Le dépôt est chiffré

Les sauvegardes sont envoyées via SSH

Le volume /data (incluant les fichiers critiques) est sauvegardé régulièrement

## 2. Sauvegarde logique de la base (pg_dump)
Un dump PostgreSQL (backup.sql) est généré manuellement ou automatiquement

Ce dump contient l’intégralité de la structure et des données de la base

Il permet une restauration complète en cas de perte totale de la base

Objectif atteint :  
→ Sauvegardes chiffrées
→ Transfert sécurisé
→ Données restaurables à tout moment

## Mécanisme de résilience

La résilience est assurée par un load balancer Nginx configuré en reverse proxy :

Répartition du trafic entre web1 et web2

Si web1 tombe, web2 continue de répondre

Le service reste disponible malgré une panne d’un serveur web

Test réalisé :

Arrêt volontaire de web1 via panne.sh

Le service sur http://localhost:8080 reste accessible

Le basculement est automatique

Résultat :  
→ Résilience validée
→ Pas d’interruption visible pour l’utilisateur

# Tests de panne et mesures RTO / RPO

## 1. RTO (Recovery Time Objective)
Mesuré avec :

Code
date +%s; while ! curl -s http://localhost:8080 >/dev/null; do sleep 1; done; date +%s
Résultat :

Code
1780895693
1780895696
➡️ RTO = 3 secondes

Le service redevient disponible très rapidement grâce au load balancer.

## 2. RPO (Recovery Point Objective)

Scénario :

Insertion d’une donnée dans la base

Dump PostgreSQL immédiatement après

Suppression complète de la base

Restauration depuis backup.sql

Vérification des données restaurées

Résultat :

Code
 Gabriel     | avant_sauvegarde
 avant_panne | test_valeur
➡️ RPO = 0  
Aucune donnée perdue, car la sauvegarde a été faite juste avant la panne.

# Propositions d’amélioration

## 1. Supervision / Monitoring
Ajouter Uptime Kuma pour surveiller la disponibilité des services

Ajouter Grafana + Prometheus pour suivre :

charge CPU

RAM

latence réseau

état des conteneurs

## 2. Automatisation
Automatiser pg_dump via cron dans le conteneur db

Automatiser les sauvegardes Restic (cron dans backup)

Automatiser les tests de santé (healthchecks Docker)

## 3. Sécurité
Restreindre davantage les accès SSH

Ajouter un firewall (UFW) sur les VM

Mettre en place des mots de passe stockés dans des variables d’environnement

## 4. Résilience avancée
Ajouter une réplication PostgreSQL (master → replica)

Ajouter un troisième serveur web pour tolérance N+1

# Conclusion
L’infrastructure mise en place répond à toutes les exigences du projet :

Deux serveurs web redondants

Un load balancer assurant la résilience

Une base de données fonctionnelle

Un serveur de sauvegarde sécurisé

Des tests de panne complets (RTO / RPO)

Une restauration intégrale validée

Le système est fiable, robuste et tolérant aux pannes, avec des pistes d’amélioration claires pour aller vers un environnement de production.