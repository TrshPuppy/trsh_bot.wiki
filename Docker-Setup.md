# Docker Setup

This Twitch bot uses [docker](https://www.docker.com/) to run securely within a containerized environment. As long as you have docker installed on the system you wish to run trsh_bot on, this should work for you.

## Dockerfile:
The Dockerfile is written in order to give you command line access to run trsh_bot once the container is built and running via the `ENTRYPOINT` command. Alternatively, you can use `CMD` and trsh_bot will run once the container is started.
```Dockerfile
#syntax=docker/dockerfile:1
FROM node:slim

WORKDIR /app
COPY . .

RUN npm install

ENTRYPOINT ["/bin/bash"]

# CMD ["node", "trshbot.js"]
```

## Building and Running Container:
```bash
sudo docker build -t trshbot .
```
When running the container *make sure to mount the data directory* so data added/manipulated in the databases during runtime persists when the container is killed.
```bash
sudo docker run --mount type=bind,source="$(pwd)/data",target=/app/data -it --name trshbot trshbot
```
If you used `ENTRYPOINT` then once the container is running, type `node trshbot.js` in the command line to run the bot.

If you used `CMD' then trshbot will run on her own without you needing command line access in the container.

## Killing the Container
If you used `ENTRYPOINT` simply type `exit` in the command line.
If you used `CMD` then kill trshbot from outside the container using:
```bash
sudo docker kill trshbot
```

[[Back to Home|Home]]