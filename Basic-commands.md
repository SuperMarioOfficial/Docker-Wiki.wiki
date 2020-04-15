**Run container from docker repositories**
1. `docker pull <username>/<container-name>`
2. `docker run -d --name <friendly-name> -p <host-port>:<container-port> <name>:<version>` 

**Run container from Dockerfile**
1. `touch Dockerfile`
2. `docker build -t <name><version> .`
3. `docker run -d --name <friendly-name> -p <host-port>:<container-port> <name>:<version>` 

**List all containers**
1.  `docker images`

**Run commands inside the container by name**
1. `docker container ls -a`
2. `docker exec -it <friendly-name> <bash command>`

**Stop a running container by id**
1. `docker ps -a`
2. `docker stop <id>`

**Remove image by id**
1. `docker images`
2. ` docker rm <id>`

**Remove all unused containers (Warning: it keeps only the active ones)**
1. `docker system prune -a`