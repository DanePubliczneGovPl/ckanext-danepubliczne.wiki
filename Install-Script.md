#!/bin/bash
# Install script for Dane Publiczne CKAN's site

:' This script is a valid Markdown document and bash script in its raw form.
It's advised to run script partly to handle errors that may come up due to different server configuration.'

:' This script was tested on: Ubuntu 14.04 LTS.'

:' Requirements versions: Postgres 9.0 or later.'

## Install required packages

    apt-get update
    apt-get install python-dev postgresql libpq-dev python-pip solr-jetty vim build-essential libxslt1-dev libxml2-dev git supervisor
    apt-get install apache2 libapache2-mod-wsgi # If using apache

    # Install Oracle JDK
    wget --no-check-certificate --no-cookies --header "Cookie: oraclelicense=accept-securebackup-cookie" http://download.oracle.com/otn-pub/java/jdk/8u31-b13/server-jre-8u31-linux-x64.tar.gz
    mkdir /opt/jdk
    tar -zxvf server-jre-8u31-linux-x64.tar.gz -C /opt/jdk
    update-alternatives --install /usr/bin/java java /opt/jdk/jdk1.8.0_31/bin/java 4108031
    rm server-jre-8u31-linux-x64.tar.gz
    

## Create users and groups [run as root]

    adduser ckan
    adduser ckan sudo  # For convenience, will be unsudoed later
    adduser datapusher --system --no-create-home

    addgroup ckan-logs
    addgroup ckan-data

    adduser www-data ckan-logs 
    adduser www-data ckan-data
    adduser datapusher ckan-data

## Create dir structure

    mkdir /var/log/ckan -m=775 # All logs go there [webserver, datapusher, celeryd]
    chown ckan:ckan-logs /var/log/ckan

    sudo -u ckan mkdir /home/ckan/data -m=775
    chown ckan:ckan-data /home/ckan/data

## Install Python VirtualEnv
:'see: http://simononsoftware.com/virtualenv-tutorial-part-2/'

    pip install virtualenvwrapper
    # Autoloads environment, so you can type anytime 'workon'
    echo 'export WORKON_HOME=$HOME/.virtualenvs' >> /home/ckan/.bashrc
    echo 'source /usr/local/bin/virtualenvwrapper_lazy.sh' >> /home/ckan/.bashrc

## Create virtual env for ckan, download all plugins
   
### CKAN + ckanext-danepubliczne

    su ckan
    mkdir ~/.virtualenvs
    mkvirtualenv ckan -p /usr/bin/python2.7
    pip install -e git+https://github.com/DanePubliczneGovPl/ckan.git@release-v2.3#egg=ckan
    pip install -e git+https://github.com/DanePubliczneGovPl/ckanext-danepubliczne@master#egg=ckanext-danepubliczne

### Extra plugins

    pip install -e git+https://github.com/DanePubliczneGovPl/ckanext-qa@develop#egg=ckanext-qa
    pip install -e git+https://github.com/DanePubliczneGovPl/ckanext-archiver@master#egg=ckanext-archiver
    pip install -e git+https://github.com/DanePubliczneGovPl/ckanext-searchhistory@master#egg=ckanext-searchhistory
    pip install -e git+https://github.com/open-data/ckanext-fluent@d3287d5097#egg=ckanext-fluent # TODO https://github.com/DanePubliczneGovPl/ckanext-danepubliczne/issues/124

### Install pip dependencies

    ln -s /home/ckan/.virtualenvs/ckan/src /home/ckan/src    
    pip install -r /home/ckan/src/ckan/requirements.txt
    TODO other

## Install datapusher in separate virtual env

   deactivate
   mkvirtualenv datapusher

   pip install -e git+https://github.com/ckan/datapusher@0.0.6#egg=datapusher
   pip install -r /home/ckan/.virtualenvs/datapusher/src/datapusher/requirements.txt 
   deactivate
   workon ckan

## TODO Create config files

    sudo mkdir /etc/ckan

    sudo cp /home/ckan/.virtualenvs/ckan/src/ckanext-danepubliczne/config/dev.ini.default /etc/ckan/prod.ini

    # export CKAN_INI so it doesn't have to be specified on command line
    echo 'export CKAN_INI=/etc/ckan/prod.ini' >> /home/ckan/.bashrc

sudo cp /home/ckan/src/ckan/who.ini /etc/ckan/who.ini
vim /etc/ckan/who.ini
# [authenticators]
#plugins =
#    auth_tkt
#ckanext.DanePubliczneGovPl.lib.authenticator:EmailPasswordAuthenticator

# Edit CKAN config
# TODO sed

    sudo cp ckan/ckan/config/celery-supervisor.conf /etc/supervisor/conf.d/ckan-celery.conf

    # Edit virtualenv and other settings
    sudo vim /etc/supervisor/conf.d/ckan-celery.conf

    # Jetty
    sudo vim /etc/default/jetty
    NO_START = 0
    JETTY_HOST = 127.0.0.1
    JETTY_PORT = 8983
    JAVA_HOME=/opt/jdk/jdk1.8.0_31
logs to /var/log/jetty/<date>.stderrout.log

    # SOLR
    sudo cp /home/ckan/src/ckan/ckan/config/solr/schema-2.0.xml /etc/solr/conf/schema.xml

    # Fix for Ubuntu 14.04
    sudo sh -c 'echo /usr/share/java/tomcat-coyote.jar >> /etc/jetty/start.config'

sudo cp deployment/datapusher.apache2-4.conf /etc/apache2/sites-available/datapusher.conf
### if apache 2.2: sudo cp deployment/datapusher.conf /etc/apache2/sites-available/datapusher.conf
sudo cp deployment/datapusher.wsgi /etc/ckan/
sudo cp deployment/datapusher_settings.py /etc/ckan/
sudo vim /etc/ckan/datapusher.wsgi # '/usr/lib/ckan/datapusher/bin/activate_this.py' -> ‘/home/ckan/.virtualenvs/datapusher/bin/activate_this.py’
sudo vim /etc/ckan/datapusher_settings.py # 'sqlite:////tmp/job_store.db' -> ‘sqlite:////home/ckan/data/datapusher.db’ +LOG_FILE = '/var/log/apache2/datapusher.ckan.log'

#open up port 8800 on Apache where the DataPusher accepts connections.
#make sure you only run these 2 functions once otherwise you will need
#to manually edit /etc/apache2/ports.conf.
sudo sh -c 'echo "Listen 8800" >> /etc/apache2/ports.conf'

sudo a2ensite datapusher

If page tracking enabled:
@hourly /usr/lib/ckan/bin/paster --plugin=ckan tracking update -c /etc/ckan/production.ini && /usr/lib/ckan/bin/paster --plugin=ckan search-index rebuild -r -c /etc/ckan/production.ini
TODO celery


## Create database for CKAN & Datastore extension

    sudo -u postgres createuser -S -D -R -P ckan
    sudo -u postgres createdb -O ckan ckan -E utf-8

    sudo -u postgres createuser -S -D -R -P -l datastore
    sudo -u postgres createdb -O ckan datastore -E utf-8
    paster datastore set-permissions | sudo -u postgres psql --set ON_ERROR_STOP=1
    
## Initialize DB

   # TODO source or restart ckan session
   paster db init


## Start webserver and others

    # Celery tasks run by supervisor
    sudo supervisorctl reread
    sudo supervisorctl update

    # Jetty running SOLR
    sudo service jetty start

## Cleaning
    # Remove ckan from sudo
    sudo deluser ckan sudo
    
    