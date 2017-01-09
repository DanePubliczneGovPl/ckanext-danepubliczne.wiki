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

    remote=$1
    src=/home/$remote/data
    dst=/home/backup/$remote/`date +%Y/%m/`

    if [ $(ls -1A $src | wc -l) -gt 0 ] ; then
        echo "Moving $(ls -1A $src | wc -l) files.."
        mkdir -p $dst
        mv $src/* $dst
        chown root:root $dst*
        chmod 644 $dst*

        if [ $(ls -t1 $dst | grep ^crip-prod-.*gz$ | wc -l) -gt 0 ] ; then
          last_crip=`ls -t1 $dst | grep ^crip-prod-.*gz$ | head -1`
          echo "Linking $dst$last_crip to /home/backup/last/$remote.tgz"
          ln -sf $dst$last_crip /home/backup/last/$remote.tgz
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

    TODO
    apachectl stop
    supervisorctl stop celery
    
    sudo -u postgres dropdb ckan
    sudo -u postgres dropdb datastore
    sudo -u postgres createdb -O ckan ckan -E utf-8
    sudo -u postgres createdb -O ckan datastore -E utf-8

    sudo -u postgres pg_restore -d ckan 20151123T000001-ckan.pgdump
    sudo -u postgres pg_restore -d datastore 20151123T000001-datastore.pgdump

    sudo -u ckan tar -xzfv 20151123T000001-fs.tar.gz -C /home/ckan/data/

    apachectl start
    supervisorctl start celery

    su ckan
    workon ckan
    paster --plugin=ckan search-index rebuild

TODO use vars, rewrite what's below

    index_dir=/home/ckan/data
    remote_backup=remote-ckan1
    remote_file=/home/backup/last/$remote_backup.tgz
    remote_user=remote-ckan2

    tmp_dir=/home/ckan/backup/restore
    tmp_file=$tmp_dir/crip.tgz
    remote_db=crip-prod
    local_db=crip-prod

    # Reload data
    echo "Starting retrieving backup at $(date)"

    echo "Retrieving latest backup.."
    sudo -u crip scp $remote_user@crip-backup.epf.p4.tiktalik.io:$remote_file $tmp_file

    printf '\n\n' && echo "Unpacking to $tmp_dir/$remote_db.."
    rm -R $tmp_dir/$remote_db
    tar -xvf $tmp_file -C $tmp_dir

    printf '\n\n' && echo "Stopping tomcat.."
    service tomcat7 stop


    printf '\n\n' && echo "Restoring MongoDB database $local_db.."
    mongorestore --drop -d $local_db $tmp_dir/$remote_db


    printf '\n\n' && echo "Cleaning index dir.."
    rm -R $index_dir/*


    printf '\n\n' && echo "Resetting index flags.."
    mongo $local_db /home/crip/scripts/reset_index_flags.js


    printf '\n\n' && echo "Starting tomcat.."
    service tomcat7 start

    printf '\n\n' && echo "Poking DanePubliczne.."
    curl --insecure https://localhost:443 > /dev/null

    echo "DONE!"
    date
