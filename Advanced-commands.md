**convert a container in an image**
1. `docker commit <id container> < name>`

**inspect the json of the container**
1. `docker inspect <id>`

**tag image**
1. `docker tag <container name>:<tag name> <container name>:<new tag name>`

**bind docker container port to any available port on the host in detach mode**
1. `docker run -d -P <tag>`

**bind docker container port to a specific port on the host in detach mode**
1. `docker run -d -p <host port>:<container port> <tag>`

**check networks** 
1. `docker network ls`

**search for an image by topic**
1. `docker search "Microsoft .NET Core"`

**This command to attach local standard input, output, and error streams to a running container.** 
1. `docker attach container_id/container_name`

**This command allows us to exec another process in a running container. **
1. `docker exec option container_id/container_name`

**Run commands inside the container**
* `docker exec web-server ls /etc/nginx`
* `docker run -it <container-name> /bin/bash`