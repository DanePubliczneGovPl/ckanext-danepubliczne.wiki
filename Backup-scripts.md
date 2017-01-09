# Backup data (on host)

Prepare:

1. On <BACKUP_SERVER>: Create user remote-ckan1 and directory /home/remote-ckan1/data 
2. Create keys on host and set it them on <BACKUP_SERVER>: `ssh-keygen` `ssh-copy-id`
3. Install following script on host and cron-it as root

## backup.sh (with datastore and resources on the separate server)

    db=ckan
    remote_user=remote-ckan1
    backup_server=<BACKUP_SERVER>

    timestamp=`date +%Y%m%dT%H%M%S`
    logfile=/var/log/ckan/backup.log
    base_dir=/home/ckan/backup/

    echo "Backing up 'ckan' database to $remote_user@$backup_server:/home/$remote_user/data/$timestamp-$db.pgdump" >> $logfile

    sudo -u postgres pg_dump --format=custom $db | sudo -u ckan ssh $remote_user@$backup_server -C "cat > /home/$remote_user/data/$timestamp-$db.pgdump"

    echo "-- Finished backup started at $timestamp" >> $logfile

## backup.sh (old)

    db=ckan
    db_datastore=datastore
    remote_user=remote-ckan1
    backup_server=<BACKUP_SERVER>

    timestamp=`date +%Y%m%dT%H%M%S`
    base_dir=/home/ckan/backup/

    rm -R $base_dir*
    sudo -u postgres pg_dump --format=custom $db > $base_dir$timestamp-ckan.pgdump
    sudo -u postgres pg_dump --format=custom $db_datastore > $base_dir$timestamp-datastore.pgdump

    # One day incremental backup will be needed probably: http://www.gnu.org/software/tar/manual/html_node/Incremental-Dumps.html
    tar -cz -C /home/ckan/data datapusher.db resources storage | sudo -u ckan ssh $remote_user@$backup_server -C "cat > /home/$remote_user/data/$timestamp-fs.tar.gz"

    sudo -u ckan scp $base_dir/* $remote_user@$backup_server:/home/$remote_user/data


# Move backup (on backup)

## safe_copy.sh

    #!/bin/bash

    remote=$1
    src=/home/$remote/data
    dst=/home/backup/$remote/`date +%Y/%m/`

    if [ $(ls -1A $src | wc -l) -gt 0 ] ; then
        echo "Moving $(ls -1A $src | wc -l) files.."
        mkdir -p $dst
        mv $src/* $dst
        chown root:root $dst*
        chmod 644 $dst*

        if [ $(ls -t1 $dst | grep ^.*-ckan\.pgdump$ | wc -l) -gt 0 ] ; then
          last_ckan=`ls -t1 $dst | grep ^.*-ckan\.pgdump$ | head -1`
          echo "Linking $dst$last_ckan to /home/backup/last/$remote-ckan.pgdump"
          ln -sf $dst$last_ckan /home/backup/last/$remote-ckan.pgdump
        fi
    fi


## clean_backup.sh

    remote=$1

    # Delete everything older than two months leaving only backups from first day of month
    dir=/home/backup/$remote/`date -d "- 2 months" +%Y/%m/`
    first_day=`date -d "- 2 months" +%Y%m01`
    find $dir ! -name '*$first_day*' | xargs rm -i


# Restore data (on mirror)
   
## restore.sh

    #!/bin/bash

    remote_user=ckan-v5
    backup_user=remote-ckan1
    backup_server=<BACKUP_SERVER>

    echo "Starting retrieving backup at $(date)"

    apachectl stop
    supervisorctl stop celery
    
    sudo -u postgres dropdb ckan
    # sudo -u postgres dropdb datastore
    sudo -u postgres createdb -O ckan ckan -E utf-8
    # sudo -u postgres createdb -O ckan datastore -E utf-8

    echo "Retrieving latest backup.."

    sudo -u ckan ssh $remote_user@$backup_server -C "cat /home/backup/last/$backup_user-ckan.pgdump" | sudo -u postgres pg_restore -d ckan
    # TODO rebuild datastore?

    apachectl start
    supervisorctl start celery

    echo "Rebuilding search index.."

    su ckan
    workon ckan
    paster --plugin=ckan search-index rebuild

    echo "Finished at $(date)"

    # Be sure to have identical beaker.session.secret and app_instance_uuid configuration variables
    # Be sure to have the same PIP packages installed (do freeze and req install)
