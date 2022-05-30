# Docker Procedures
**THIS PROCESS IS EXPERIMENTAL!**  Persistent data is not managed as this process dies.  This will require mounting a volume for database or uploads, anything that needs to be persistent after session.

**If you need help for anything (either Docker or Linux related), ask Michael Sanborn for help. I'm never on Slack, so DM me on Discord:** Michael_Scopic.sh#0102

### Read our Docker wiki before doing this, you will understand stuff better
https://github.com/nighthawkcoders/nighthawk_csp/wiki/Docker-Basics

### Official Docker wiki: 
https://docs.docker.com/ 


There are two customization to this process that are specific you your environment:
* GitHub Link:  This is created in Docker file, you need to replace https://github.com/nighthawkcoders/pages_python with location of you GitHub Repo.
* Port on which your Application is run: 8080 is the port used be Docker.  This should not require change in the Docker file.


### Make a Docker Run File: Dockerfile, customize Git location and Port binding to match your requirements.
If you have ever made a Makefile, this is similar to that.

NOTE: You should use the Alpine image (`alpine:latest`) instead of the Python image, because Alpine is super small (5 MB!!)

**WARNING:** this Dockerfile template is still WIP, you will not be able to regularly update your git repo yet.

```
FROM docker.io/python:3.9

WORKDIR /app

# --- [Install python and pip] ---
RUN apt-get update && \
apt-get install -y python3 python3-pip git
RUN git clone https://github.com/nighthawkcoders/pages_python /app

RUN pip install --no-cache-dir -r requirements.txt
RUN pip3 install gunicorn

ENV GUNICORN_CMD_ARGS="--workers=3 --bind=0.0.0.0:8080"

EXPOSE 8080

CMD [ "gunicorn", "main:app" ]
```
* Tip: Putting multiple commands into one line can save space! You can put multiple commands in one line with `&&` or `;` between the commands. If the one line becomes messy or long, use an escape character like `\` to put the other command on a "new" line. But the shell will just ignore the new line and run the command as if it was just a one liner.

### Build the Docker Container, from the Dockerfile
```
docker build --tag python_app .
```
This builds a docker image according to the Dockerfile that you just made. 

Giving this command the `--tag` option allows you to name your image. If you want to name your image "`foo`", for example, then run `docker build --tag foo .`

And please, for the love of God, name your images. Trust me when I say this, but it's hell trying to manage your Docker stuff without knowing what they are. *please just name them.*

NOTE: it is important that you include the `.` at the end of this command. This builds the Docker image from the directory you are currently inside of.

### Run the Docker Container and place process in Background (with `-d`)
These will run your docker image in detached mode (with `-d`) and maps port 8081 on the container to 8080 on the host machine (with `-p`)
The ports 8081:8080 have been customized to expose docker run on 8081 even though  8080 is used by the docker system.   A port is like a parking space and needs to be an empty spot for your "Web App" to be uniquely shared on a deployment system, the range is 3000 to 49151.  For convention, if 8081 does not work try 8082, then 8083, 8084, etc.

Basic docker run...
```
docker run -d -p 8081:8080 python_app
```

Docker run with access to the disk volume, this is important for preserving database, uploads, etc. Here the name and mount are named after the port to maintain uniqueness on deployment system.  The second two commands are for inspection.
```
docker run -d -p 8081:8080 --name dev8081 --mount source=vol8081,target=/app  python_app

docker inspect dev8081

ls /var/snap/docker/common/var-lib-docker/volumes/vol8081/_data
```

### Validate the Container (see if it returns HTML from home page), customize the port to match docker run.  As you can see 8081 corresponds to first half of 8081:8000 on run command.  Note, be sure to change the port number to the port that you used above, it must match.

```
curl -v http://0.0.0.0:8081
```

### Look at Containers that are currently running.  Note, if you don't see response from this command, try adding `-a` to the end, this will show the status of **all** containers, running or stopped.

```
docker ps 
```

### The "docker ps" will share docker processes as follows
![$ docker ps](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/static/assets/dockerPs.png)


### Stop the running Container, you will need to acquire "CONTAINER ID" from ps command.  Note, find the container in command you run.  The container in the image and below will not match your machine.

```
docker stop 263115e0d692
```

## Docker Container/Image Management 
When testing different docker images, storage can fill up quickly. Michael S logged into a test machine that the Teacher was working on and it had ~7 docker images each at 1 GB, which made the disk usage reach 90%!  Be sure you clean up and inspect your disk usage.

### Checking disk usage:
Running `df` will show you the storage usage on all your mounted disks.
```
df
```
* tip: if you want a cooler looking `df` output, install [duf](https://github.com/muesli/duf).
### Cleaning up images:
NOTE: Quick reminder, you can see all your images by running:
```
docker images
```

You can remove images with `docker rmi`.  Note, you can delete multiple images at once. (eg: `docker rmi image1_foo image2_bar`). If docker complains that they can't be deleted, add the `-f` to end of command.  This option will  **f**orce it to delete. (eg: `docker rmi -f image1_foo`)

```
docker rmi image1_foo image2_bar
```
(Replace "`image1_foo`" for the image you want to remove. These will not match your system.)


### Cleaning up stopped containers:
If you have stopped containers (but haven't been deleted), you can delete all stopped containers with:
```
docker container prune
```
**WARNING:** This will delete **ALL** stopped containers, so be careful.

### Cleaning up unused volumes:
WIP :)