# 1. Introduction

This page describes the installation procedure of ***GUnet PowerDNS Admin*** into a production environment using **gunicorn**, **apache2** web server and **MariaDB**.  Our goal is to set ***PowerDNS-Admin*** up with the ****minimum**** number of ****packages**** and ****services**** required. So, we intend to be very careful and meticulous in what we install in order to maintain this minimality after the installation. Following this strategy, we also **avoid to install development packages** in the production environment.    
   
Any procedure or operation annotated with MUST, must be done as described in this document or else the installation procedure will probably fail.
The powerdns.setup directory is the folder that contains all sub-directories and files needed for the installation procedure.
In the following sections we describe the contents and the internals of the powerdns.setup/ directory, whilst also outlining the installation procedure.   
   
   
# 2. Prerequisites

We present the basic configurations that should be considered before the installation procedure. This contains the apache2 web server configurations, the powerdns-admin database creation and some specific configurations and modules of powerdns-admin. These elements SHOULD be in the folder powerdns.setup with the structure presented below.

## 2.1 Proposed Structure 
The powerdns.setup folder is recommended to have the following structure.   

* configs/                        [(see section 2.2.1)](https://github.com/gunet/PowerDNS-Admin/wiki/_new#221-configs)
    * gunicorn_config.py
    * production.py
* db/                            [(see section 2.2.2)](https://github.com/gunet/PowerDNS-Admin/wiki/_new#222-db)
    * create_db.sql
* eggs/*                            [(see section 2.2.3)](https://github.com/gunet/PowerDNS-Admin/wiki/_new#223-eggs)
    * mysqlclient-2.1.0-py3.9-linux-x86_64.egg
    * python_ldap-3.4.0-py3.9-linux-x86_64.egg
    * xmlsec-1.3.12-py3.9-linux-x86_64.egg
    * …
* sites-available/                        [(see section 2.2.4)](https://github.com/gunet/PowerDNS-Admin/wiki/_new#224-sites-available)
    * dns.XXXX.gr-ssl.conf
    * dns.XXXX.gr-redirect.conf
* systemd_module/                    [(see section 2.2.5)](https://github.com/gunet/PowerDNS-Admin/wiki/_new#225-systemd-module)
    * pdnsadmin.service
* node_modules.tgz                    [(see section 2.2.6)](https://github.com/gunet/PowerDNS-Admin/wiki/_new#226-node_modulestgz)


*eggs: Each .egg file is a python package, compiled from source. This procedure is described in section 2.2.3 with the appropriate references. You can include any python package that suits your implementation at this point.


## 2.2 Folder Description
At this point we are going to explain the internals of each folder.
### 2.2.1 configs/
***gunicorn_config.py:*** This file contains the main configuration of gunicorn daemon with the powerdns-admin. A proposed content of this file is the following:

```
chdir               = "/opt/powerdns-admin/"
errorlog            = "-"
bind                = "127.0.0.1:8001"
name                = "powerdns-admin"
user                = "pdnsadmin"
group               = "pdnsadmin"
umask               = 7
workers             = 3
max_requests        = 1000
max_requests_jitter = 50
loglevel            = "info"
```
**Notice:** As we are going to explain later, the working directory of the powerdns-admin project is recommended to be */opt/powerdns-admin/*. The gunicorn daemon will listen to *http://127.0.0.1:8001*. The apache2 web server will be connected to it via this port in *localhost*. Also we need to create a user for powerdns-admin, that user will be named as *pdnsadmin*.
   
***production.py***
This configuration file is an alteration of the original development.py, which is located in $PROJECT_DIR/powerdns-admin/configs/ in the original project.
The main difference is that we need to include the urlib.parse python library and we also need to include MySQL database configs instead of sqlite. So, we need to comment the respective line that sets the connection to sqlite and uncomment the respective ones for mysql.
The production.py file will have the following form:
```
import os
import urllib.parse

basedir = os.path.abspath(os.path.dirname(__file__))

SALT = '$2b$12$yLUMTIfl21FKJQpTkRQXCu'
SECRET_KEY = 'e951e5a1f4b94151b360f47edf596dd2'
BIND_ADDRESS = '0.0.0.0'
PORT = 9191
OFFLINE_MODE = False

### DATABASE CONFIG
SQLA_DB_USER = 'pda'
SQLA_DB_PASSWORD = 'changeme'
SQLA_DB_HOST = '127.0.0.1'
SQLA_DB_NAME = 'pda'
SQLALCHEMY_TRACK_MODIFICATIONS = True

### DATABASE - MySQL
SQLALCHEMY_DATABASE_URI = 'mysql://{}:{}@{}/{}'.format(
    urllib.parse.quote_plus(SQLA_DB_USER),
    urllib.parse.quote_plus(SQLA_DB_PASSWORD),
    SQLA_DB_HOST,
    SQLA_DB_NAME
)

### DATABASE - SQLite
#SQLALCHEMY_DATABASE_URI = 'sqlite:///' + os.path.join(basedir, 'pdns.db')
```
### 2.2.2 db/
In order to make database connection work properly, we need to set up the respective database and mysql user. The create_database.sql file helps to do so.
   
***create_db.sql:*** The suggested form of this file is the following:
```
create database pda;
create user pda;
grant all privileges on pda.* TO 'pda'@'localhost' identified by 'changeme';
flush privileges;
```
### 2.2.3 eggs/
Because we **don’t install the *-dev debian packages**, we need to keep some dependencies consistent by installing some packages manually. In our case we need to compile from source install *mysqlclient-2.1.0*, *python_ldap-3.4.0* and *xmlsec-1.3.12*.   If you prefer the mod-wsgi deployment solution then you will probably need to do the same with the respective *mod-wsgi* python package.
**The compilation MUST be in a machine with identical characteristics to the target one.**(i.e Debian 11 to Debian 11).   
The steps to produce a *.egg file from source are the following:   
1. Click on download files (see https://pypi.org/project/python-ldap/)
2. Unzip the tar.gz
3. python3 -m pip install --upgrade pip setuptools wheel   

On the root directory of the source files, execute:
   
4. python3 setyp.py install
5. get egg file from dist/ directory

More information are provided here: https://www.python-ldap.org/en/python-ldap-3.4.0/installing.html#installing-from-pypi

**Notice:** In order to build from source we need some additional packages, such as build-essential. We need to avoid installing them into our environment, so we perform this build procedure into another(as identical as possible) machine.
    
### 2.2.4 sites-available/
Here we present the apache2 sites configuration. This folder Consists of 2 files *dns.XXXX.gr-redirect.conf* and *dns.XXXX.gr-ssl.conf*. These files are going to replace *000-default.conf* and *default-ssl.conf* files,in */etc/apache2/sites-available/*, respectively.
   
   
***dns.XXXX.gr-redirect.conf***:
   
The proposed configuration for *dns.XXXX.gr-redirect.conf* is the following:
```
<VirtualHost *:80>
    ServerName dns.XXXX.gr
    ServerAdmin webmaster@localhost

    DocumentRoot /var/www/empty
    Redirect permanent / https://dns.XXXX.gr/;

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```
In short, everything that passes through port 80 will be redirected to port 443.
   
   
***dns.XXXX.gr-ssl.conf***:
   
   The proposed configuration for dns.XXXX.gr-ssl.conf is the following:
```
<VirtualHost *:443>
    ServerName dns.XXXX.gr
    DocumentRoot "/var/www/empty"

    ErrorLog /var/log/apache2/error-dns.XXXX.gr.log
    CustomLog /var/log/apache2/access-dns.XXXX.gr.log combined
       SSLEngine on
    SSLCertificateFile /etc/ssl/certs/dns.XXXX.gr.crt
    SSLCertificateKeyFile /etc/ssl/private/dns.XXXX.gr.key

    ProxyRequests Off
    ProxyPreserveHost On

    Alias /static/ /opt/powerdns-admin/powerdnsadmin/static/

    ProxyPass /static/ !
    ProxyPass / http://localhost:8001/

    <Directory "/var/www/empty">
        Options FollowSymLinks
        Require all granted
    </Directory>

    <Directory "/opt/powerdns-admin/powerdnsadmin/static/">
        Options FollowSymLinks
        Require all granted
    </Directory>

    RequestHeader set X-Forwarded-Proto https
    RequestHeader set X-Forwarded-Port 443

    Header unset Server
    Header always unset Server
    Header set Cache-Control "no-cache, no-store, must-revalidate"
    Header set Pragma "no-cache"
    Header set Expires 0
    Header set X-XSS-Protection "1; mode=block"
    Header set X-Frame-Options "sameorigin"
    Header set Strict-Transport-Security "max-age=0"
    Header set X-Content-Type-Options "nosniff"
</VirtualHost>
```
In short, we use apache2 as a proxy. It transmits the traffic to gunicorn though the socket *http://localhost:8001/*.   
   
**Notice:** The certificates are not supposed to be included in this folder. It is highly recommended that they be locally stored and copied by hand during the installation procedure to the folders defined in the apache2 site configuration above.

### 2.2.5 systemd module/
We need a systemd service for gunicorn daemon function and monitoring. This file will be a custom systemd service, located in */etc/systemd/system/*. The proposed form of the file is the following:
   
***pdnsadmin.service:***
```
[Unit]
Description=PowerDNS-Admin
After=network.target

[Service]
User=pdnsadmin
Group=pdnsadmin
Environment="PATH=/opt/pdnsa_env/bin/"
WorkingDirectory=/opt/powerdns-admin/
ExecStart=/opt/pdnsa_env/bin/gunicorn --config gunicorn_config.py 'powerdnsadmin:create_app()'
KillMode=process
Restart=on-failure
Type=simple
SyslogIdentifier=pdnsadmin

[Install]
WantedBy=multi-user.target
```
In short, we define the python virtual environment that we are going to create during installation. It will be in */opt/pdnsa_env/*. This service will run our powerdnsadmin app, which is *'powerdnsadmin:create_app()'*, with gunicorn */opt/pdnsa_env/bin/gunicorn*, with the respective configuration that we covered in a previous section*(gunicorn_config.py)*, through the virtual environment mentioned above.

### 2.2.6 node_modules.tgz
These are the contents of the *node_modules/* folder, which is located in *$PROJECT_DIR/powerdns-admin/powerdnsadmin/static/node_modules/* in the original project.   
We copy and paste them in order to avoid downloading and installing nodejs and yarn into our system during installation. Nodejs is only installed to fetch these files.




# 3. Installation Procedure

## 3.1 JeOS Assumption
Before we start the installation procedure, we assume that we use a as minimal as possible Debian 11 installation.

## 3.2 Pre Installation

During the pre-installation procedure we run the following commands:
```
export LC_ALL="C"

apt-get -y update
useradd pdnsadmin

cd /root/
mkdir -p KEEP/
cd KEEP/

apt-get -y install wget
wget http://aaa.bbb.ccc/pdnsadmin.setup.tgz
tar -xzvf pdnsadmin.setup.tgz

apt-get -y install apache2 mariadb-server python3-pip python3-venv virtualenv xmlsec1 python3-mysqldb ca-certificates
mysql < /root/KEEP/create_db.sql
```

This procedure:
1. Sets the perl locale to “C” and we update the repositories.
2. Creates the new pdnsadmin unix user. This user has access rights on powerdns-admin working directory.
3. Fetches the folder with all the prerequisites that we described above.
4. Installs the minimum required debian packages for our environment.
5. Creates the database as described above.

## 3.3 Apache2 Installation and Configuration

During the apache2 installation and configuration procedure we run the following commands:
```
a2disconf charset localized-error-pages other-vhosts-access-log serve-cgi-bin
a2dismod -f autoindex deflate filter negotiation
a2dissite 000-default.conf

mkdir -p /var/www/empty
cp /root/KEEP/sites-available/* /etc/apache2/sites-available/

a2enmod ssl proxy headers proxy_http
a2ensite dns.XXXX.gr-ssl.conf dns.XXXX.gr-redirect.conf

systemctl restart apache2
```
This procedure:
1. Disables all the unnecessary apache2 configurations, modes and sites.
2. Creates the directory /var/www/empty*
3. Copies the appropriate site configurations into /etc/apache2/sites-available from our custom folder(/root/KEEP/.
4. Enables the appropriate modes,in order to make apache2 work properly with respect to our configuration) and our custom sites.
5. Restart the apache2 service to apply the changes made.

*We set the DocumentRoot parameter in file dns.XXXX.gr-ssl.conf as /var/www/empty/, which is an empty directory. We do that because we want no site to be visible to the public.

**Notice:** At this point copy the .crt and .key file into the appropriate locations. In this case we suggest the locations /etc/ssl/certs/ and /etc/ssl/private/ respectively.

## 3.4 PowerDNS-Admin Installation and Configuration

During the PowerDNS-Admin installation and configuration procedure we run the following commands:
```
cd /root/KEEP/
wget http://aaa.bbb.ccc/powerdns-admin.tgz 
apt-get -y purge wget

tar -xzvf powerdns-admin.tgz -C /opt/
cd /opt/powerdns-admin/

sed -i "s/mysqlclient==2.0.1/mysqlclient==2.1.0/g" requirements.txt

virtualenv -p python3 pdnsaenv
source /opt/pdnsa_env/bin/activate
pip install --upgrade pip
pip install gunicorn

python -m easy_install /root/KEEP/eggs/*.egg
pip install -r requirements.txt

cp /root/KEEP/configs/production.py /opt/powerdns-admin/configs/production.py

export FLASK_CONF=../configs/production.py
export FLASK_APP=powerdnsadmin/__init__.py

flask db upgrade
tar -xzvf /root/KEEP/node_modules.tgz -C /opt/powerdns-admin/powerdnsadmin/static/
flask assets build

cp /root/KEEP/configs/gunicorn_config.py /opt/powerdns-admin/
```

This procedure:
1. Fetches the PowerDNS-Admin source*
2. Extracts the .tgz with the source code into the working directory, which in our case is under /opt/.
3. Changes the version of libmysqlclient package in requirements.txt**, so as to be consistent with the dependencies of the project.
4. Sets up the python3 virtual environment.
5. Installs gunicorn, the packages that we compiled from source and all the required python packages from pip.
6. Copies the production.py and gunicorn_config.py configuration files into the appropriate locations.
7. Sets the environment variables FLASK_CONF and FLASK_APP with the appropriate paths.
8. Copies the node_modules into the appropriate location.
   
*This project is initially fetched from github. We recommend that you fetch the .tgz file from another source in order to avoid installing git in your production environment.
   
**The file requirements.txt includes all the dependencies of PowerDNS-Admin. These packages in their respective versions are fetched via pip.

## 3.5 Systemd Service Setup
During the Systemd Service Setup we run the following commands:
```
chown -Rh pdnsadmin:pdnsadmin /opt/powerdns-admin/
cp /root/KEEP/systemd_module/pdnsadmin.service /etc/systemd/system/

systemctl enable pdnsadmin.service
systemctl start pdnsadmin.service
```
This procedure:
1. Changes the access rights for pdnsadmin user that we created*.
2. Copies the systemd module into the appropriate location.
3. Enables and starts the pdnsadmin.service module
4. We virtually give ownership of the working directory to our pdnsadmin user. 
   
**Notice:** If anything goes wrong, use journalctl and apache2 log files(/var/log/apache2/*) for debugging.

# 4. File System Structure

In order to facilitate the installation procedure by hand and make things a little bit more clear, we present in a visual manner the directories and files involved in this setup procedure.
```
/root/
    /KEEP/
        configs/
            gunicorn_config.py
            production.py
        db/
            create_db.sql
        eggs/
            mysqlclient-2.1.0-py3.9-linux-x86_64.egg
            python_ldap-3.4.0-py3.9-linux-x86_64.egg
            xmlsec-1.3.12-py3.9-linux-x86_64.egg
        sites-available/
            dns.XXXX.gr-ssl.conf
            dns.XXXX.gr-redirect.conf
        systemd_module/
            pdnsadmin.service
        node_modules.tgz
/etc/
    apache2/
        sites-available/
            dns.XXXX.gr-ssl.conf
            dns.XXXX.gr-redirect.conf
    systemd/
        system/
            pdnsadmin.service
/var/
    www/
        empty/


/opt/
    powerdns-admin/
        powerdnsadmin/
            static/
                node_modules/
        configs/
            production.py
        gunicorn_config.py
```