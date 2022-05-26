# Docker Procedures
**THIS PROCESS IS EXPERIMENTAL!**  Persistent data is not managed as this process dies.  This will require mounting a volume for database or uploads, anything that needs to be persistent after session.

**If you need help for anything (either Docker or Linux related), ask Michael Sanborn for help. I'm never on Slack, so DM me on Discord:** Michael_Scopic.sh#0102

### Docker wiki: 
https://docs.docker.com/ 


There are two customization to this process that are specific you your environment:
* GitHub Link:  This is created in Docker file, you need to replace https://github.com/nighthawkcoders/pages_python with location of you GitHub Repo.
* Port on which your Application is run: 8080 is the port used be Docker.  This should not require change in the Docker file.


### Make a Docker Run File: Dockerfile, customize Git location and Port binding to match your requirements.
If you have ever made a Makefile, this is similar to that.

NOTE: You should use the Ubuntu image (`ubuntu:latest`) instead of the Python image, because Ubuntu image is smaller. If you want to go SUPER small, use Alpine Linux image (which is 5 MB), but it uses a different package manager (uses apk instead of apt)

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

### Build the Docker Container, from the Dockerfile
```
docker build --tag pages_python .
```
This builds a docker image according to the Dockerfile that you just made. 

Giving this command the `--tag` option allows you to name your image. If you want to name your image "foo", for example, then run `docker build --tag foo .`

And please, for the love of God, name your images. Trust me when I say this, but it's hell trying to manage your Docker stuff without knowing what they are. *please just name them.*

NOTE: it is important that you include the `.` at the end of this command. This builds the Docker image from the directory you are currently inside of.

### Run the Docker Container and place process in Background (with `-d`)
* 8081:8080 has been customized to expose Docker on 8081.  This customization may be necessary if 8080 is used by your system.   and this should not require change. A port is like a parking space and needs to be empty for your App uniquely shared on system, the range is 3000 to 49151.  For convention, if 8080 does not work try 8081, the 8082, 8083, etc.
```
docker run -d -p 8081:8080 pages_python
```
Docker run with access to the disk volume (important for preserving database, uploads, etc)
```
docker run -d -p 8081:8080 --name dev8081 --mount source=vol8081,target=/app  pages_python
docker inspect dev8081
ls /var/snap/docker/common/var-lib-docker/volumes/vol8081/_data
```
This will run your docker image in detached mode (with `-d`) and maps port 8081 on the container to 8080 on the host machine (with `-p`)

### Test the Container (see if it returns HTML from home page), customize port to match docker run.  As you can see 8081 corresponds to first half of 8081:8000 on run command. 
```
curl -v http://0.0.0.0:8081
```
NOTE: Change the port number to the port that you used, if you changed it.

### Look at Containers that are currently running
```
docker ps 
```
NOTE: If you don't see anything, try adding `-a` to the above command, this will show the status of **all** containers, running or stopped.

### The "docker ps" will share docker processes as follows
![$ docker ps](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/static/assets/dockerPs.png)

NOTE: In this image, I stopped a quick ubuntu container, not the one from the below command.

### Stop the running Container, you will need to acquire "CONTAINER ID" from ps command
```
docker stop 542f4d816661
```

## Docker Container/Image Management 
When testing different docker images, storage can fill up quickly. One time I logged into a test machine and I had ~7 docker images each at 1 GB, which made the disk usage reach 90%!

### Cleaning up images:
NOTE: Quick reminder, you can see all your images by running:
```
docker images
```

You can remove unused images with:
```
docker rmi foo
```
(Replace "`foo`" for the image you want to remove.)

NOTE: You can delete multiple images at once. (eg: `docker rmi foo bar`)

If docker complains that they can't be deleted for some reason, add the `-f` option to **f**orce it to delete. (eg: `docker rmi -f foo`)

### Cleaning up stopped containers:
If you have stopped containers (but haven't been deleted), you can delete all stopped containers with:
```
docker container prune
```
**WARNING:** This will delete **ALL** stopped containers, so be careful.

### Cleaning up unused volumes:
WIP :)