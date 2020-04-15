**Run container from Dockerfile**
1. `touch Dockerfile`
2. `docker build -t <name><version> .`
3. `docker run -d --name <friendly-name> -p <host-port>:<container-port> <name>:<version>` 

**Run container from docker repositories**
1. `docker pull <username>/<container-name>`
2. `docker run -d --name <friendly-name> -p <host-port>:<container-port> <name>:<version>` 

**Stop a container**
1. `docker ps -a`
2. `docker stop web-server`

**List all containers**
1.  `docker images`

**Remove image by id**
1. `docker images`
2.` docker rm <id>`

**Remove all containers**
1. `docker container prune`