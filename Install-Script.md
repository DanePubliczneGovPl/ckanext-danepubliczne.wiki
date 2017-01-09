#!/bin/bash
# Install script for Dane Publiczne CKAN's site

:' This script is a valid Markdown document and bash script in its raw form.
Script should be run partly (in paragraphs) to add occasional keyboard input and handle errors that may come up due to different server configuration.'

:' This script was tested on: Ubuntu 14.04 LTS.'

:' Requirements versions: Postgres 9.0 or later.'

## Install required packages

    sudo su

    apt-get update
    apt-get -y install linux-headers-generic
    apt-get -y install python-dev postgresql libpq-dev python-pip solr-jetty vim build-essential libxslt1-dev libxml2-dev git supervisor libffi-dev
    apt-get -y install apache2 libapache2-mod-wsgi # If using apache

    # Install Oracle JDK
    wget --no-check-certificate --no-cookies --header "Cookie: oraclelicense=accept-securebackup-cookie" http://download.oracle.com/otn-pub/java/jdk/8u31-b13/server-jre-8u31-linux-x64.tar.gz
    mkdir /opt/jdk
    tar -zxvf server-jre-8u31-linux-x64.tar.gz -C /opt/jdk
    update-alternatives --install /usr/bin/java java /opt/jdk/jdk1.8.0_31/bin/java 4108031
    rm server-jre-8u31-linux-x64.tar.gz
    

## Create users and groups [run as root]

    adduser ckan --disabled-password
    adduser ckan sudo  # For convenience, will be unsudoed later
    adduser datapusher --system --no-create-home

    addgroup ckan-logs
    addgroup ckan-data
    adduser www-data ckan-logs 
    adduser www-data ckan-data
    adduser datapusher ckan-data
    adduser datapusher ckan-logs

## Create dir structure

    mkdir /var/log/ckan -m=775 # All logs go there [webserver, datapusher, celeryd]
    chown ckan:ckan-logs /var/log/ckan
    ln -s /var/log/jetty/ /var/log/ckan/solr-jetty
    chmod 755 /var/log/jetty

    sudo -u ckan mkdir /home/ckan/data -m=775
    sudo -u ckan mkdir /home/ckan/data/archiver -m=775
    chgrp -R ckan-data /home/ckan/data

## Install Python VirtualEnv
:'see: http://simononsoftware.com/virtualenv-tutorial-part-2/'

    pip install virtualenvwrapper
    # Autoloads environment, so you can type anytime 'workon'
    echo 'export WORKON_HOME=$HOME/.virtualenvs' >> /home/ckan/.bashrc
    echo 'source /usr/local/bin/virtualenvwrapper_lazy.sh' >> /home/ckan/.bashrc

## Create virtual env for ckan, download all plugins
   
### CKAN + ckanext-danepubliczne

    su ckan
    cd /home/ckan
    mkdir ~/.virtualenvs
    mkvirtualenv ckan -p /usr/bin/python2.7
    pip install urllib3[secure]
    pip install -e git+https://github.com/DanePubliczneGovPl/ckan.git@release-v2.3.1#egg=ckan
    pip install -e git+https://github.com/DanePubliczneGovPl/ckanext-danepubliczne@release/1.1.0#egg=ckanext-danepubliczne

### Extra plugins

    pip install -e git+https://github.com/DanePubliczneGovPl/ckanext-qa@develop#egg=ckanext-qa
    pip install -e git+https://github.com/DanePubliczneGovPl/ckanext-archiver@master#egg=ckanext-archiver
    pip install -e git+https://github.com/DanePubliczneGovPl/ckanext-searchhistory@master#egg=ckanext-searchhistory
    pip install -e git+https://github.com/open-data/ckanext-fluent@d3287d5097#egg=ckanext-fluent # TODO https://github.com/DanePubliczneGovPl/ckanext-danepubliczne/issues/124

### Install pip dependencies

    ln -s /home/ckan/.virtualenvs/ckan/src /home/ckan/src    
    pip install -r /home/ckan/src/ckan/requirements.txt
    pip install -r /home/ckan/src/ckanext-archiver/pip-requirements.txt 
    pip install -r /home/ckan/src/ckanext-qa/pip-requirements.txt
    
## Install datapusher in separate virtual env

    mkvirtualenv datapusher -p /usr/bin/python2.7

    pip install -e git+https://github.com/DanePubliczneGovPl/datapusher@develop#egg=datapusher
    pip install -r /home/ckan/.virtualenvs/datapusher/src/datapusher/requirements.txt 
    workon ckan

## Create config files

