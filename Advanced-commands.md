*   convert a container in an image `docker commit <id container> < name>`
*   inspect the json of the container `docker inspect <id>`
*   tag image docker tag <container name>:<tag name> <container name>:<new tag name>
*   bind docker container port to any available port on the host in detach mode `docker run -d -P <tag>`
*   bind docker container port to a specific port on the host in detach mode `docker run -d -p <host port>:<container port> <tag>`
*   check networks `docker network ls`
*   search for an image `docker search "Microsoft .NET Core"`
*   This command to attach local standard input, output, and error streams to a running container. `docker attach container_id/container_name`
*   This command allows us to exec another process in a running container. `docker exec option container_id/container_name`

**Run commands inside the container**
* `docker exec web-server ls /etc/nginx`
* `docker run -it <container-name> /bin/bash`