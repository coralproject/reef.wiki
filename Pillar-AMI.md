We support install of Pillar using Amazon Web Services AMI. The process involves the use of userdata parameters. The install can be done in2 ways, command line or AWS console.

If Launching from command line follow this format ( obtain latest amazon linux ami id first ) 

    aws ec2 run-instances --image-id ami-50b64527 --count 1 --instance-type t1.small --key-name p-keypair --security-  groups p-master-group --user-data 

    #!/bin/bash
    #cloud-config
    # install git and docker
    yum -y install git
    yum -y install docker
    service docker start
    chkconfig docker on
    # configure environment
    echo "PILLAR_HOME=/opt/pillar
    MONGODB_URL=mongodb://x.x.x.x:27017/db" >  /home/ec2-user/env.list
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
	  --env-file /home/ec2-user/env.list \
	  -p 8080:8080 \
	  $IMAGE
    else
        echo "$NAME up to date"
    fi
    done

     docker run -d --name="pillar" --restart="always" --env-file /home/ec2-user/env.list -p 8080:8080 coralproject/pillar



make sure you have aws cli tools installed on your machine first.

Update you MONGODB_URL string as desired with correct ip address

You should now be able to access the server via http://x.x.x.x:8080/about  x.x.x.x = your public/ private ip address of the new instance