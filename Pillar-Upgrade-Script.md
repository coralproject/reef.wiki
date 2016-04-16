    #!/usr/bin/env bash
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
    done