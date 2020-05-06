To build a Docker image, you need to create a Dockerfile. It is a plain text file with instructions and arguments. Here is the description of the instructions we’re going to use in our next example:
```
    FROM — set base image
    RUN — execute command in container
    ENV — set environment variable
    WORKDIR — set working directory
    VOLUME — create mount-point for a volume
    CMD — set executable for container
```

### Build the container
```
docker build -t <name>:<version> .
```
### Run
```
docker run --rm -v $PWD:/pwd -d --name <name> -i  <name>:<version>
```