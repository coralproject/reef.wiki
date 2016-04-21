This document describes the process of deploying Xenia, Pillar and Atoll apps to a stand alone environment ( app in a box)

I am using docker compose and DockerHub to achieve this. DockerHub automatically generates a docker image based on a Docker file hosted on our github repo.

All that i have to do is call on these repos from a yaml file, below is a sample compose.yml file that I created:

    pillarapp:
    environment:
             - PILLAR_HOME=/opt/pillar
             - PILLAR_ADDRESS=:8080
             - MONGODB_URL=mongodb://xxxx:xxxx@xxxx:27017/databasename
    image: coralproject/pillar
    ports:
        - "8080:8080"
    atollapp:
     image: coralproject/atoll
     ports:
        - "8181:8181"


    xeniaapp:
     environment:
             - XENIA_MONGO_HOST=x.x.x.x:27017
             - XENIA_MONGO_USER=xxxxx
             - XENIA_MONGO_PASS=xxxxx
             - XENIA_MONGO_AUTHDB=xxxx
             - XENIA_MONGO_DB=xxxx
             - XENIA_LOGGING_LEVEL=1
             - XENIA_HOST=:4000
     image: coralproject/xenia
     ports:
        - "4000:4000"


    cayapp:
     image: coralproject/cay
     ports:
        - "80:80"

Now to spin up all 4 apps at the same time I issue the following command on my laptop or any other node that has docker-compose installed

/usr/local/bin/docker-compose -f compose.yml up -d

to see if the instances are running :

/usr/local/bin/docker-compose -f compose.yml ps

to see the logs:

/usr/local/bin/docker-compose -f compose.yml logs
