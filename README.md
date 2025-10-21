# Docker Commands

## Introduction
Docker is a platform that enables developers to create, deploy, and run applications in containers. Below are some essential Docker commands to get you started.

## Basic Commands

### `docker --version`
Displays the installed Docker version.
```sh
docker --version
```

### `docker run`
Runs a container from a Docker image.
```sh
docker run <image_name>
```

Runs a container from a Docker image in the background.
```sh
docker run -d <image_name>
```

Runs a container from a Docker image and enable the terminal interactive.
```sh
docker run -it <image_name> bash
```

Runs a container from a Docker image with environment variables.
```sh
docker run --env-file .env -d <image_name> [commands]
```

### `docker exec`
Access an interactive terminal within a running Docker container.
```sh
docker exec -it <container_name_or_id> /bin/bash
```

Access an interactive terminal within a running Docker container.
```sh
docker exec -it <nombre_o_id_del_contenedor> /bin/sh
```


### `docker ps`
Lists all running containers.
```sh
docker ps
```

### `docker ps -a`
Lists all running/stop containers.
```sh
docker ps -a
```

### `docker stop`
Stops a running container.
```sh
docker stop <container_id>
```

### `docker rm`
Removes a stopped container.
```sh
docker rm <container_id>
```
Remove all non running containers.
```sh
docker container prune -f
```


### `docker rmi`
Removes a Docker image.
```sh
docker rmi <image_name>
```
Removes all non using images.
```sh
docker image prune -a -f
```

### `docker images`
List images
```sh
docker rmi <image_name>
```

### `docker pull`
Downloads a Docker image from a registry.
```sh
docker pull <image_name>
```

## Docker Run Commands

### `Port Mapping`
Runs a Docker container from a specified image, mapping a port on the host to a port on the container.
```sh
docker run -p <host_port>:<container_port> <image_name>
```

### `Volume Mapping`
Runs a Docker container from the specified image and mounts a local directory to a directory inside the container
```sh
docker run -v <host_dir>:<container_dir> <image_name>
```

### `Inspect Container`
Retrieves detailed information about a Docker container in a JSON format
```sh
docker inspect <container_id>
```

### `Container Logs`
Retrieves and displays the logs from a specified Docker container.
```sh
docker logs <container_id>
```

### `Container attach`
Attaches your terminal to a running container. It allows you to interact with the container's standard input, output, and error streams.
```sh
docker attach <container_id>
```

## Docker Images Command

### `Create my own image`
Builds a Docker image from the Dockerfile in the current directory and tags it with the specified name and pushes the tagged Docker image to a Docker registry.
```sh
docker login <registry> //Example: Docker registry = docker.io
docker build . -f Dockerfile -t <my_account>/<image_name>
docker push <my_account>/<image_name>
```
If you want to build the image in the local, you can use the following command
```sh
docker build . -f Dockerfile -t localhost:5000/<image_name>
docker push localhost:5000/<image_name>
```

### `ENV variables`
Setting an environment variable within the container.
```sh
docker run -e <VARIABLE_NAME>=<value> <image_name>
```

### `Deploy Private Registry`
```sh
docker image tag <image_name>:<version> <server>/<image_name>:<version>
docker push <server>/<image_name>:<version>
```