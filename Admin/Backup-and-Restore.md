The `backup-bitnobi.sh` and `restore-bitnobi.sh` commands allow saving all Bitnobi state and user defined content so that it can be later restored into a new Bitnobi server. This allows you to do things like:
* move the Bitnobi installation to another server while preserving all users, policies, workflows, etc.
* duplicate the state of a Bitnobi system into another server
* examine Bitnobi state for some previous date.
* recover from a catastrophic hardware or software failure 

Some limitation of the current implementation:
* May not restore properly if the version of Bitnobi code has changed significantly.
* Need to temporarily halt Bitnobi while backup or restore is in progress

### Backup
1. Open a terminal session on your Bitnobi server (e.g. through SSH) and navigate to the main bitnobi directory (e.g. /datadrive/bitnobi).
2. run `./backup-bitnobi.sh`. This halt all the bitnobi containers and will create a .tar.gz file in the `backup` directory under your main bitnobi directory. The current date and time will be part of the backup name. For example running `./backup-bitnobi.sh` on Febrary 13 at 15:39 would generate a file named "backup-20200213_1539.tar.gz".
4. restart the Bitnobi containers by running the `./start-all.sh` command in the main Bitnobi directory.

### Restore
1. halt and delete the previous Bitnobi container. The `stop` and `rm` commands take a few seconds to complete:
```
docker stop bitnobi
docker rm bitnobi
```
2. start up a new Bitnobi container:
```
docker run -it \
-p 8000:8000 -p 8888:8888 \
--name bitnobi \
--cap-add IPC_LOCK \
--mount type=bind,source="$(pwd)"/bitnobiBackup,target=/home/Bitnobi-V1/backup \
--mount type=bind,source=/etc/localtime,target=/etc/localtime,readonly \
bitnobi /bin/bash
```
3. run `./bitnobiRestore.sh` specifying which backup sub-directory to use. For example `./bitnobiRestore.sh backup/backup-20180727_1218`
4. run `./startScript.sh`
5. detach from the container and leave it running using the `CTRL-p CTRL-q` key sequence.