:'Update config files residing in /home/ckan/src/ckanext-danepubliczne/config if you did not follow exactly this configuration'

    cd /home/ckan/src/ckanext-danepubliczne/config
    sudo mkdir /etc/ckan

    cp prod.default.ini prod.ini
    rm template.ini 2>/dev/null
    paster make-config ckan template.ini > /dev/null # Creates unique values for some settings
    grep beaker.session.secret template.ini >> prod.ini
    grep app_instance_uuid template.ini >> prod.ini

    vim +/"Make sure following settings are correct" prod.ini

    sudo cp prod.ini /etc/ckan/
    sudo cp who.ini /etc/ckan/
    sudo cp ckan.py /etc/ckan/
    sudo cp celery-supervisor.conf /etc/supervisor/conf.d/ckan-celery.conf
    
    # Choose appriopriate version
    # sudo cp jetty /etc/default/jetty # On Ubuntu 12 & 14
    # sudo cp jetty /etc/default/jetty8 # On Ubuntu 15
    sudo cp /home/ckan/src/ckan/ckan/config/solr/schema.xml /etc/solr/conf/schema.xml
    sudo cp datapusher.apache2-4.conf /etc/apache2/sites-available/datapusher.conf
    sudo cp ckan.conf /etc/apache2/sites-available/000-ckan.conf
    sudo cp datapusher.wsgi /etc/ckan/
    sudo cp datapusher_settings.py /etc/ckan/
    
    # export CKAN_INI so it doesn't have to be specified on command line
    export CKAN_INI=/etc/ckan/prod.ini
    echo 'export CKAN_INI=/etc/ckan/prod.ini' >> /home/ckan/.bashrc

    # Fix for Ubuntu 14.04
    sudo sh -c 'echo /usr/share/java/tomcat-coyote.jar >> /etc/jetty/start.config'

    # Fix for Ubuntu 15
    # sudo sh -c 'echo /usr/share/java/tomcat-coyote.jar >> /etc/jetty8/start.config'

    # open up port 8800 on Apache where the DataPusher accepts connections.
    # make sure this line appear only once in /etc/apache2/ports.conf.
    sudo sh -c 'echo "Listen 8800" >> /etc/apache2/ports.conf'
    sudo sh -c 'echo "ServerName danepubliczne.gov.pl" >> /etc/apache2/apache2.conf'

    sudo a2ensite 000-ckan
    sudo a2ensite datapusher
    sudo rm /etc/apache2/sites-enabled/000-default.conf > /dev/null

## Create database for CKAN & Datastore extension

    sudo -u postgres psql -c "CREATE USER ckan WITH PASSWORD 'ckan';"
    sudo -u postgres createdb -O ckan ckan -E utf-8

    sudo -u postgres psql -c "CREATE USER datastore WITH PASSWORD 'datastore';"
    sudo -u postgres createdb -O ckan datastore -E utf-8

## Initialize DB

    sudo service jetty start 
    # sudo service jetty8 start # On Ubuntu 15
    paster --plugin=ckan datastore set-permissions | sudo -u postgres psql --set ON_ERROR_STOP=1
    paster --plugin=ckan db init

## Install piwik

    sudo apt-get -y install unzip libapache2-mod-php5 php5 php5-mysql mysql-server

    cd /home/ckan
    wget http://builds.piwik.org/piwik.zip
    unzip piwik.zip
    rm "How to install Piwik.html" piwik.zip

    cd piwik
    sudo chgrp -R www-data tmp config
    sudo chmod g+w -R tmp config

## Start webserver, crons and others

    # Webserver
    sudo apachectl restart

    # Celery tasks run by supervisor
    sudo supervisorctl reread
    sudo supervisorctl update

    # Page tracking
    sudo sh -c 'echo "@hourly ckan workon ckan && paster --plugin=ckan tracking update" > /etc/cron.d/ckan-tracking'

## Initialize

    # Use this api-key to import data
    sudo -u postgres psql -d ckan -c "SELECT apikey FROM public.user WHERE name = 'danepubliczne.gov.pl';"
    
    # If you're not importing data, you have to at list create metadata vocabularies
    paster --plugin=ckanext-danepubliczne init required 

    # TODO open http://stats.danepubliczne.gov.pl and configure piwik

## Cleaning

    # Lock password access & remove ckan from sudo
    sudo usermod --lock ckan
    sudo deluser ckan sudo

## Hosting files on S3

    # 1. Install https://github.com/s3fs-fuse/s3fs-fuse
    # 2. Set ID & secret in /etc/passwd-s3fs
    # 3. Configure /etc/fstab: 
    #    danepubliczne /mnt/files fuse.s3fs _netdev,allow_other,noexec,rw,umask=002,uid=1001,gid=1003,default_acl=public-read,url=http://sds.tiktalik.com,use_path_request_style,nocopyapi,sigv2,use_cache=/tmp/s3fs 0 0
    #    # where gid=1003 should resolve to ckan-data group
    # 4. mount -a
    # 5. Set mounted dir in ckan config file
    # 6. Monitor errors: tail -f /var/log/syslog | grep "<Error>"

   