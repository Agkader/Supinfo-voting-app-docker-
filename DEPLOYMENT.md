# Application de Vote - Guide de Déploiement Docker
* Projet : Voting App Distribuée
* Date : Janvier 2026
* Environnement : VirtualBox / Vagrant / Docker Swarm
## Vue d'ensemble

le projet conteneurise une application de vote distribuée composée de trois services web et d'une infrastructure de support :

vote: Application web Python Flask pour le vote (port 8080)
worker : Service .NET qui traite les votes de Redis vers PostgreSQL
result : Application web Node.js affichant les résultats du vote (port 8888)
PostgreSQL : Base de données pour stocker les votes
Redis : File d'attente de messages pour la transmission des votes

## Dockerfile 

Pour garantir une application performante et maintenable, nous avons appliqué les standards industriels de conteneurisation dans nos `Dockerfiles`. Voici les 4 piliers de notre optimisation :

* 1. Minimisation de la taille des images (Multi-stage & Alpine)
Nous avons cherché à produire les conteneurs les plus légers possible.

* Méthode : L'utilisation de builds multi-étapes permet de séparer la phase de compilation (qui nécessite des outils lourds) de la phase d'exécution. De plus, l'utilisation de l'OS **Alpine Linux** réduit la surface d'attaque et le poids du système.

* 2. Optimisation du temps de build 
Pour accélérer le développement, nous avons optimisé l'utilisation du cache Docker.

* Méthode : Nous copions les fichiers de dépendances (`requirements.txt`, `package.json`) **avant** le code source.
* Résultat : Docker ne réinstalle pas les librairies si seul le code de l'application change, ce qui rend les reconstructions quasi instantanées.

