We have a master Mongo node that replicates to 2 secondary read replicas. In addition we backup to AWS S3 bucket on daily basis as a nightly cron job.We keep backups on S3 for 90 days.

The script that runs on Secondary 003 replica server is below:


    #!/bin/bash

    #Force file synchronization and lock writes
    mongo admin -u xxxx -p xxxxx --eval "printjson(db.fsyncLock())"

    MONGODUMP_PATH="/usr/bin/mongodump"
    MONGO_HOST="localhost"
    MONGO_PORT="27017"

    TIMESTAMP=`date +%F-%H%M`
    S3_BUCKET_NAME="xxx-xxxx-backup"
    S3_BUCKET_PATH="xxxxx-backups"


    # Create backup
    $MONGODUMP_PATH -h $MONGO_HOST:$MONGO_PORT -u xxxx -p xxxxx --out /logs/backup/

    # Add timestamp to backup and create archive
    tar -zcvf /backup/mongodb-$TIMESTAMP.tar.gz /logs/backup

    # Upload to S3
    s3cmd put /backup/mongodb-$TIMESTAMP.tar.gz s3://$S3_BUCKET_NAME/$S3_BUCKET_PATH/mongodb-$TIMESTAMP.tar.gz


    #Unlock databases writes
    mongo admin -u xxxxx -p xxxxx --eval "printjson(db.fsyncUnlock())"

    rm -rf /logs/backup/*
    rm -rf /backup/*