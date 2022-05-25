Make a Docker Run File: DockerFile
```
FROM docker.io/python:3.9

WORKDIR /app

# --- [Install python and pip] ---
RUN apt-get update && \
apt-get install -y python3 python3-pip git curl
RUN git clone https://github.com/nighthawkcoders/pages_python /app

RUN pip install --no-cache-dir -r requirements.txt
RUN pip install --no-cache-dir flask_restful
RUN pip3 install gunicorn
RUN ls

ENV GUNICORN_CMD_ARGS="--bind=0.0.0.0:8081"

EXPOSE 8081

CMD [ "gunicorn", "main:app" ]
```

Build the Docker Container, from the DockerFile
```
docker build --tag test .
```

Run the Docker Container and place process in Background (&)
```
docker run -p 8081:8081 test &
```

Test the Container (see if it returns HTML from home page)
```
curl  http://0.0.0.0:8081
```