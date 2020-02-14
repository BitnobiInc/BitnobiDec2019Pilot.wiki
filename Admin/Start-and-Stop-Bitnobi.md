
# Stopping Bitnobi
1. Open a terminal session on the server and run the `docker ps -a` command to verify that the Bitnobi containers are still running. This should display something like:
```
$ docker ps -a
CONTAINER ID        IMAGE                  COMMAND                  CREATED             STATUS              PORTS                    NAMES
39e8f8f07692        tpl-bitnobi-frontend   "nginx -g 'daemon of…"   45 minutes ago      Up 45 minutes       0.0.0.0:3000->80/tcp     bitnobi-frontend
fd6688d74b2d        tpl-bitnobi-backend    "/home/Bitnobi-V1/st…"   49 minutes ago      Up 49 minutes       8000/tcp                 bitnobi-backend
aba3a18d83d1        tpl-bitnobi-mongodb    "docker-entrypoint.s…"   49 minutes ago      Up 49 minutes       27017/tcp                bitnobi-mongodb
2e628c3c7c99        tpl-bitnobi-jupyter    "/bin/bash -c 'nohup…"   50 minutes ago      Up 49 minutes       0.0.0.0:8888->8888/tcp   bitnobi-jupyter
```

2. In the terminal session on your Bitnobi server navigate to the main bitnobi directory (e.g. /datadrive/bitnobi).
3. run the `./stop-all.sh` command
4. After a few seconds yype `docker ps -a` to list the docker containers. This no longer show any bitnobi containers.

# Starting Bitnobi
First use the `docker ps -a` command to verify that the status of the bitnobi container is "Exited".
The following commands can be used to start Bitnobi if the container is halted:
```
docker start bitnobi  
docker attach bitnobi  
cd /home/BitnobiV1
./startScript.sh
```
You can detach from the container and leave it running using the `CTRL-p CTRL-q` key sequence.