* 3. Flexibilité de Configuration (Variables d'Environnement)
Nous avons banni les configurations "codées en dur" (Hardcoded).

* Méthode :Tous les paramètres (hôtes de base de données, mots de passe, ports) sont injectés via des **variables d'environnement**.
* Résultat : La même image Docker peut être utilisée en développement (local) ou en production (cluster) sans jamais avoir besoin d'être modifiée ou reconstruite.

## Démarrage Rapide - Docker Compose

### Prérequis

* Docker Desktop (avec Docker Compose)
* 4 Go+ de RAM disponible

### Lancer l'Application

```bash
# Depuis le répertoire racine du projet
docker-compose up -d

# Attendez 10-15 secondes que tous les services démarrent
# Vérifiez le statut
docker-compose ps

# Voir les logs
docker-compose logs -f

```

### Accéder à l'Application

Vote : http://localhost:8080
Résultats : http://localhost:8888

### Arrêter l'Application

```bash
docker-compose down

# Pour supprimer également les volumes (ATTENTION : supprime les données)
docker-compose down -v

```
## Architecture

### Topologie Réseau

Deux réseaux isolés sont configurés :

1. voting_frontend
* Contient : les services vote, result
* Expose les ports 8080 et 8888 à l'hôte


2. voting_backend
* Contient : les services vote, result, worker, postgres, redis
* Communication interne uniquement

## Ports

* 8080 : Application de vote (web)
* 8888 : Application de résultat (web)
* 5432 : PostgreSQL (interne)
* 6379 : Redis (interne)

## Variables d'Environnement

### service vote

* `REDIS_HOST` : Nom d'hôte Redis (défaut : `redis`)
* `OPTION_A` : Première option de vote (défaut : `Cats`)
* `OPTION_B` : Seconde option de vote (défaut : `Dogs`)

### service worker

* `POSTGRES_HOST` : Nom d'hôte de la base de données ( `postgres`)
* `POSTGRES_USER` : Utilisateur de la base de données ( `supinfo`)
* `POSTGRES_PASSWORD` : Mot de passe de la base de données ( `docker`)
* `REDIS_HOST` : Nom d'hôte Redis (`redis`)

### service result

* `POSTGRES_HOST` : Nom d'hôte de la base de données (défaut : `postgres`)
* `POSTGRES_PORT` : Port de la base de données (défaut : `5432`)
* `POSTGRES_USER` : Utilisateur de la base de données (défaut : `supinfo`)
* `POSTGRES_PASSWORD` : Mot de passe de la base de données (défaut : `docker`)
* `POSTGRES_DB` : Nom de la base de données (défaut : `postgres`)

### Persistance des Données

Des volumes sont créés pour persister les données entre les redémarrages des conteneurs :

* `postgres_data` : Fichiers de la base de données PostgreSQL
* `redis_data` : Fichiers snapshot et AOF de Redis

### Vérifications de Santé (Health Checks)

Tous les services incluent des vérifications de santé pour s'assurer qu'ils sont prêts :

* PostgreSQL : commande `pg_isready`
* Redis : commande `redis-cli ping`
* Vote : Requête HTTP GET vers la racine
* Result : Requête HTTP GET vers la racine


## Déploiement Docker Swarm

### Prérequis

### Prérequis
* Fichiers fournis : `Vagrantfile` et `docker-compose.swarm.yml` présents dans le dossier de travail.
* Logiciels : Vagrant et VirtualBox installés sur la machine hôte.
* Infrastructure : 3 VMs lancées et interconnectées (Manager + 2 Workers).

### Configuration Étape par Étape

## 1. Provisioning de l'Infrastructure

Pour simuler un environnement de production réaliste composé de plusieurs nœuds physiques, nous avons utilisé Vagrant et le provider VirtualBox .

### Configuration

Pour la configuration de notre environnement Vagrant, nous avons utilisé celle fournie par l'école pour VirtualBox. Nous avons ainsi pu configurer le fichier Vagrantfile qui a permis de déployer automatiquement 3 machines virtuelles sous Ubuntu 22.04 .

* Manager1 (`192.168.99.100`) : Nœud de gestion et hébergement des bases de données.
* Worker1 (`192.168.99.101`) : Nœud de calcul pour les applications.
* Worker2 (`192.168.99.102`) : Nœud de calcul pour les applications.

# Note:  le fichier `Vagrantfile` déjà présent à la racine du projet, Ce fichier est pré-configuré pour déployer automatiquement 3 machines virtuelles sous Ubuntu 22.04

# Commande d'initialisation :

```bash
vagrant up

```

Cette commande provisionne les VMs, configure le réseau privé et installe automatiquement le moteur Docker sur chaque nœud.

## 2. Configuration du Cluster Swarm

Une fois les machines virtuelles opérationnelles, nous avons constitué le cluster :

1. Initialisation du Leader :
Sur le nœud `manager1`, le mode Swarm a été activé :
```bash
docker swarm init --advertise-addr 192.168.99.100

```
2. Jonction des Workers : 
Les nœuds `worker1` et `worker2` ont rejoint le cluster via le token de sécurité généré par le manager.
3. Vérification :
La commande `docker node ls` sur le manager confirme la présence de 1 Leader et 2 Workers actifs.

## 3. Stratégie de Distribution des Images (Registre Local)

Afin de garantir l'autonomie du cluster et de pallier les limitations de connexion ou d'authentification vers le Docker Hub public depuis les machines virtuelles, nous avons mis en place une architecture avec **Registre Privé Local**.

### Mise en œuvre :

1. Service Registry : Un conteneur de registre (`registry:2`) a été déployé sur le port `5000` du nœud Manager.
2. Configuration de Sécurité : Pour permettre aux workers de télécharger des images depuis ce registre sans certificat SSL (HTTP), nous avons modifié la configuration du démon Docker sur **les 3 nœuds** (`/etc/docker/daemon.json`) :
```json
{ "insecure-registries": ["192.168.99.100:5000"] }

```
3. # Workflow de Build :
Les images sont construites sur le Manager, taguées avec l'adresse IP du cluster, puis poussées dans le registre local :
```bash
# Vote
cd /vagrant
docker build -t 192.168.99.100:5000/vote ./vote
docker push 192.168.99.100:5000/vote

# Result
docker build -t 192.168.99.100:5000/result ./result
docker push 192.168.99.100:5000/result

# Worker
docker build -t 192.168.99.100:5000/worker ./worker
docker push 192.168.99.100:5000/worker

```
## 4. Orchestration et Déploiement

L'orchestration du cluster est définie dans le fichier `docker-compose.swarm.yml` fourni dans le projet. Nous avons utilisé ce fichier pour déployer la stack, en nous assurant qu'il pointe vers les images de notre registre local (`192.168.99.100:5000/...`).

### Choix techniques :

* Réseau Overlay : Utilisation de réseaux `overlay` pour permettre la communication transparente entre les conteneurs répartis sur différents hôtes physiques.
* Contraintes de Placement (Constraints) :
* Les services Stateful (`postgres`, `redis`) sont épinglés sur le **Manager** pour assurer la cohérence des données locales.
* Les services Stateless (`vote`, `result`, `worker`) sont déployés exclusivement sur les **Workers** (`node.role == worker`).


* Réplication : Chaque service applicatif est répliqué en 2 exemplaires (replicas: 2) pour la haute disponibilité.

### Gestion des Ports :

Un conflit de port a été résolu lors de la phase de test : le port `5000` étant occupé par le Registre Local, l'application de vote a été remappée sur le port **5002**.

### Commande de déploiement :

Le déploiement final de la stack s'effectue depuis le Manager :

```bash
docker stack deploy -c /vagrant/docker-compose.swarm.yml voting_stack

```

## 5. Validation

Le bon fonctionnement du cluster a été validé par les étapes suivantes :
    
1. État des services : `docker stack ps voting_stack` montre tous les services en état `Running` répartis sur les nœuds adéquats.
2. Accès Applicatif : L'application est accessible via navigateur sur les IPs du cluster :
* Vote : `http://192.168.99.100:5002`
* Résultat : `http://192.168.99.100:5001`

---

### Nettoyage et Arrêt

#### 1. Arrêt de l'application (Soft)
Pour arrêter l'application tout en gardant le cluster actif (connectez-vous au manager) :

```bash
# Sur le Manager (vagrant ssh manager1)
docker stack rm voting_stack

2. Réinitialisation du Cluster (Si nécessaire)
Si vous souhaitez dissoudre le cluster Swarm manuellement :
# 1. Sur les Workers (vagrant ssh worker1 / worker2)
docker swarm leave

# 2. Sur le Manager (vagrant ssh manager1)
docker swarm leave --force
3. #Arrêt ou Suppression de l'Infrastructure (Vagrant)
 
OPTION A : Mettre en pause (Éteint les VMs, conserve les données)
vagrant halt

 OPTION B : Tout supprimer (Détruit les VMs et les données définitivement)
vagrant destroy -f
```
## Fichiers Docker Compose

### docker-compose.yml (Développement)

* Utilise des réseaux bridge pour le développement local
* Tous les services sont accessibles sur localhost
* Adapté pour le développement et les tests

### docker-compose.swarm.yml (Production)

* Utilise des réseaux overlay pour la communication multi-nœuds
* Services auto-répliqués pour la haute disponibilité
* Base de données/cache épinglés au nœud manager
* Politiques de redémarrage sensibles à l'état de santé

