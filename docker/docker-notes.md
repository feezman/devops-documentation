# Docker Fundamentals

## 1. Introduction

Docker is a containerisation platform used to build, package, and run applications in isolated environments called containers.

Containers help ensure that applications run consistently across development, testing, and production environments.

## 2. Key Docker Concepts

| Concept | Description |
|---|---|
| Docker Image | A read-only template used to create containers |
| Docker Container | A running instance of a Docker image |
| Dockerfile | A file containing instructions for building an image |
| Docker Hub | A registry for storing and sharing Docker images |
| Docker Volume | Provides persistent storage for containers |
| Docker Network | Enables communication between containers |

## 3. Common Docker Commands

| Command | Description |
|---|---|
| `docker --version` | Displays the Docker version |
| `docker pull nginx` | Downloads the Nginx image |
| `docker images` | Lists downloaded images |
| `docker run nginx` | Creates and starts an Nginx container |
| `docker ps` | Lists running containers |
| `docker ps -a` | Lists all containers |
| `docker stop container_id` | Stops a running container |
| `docker start container_id` | Starts a stopped container |
| `docker rm container_id` | Removes a container |
| `docker rmi image_id` | Removes an image |
| `docker logs container_id` | Displays container logs |
| `docker exec -it container_id bash` | Opens an interactive shell inside a container |

## 4. Dockerfile Example

A Dockerfile defines how to build a Docker image.

Example:

```dockerfile
FROM nginx:latest
COPY index.html /usr/share/nginx/html/
EXPOSE 80
```

## 5. Docker Volumes and Networks

- **Volumes:** Store persistent data outside a container's writable layer.
- **Networks:** Allow containers to communicate with one another and other network endpoints.

## 6. Practical Learning

Docker is widely used in DevOps workflows for application packaging, deployment, testing, and microservices environments.




## 7. Practical Docker Container Management

### Run Nginx in detached mode
docker run -d --name web-server -p 8080:80 nginx

### List running containers
docker ps

### View container logs
docker logs web-server

### Access a running container
docker exec -it web-server bash

### Stop a container
docker stop web-server

### Start a stopped container
docker start web-server

### Remove a container
docker rm -f web-server

## 8. Docker Port Mapping

The command:

`docker run -d --name web-server -p 8080:80 nginx`

Maps port 8080 on the host machine to port 80 inside the container.

This allows users to access the Nginx web server through the host's port 8080.
