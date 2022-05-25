# Docker Procedures

### Make a Docker Run File: DockerFile, customize Git location and Port binding to match your requirements.
```
FROM docker.io/python:3.9

WORKDIR /app

# --- [Install python and pip] ---
RUN apt-get update && \
apt-get install -y python3 python3-pip git curl
RUN git clone https://github.com/nighthawkcoders/pages_python /app

RUN pip install --no-cache-dir -r requirements.txt
RUN pip3 install gunicorn
RUN ls

ENV GUNICORN_CMD_ARGS="--workers=3 --bind=0.0.0.0:8080"

EXPOSE 8080

CMD [ "gunicorn", "main:app" ]
```

### Build the Docker Container, from the DockerFile
```
docker build --tag pages_python .
```

### Run the Docker Container and place process in Background (&), customize port:port to match Dockerfile
```
docker run -p 8080:8081 pages_python &
```

### Test the Container (see if it returns HTML from home page), customize port to match docker run
```
curl  http://0.0.0.0:8081
```

### Look at Containers that are currently running
```
docker ps
```

### The "docker ps" will share docker processes as follows
```
ubuntu@TestMachine:~/nighthawk_csp_docker$ docker ps
CONTAINER ID   IMAGE          COMMAND               CREATED         STATUS         PORTS                      
                 NAMES
542f4d816661   136ecb0bcd7c   "gunicorn main:app"   8 minutes ago   Up 8 minutes   0.0.0.0:8081->8081/tcp, :::
8081->8081/tcp   sleepy_lovelace
ubuntu@TestMachine:~/nighthawk_csp_docker$ docker stop 542f4d816661 
```

### Stop the running Container, you will need to acquire "CONTAINER ID" from ps command
```
docker stop 542f4d816661
```