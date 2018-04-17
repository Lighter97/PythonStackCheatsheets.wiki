## ![logo](https://framagit.org/uploads/-/system/group/avatar/10192/docker.png)Docker CLI commands
```bash
# output the list of commands available
docker 
docker container --help
```
```bash
# display Docker version and info
docker --version
docker version
docker info
```
```bash
# execute Docker image
docker run [image_name]
```
```bash
# list Docker images
docker image ls
```
```bash
# list Docker containers
docker container ls       # running
docker container ls --all # all
docker container ls -aq   # all in quiet mode
```

## ![logo](http://reneolivo.github.io/docker-for-devs/images/doc.png) Dockerfile structure
```dockerfile
# Use an official Python runtime as a parent image
FROM python:2.7-slim

# Set the working directory to /app
WORKDIR /app

# Copy the current directory contents into the container at /app
ADD . /app

# Install any needed packages specified in requirements.txt
RUN pip install --trusted-host pypi.python.org -r requirements.txt

# Make port 80 available to the world outside this container
EXPOSE 80

# Define environment variable
ENV NAME World

# Run app.py when the container launches
CMD ["python", "app.py"]
```