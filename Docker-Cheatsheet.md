## List Docker CLI commands
```bash
# output the list of commands available
docker 
docker container --help
```
## Display Docker version and info
```bash
docker --version
docker version
docker info
```

## Execute Docker image
```bash
docker run [image_name]
```

## List Docker images
```bash
docker image ls
```

## List Docker containers
```bash
docker container ls       # running
docker container ls --all # all
docker container ls -aq   # all in quiet mode
```