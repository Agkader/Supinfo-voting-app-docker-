
# Documentation des Changements de Code

Ce document décrit toutes les modifications apportées au code source original pour permettre la conteneurisation.

## Résumé

L'application de vote originale a été modernisée pour s'exécuter dans des conteneurs Docker, avec une prise en charge de Docker Compose (développement) et de Docker Swarm (production). Les changements ont été minimes et se sont concentrés sur l'activation de la configuration dynamique via des variables d'environnement.

## Changements Détaillés

### 1. vote/app.py

#### Code Original (Lignes 18-21)

```python
def get_redis():
    if not hasattr(Flask, 'redis'):
        Flask.redis = Redis(host="localhost", db=0, socket_timeout=5)
    return Flask.redis

```

#### Code Modifié

```python
def get_redis():
    if not hasattr(Flask, 'redis'):
        redis_host = os.getenv('REDIS_HOST', 'localhost')
        Flask.redis = Redis(host=redis_host, db=0, socket_timeout=5)
    return Flask.redis

```

#### Justification

* Permet à l'hôte Redis d'être configuré via la variable d'environnement `REDIS_HOST`.
* Maintient la rétrocompatibilité avec la valeur par défaut `localhost`.
* Permet un fonctionnement fluide dans des environnements conteneurisés où Redis s'exécute dans un conteneur séparé.

#### Impact

Fonctionnel : Aucun - le comportement est identique si `REDIS_HOST` n'est pas défini.
Opérationnel : Permet la communication conteneur-à-conteneur via le nom du service (ex: `redis`).

---

### 2. result/server.js

#### Code Original (Lignes 24-26)

```javascript
const pool = new pg.Pool({
  connectionString: "postgres://postgres:postgres@localhost/postgres",
})

```

#### Code Modifié

```javascript
const pgHost = process.env.POSTGRES_HOST || 'localhost'
const pgPort = process.env.POSTGRES_PORT || 5432
const pgUser = process.env.POSTGRES_USER || 'postgres'
const pgPassword = process.env.POSTGRES_PASSWORD || 'postgres'
const pgDb = process.env.POSTGRES_DB || 'postgres'

const pool = new pg.Pool({
  connectionString: `postgres://${pgUser}:${pgPassword}@${pgHost}:${pgPort}/${pgDb}`,
})

```

#### Justification

* Remplace la chaîne de connexion codée en dur par une configuration via variables d'environnement.
* Prend en charge différents identifiants et hôtes pour différents environnements de déploiement.
* Toute la configuration de la base de données peut désormais être modifiée sans reconstruire l'image.

#### Impact

Fonctionnel : Aucun - les valeurs par défaut maintiennent un comportement identique.
Opérationnel : Prend en charge les déploiements multi-environnements (dev, staging, production).

### 3. worker/Program.cs

#### Code Original (Lignes 18-21)

```csharp
var pgsql = OpenDbConnection("Server=localhost;Username=postgres;Password=postgres;");
var redisConn = OpenRedisConnection("localhost");

```

#### Code Modifié (Lignes 18-24)

```csharp
var dbHost = Environment.GetEnvironmentVariable("POSTGRES_HOST") ?? "localhost";
var dbUser = Environment.GetEnvironmentVariable("POSTGRES_USER") ?? "postgres";
var dbPassword = Environment.GetEnvironmentVariable("POSTGRES_PASSWORD") ?? "postgres";
var redisHost = Environment.GetEnvironmentVariable("REDIS_HOST") ?? "localhost";

var pgsql = OpenDbConnection($"Server={dbHost};Username={dbUser};Password={dbPassword};");
var redisConn = OpenRedisConnection(redisHost);

```

#### Changement Supplémentaire (Lignes 32, 45)

La logique de reconnexion a également été mise à jour pour utiliser les mêmes variables d'environnement :

```csharp
// Ligne 32
redisConn = OpenRedisConnection(redisHost);

// Ligne 45
pgsql = OpenDbConnection($"Server={dbHost};Username={dbUser};Password={dbPassword};");

``` 

#### Justification

* Supprime les références `localhost` codées en dur pour PostgreSQL et Redis.
* Permet l'exécution du service worker dans un environnement conteneurisé avec découverte de service dynamique.

#### Impact

Fonctionnel : Aucun - les valeurs par défaut maintiennent un comportement identique.
Opérationnel : Le worker peut se connecter aux bases de données conteneurisées via les noms de service.
Fiabilité : Utilise la logique de reconnexion existante qui fonctionne désormais avec les nouveaux hôtes.

### Suppression des scripts originaux 
Les scripts originaux dans le dossier run ont ete efface.

## Justification
Conformité au projet : Comme stipulé dans les consignes du projet, l'application est désormais entièrement conteneurisée.

## Aucun Changement Requis Pour

### Fichiers inchangés par rapport à l'original :

1. vote/requirements.txt - Les dépendances sont indépendantes de l'environnement.
2. vote/templates/index.html - Aucun changement backend nécessaire.
3. vote/static/ - Actifs statiques inchangés.
4. result/package.json - Les dépendances sont indépendantes de l'environnement.
5. result/views/ - Code frontend inchangé.
6. worker/Worker.csproj - Configuration du projet inchangée.

Ces fichiers n'ont pas nécessité de modification car ils ne contiennent pas de configurations spécifiques à l'environnement codées en dur.

## Note :
Tous les changements maintiennent une rétrocompatibilité totale .

