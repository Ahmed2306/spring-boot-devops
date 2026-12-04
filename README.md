# spring-boot-devops

API REST Spring Boot (gestion de projets) avec pipeline Jenkins CI/CD conteneurisé.

## Pipeline

Git -> Jenkins -> Build & Test Maven -> Docker Build -> Docker Push -> Déploiement MySQL -> Déploiement backend-app -> Vérification (logs)

## Commandes Docker utilisées

```
docker build -t backend-app:latest .
docker tag backend-app:latest <user>/backend-app:latest
docker push <user>/backend-app:latest
docker network create app-net
docker run -d --name mysql --network app-net -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=test_db -v mysql-data:/var/lib/mysql mysql:8.0
docker pull <user>/backend-app:latest
docker run -d --name backend-app --network app-net -p 8085:8080 <user>/backend-app:latest
docker ps
docker logs backend-app
```

## Accès

API : http://192.168.33.10:8085/entreprise/all
