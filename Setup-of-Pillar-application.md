In order to setup Pillar to be managed by Puppet and Jenkins the following steps have to be taken:

1) Create new VM, install git, puppet agent that talks to puppet server and docker

2) Run puppet agent once to make initial provisioning of the startup script and environment variables for db connections, you will end up with 2 files in /opt/pillar :  env.cfg and pillar_upgrade.sh

contents:  env.cfg    
PILLAR_HOME=/opt/pillar
MONGODB_URL=mongodb://x.x.x.x:27017/coral

contents:  pillar_upgrade.sh  ( deploys initial docker setup)
"#!/usr/bin/env bash
set -e
IMAGE="coralproject/pillar"
CID=$(docker ps | grep $IMAGE | awk '{print $1}')
docker pull $IMAGE:latest

for im in $CID
do
    LATEST=`docker inspect --format "{{.Id}}" $IMAGE`
    RUNNING=`docker inspect --format "{{.Image}}" $im`
    NAME=`docker inspect --format '{{.Name}}' $im | sed "s/\///g"`
    echo "Latest:" $LATEST
    echo "Running:" $RUNNING
    if [ "$RUNNING" != "$LATEST" ];then
        echo "upgrading $NAME"
	docker stop puppetserver
	docker rm puppetserver
	docker run -d \
	  --name="pillar" \
	  --restart="always" \
	  --env-file /opt/pillar/env.cfg \
	  -p 8080:8080 \
	  $IMAGE
    else
        echo "$NAME up to date"
    fi
done"

3) run initial docker command to start the container ( only required once) after that the process of deployment is managed by Jenkins CI   
sudo docker run -d --name="pillar" --restart="always" --env-file /opt/pillar/env.cfg -p 8080:8080 coralproject/pillar

4) Use Jenkins job to deploy changes , Jenkins is setup to watch https://github.com/coralproject/pillar and will deploy changes as they become available automatically. 


