# Server
```
configured with https://scp.strato.de/
Name: test.svw.info 
IP: 195.20.239.180
Core: 2 vCore 
RAM: 2 GB 
SSD: 60 GB	
OS: Ubuntu 22.04
```

# Packages
```
apt-get update
apt-get install php apache2 mysql-server htop sendmail vim php-mysql -y
systemctl enable mysql
systemctl status apache2
systemctl enable apache2
apt-get install php-curl php-gd php-mbstring php-xml php-xmlrpc php-soap php-intl php-zip -y
systemctl restart apache2
```

# php.ini

```
mkdir /var/www/tmp
chown -R www-data:www-data /var/www/tmp

root@localhost:/etc/php/8.1/apache2# diff php.ini php.ini.orig_2023-04-23
226c226
< output_buffering = Off
---
> output_buffering = 4096
698c698
< post_max_size = 200M
---
> post_max_size = 8M
846c846
< upload_tmp_dir = /var/www/tmp
---
> ;upload_tmp_dir =
850c850
< upload_max_filesize = 200M
---
> upload_max_filesize = 2M

systemctl restart apache2
```

# htaccess

```
root@localhost:/var/www/html# apache2ctl -M
# "rewrite_module (shared)" was not seen
root@localhost:/var/www/html# a2enmod rewrite
Enabling module rewrite.
To activate the new configuration, you need to run:
  systemctl restart apache2
root@localhost:/var/www/html# systemctl restart apache2
root@localhost:/var/www/html# apache2ctl -M
# "rewrite_module (shared)" is now listed

vi /etc/apache2/sites-enabled/000-default.conf
<Directory /var/www/html>
        Options +Includes -Indexes +MultiViews
        AllowOverride All
</Directory>

<VirtualHost *:80>
        RewriteEngine on
```

# Apache2 log rotation

The default one seems to be good enough:

```
cat /etc/logrotate.d/apache2
/var/log/apache2/*.log {
    daily
    missingok
    rotate 14
    compress
    delaycompress
    notifempty
    create 640 root adm
    sharedscripts
    prerotate
        if [ -d /etc/logrotate.d/httpd-prerotate ]; then
            run-parts /etc/logrotate.d/httpd-prerotate
        fi
    endscript
    postrotate
        if pgrep -f ^/usr/sbin/apache2 > /dev/null; then
            invoke-rc.d apache2 reload 2>&1 | logger -t apache2.logrotate
        fi
    endscript
}
```

# Time

```
date
#timedatectl list-timezones
timedatectl set-timezone Europe/Berlin
date

systemctl status systemd-timesyncd
vi /etc/systemd/timesyncd.conf
# add 
# NTP=ntp.uni-osnabrueck.de
# FallbackNTP=ntp.ubuntu.com
timedatectl set-ntp 1
systemctl restart systemd-timesyncd
sleep 10
systemctl status systemd-timesyncd
```

# Apache with PHP-FPM

see also https://tecadmin.net/setup-apache-php-fpm-ubuntu-20-04/

```
sudo apt update 
sudo apt install apache2 libapache2-mod-fcgid -y

sudo apt install php8.1 php8.1-fpm -y
a2enmod proxy_fcgi setenvif
a2enconf php8.1-fpm

vim /etc/apache2/sites-available/000-default.conf
#add the following lines:
<FilesMatch \.php$>
	# 2.4.10+ can proxy to unix socket
	SetHandler "proxy:unix:/var/run/php/php8.1-fpm.sock|fcgi://localhost"
</FilesMatch>

# we use the php.ini, which was already configured with apache2
mv /etc/php/8.1/fpm/php.ini /etc/php/8.1/fpm/php.ini_orig_2023-04-23
ln -s /etc/php/8.1/apache2/php.ini /etc/php/8.1/fpm/php.ini

systemctl restart php8.1-fpm
systemctl restart apache2

# tests:
systemctl status php8.1-fpm
echo "<?php phpinfo(); ?>" > /var/www/html/info.php
# you should see "Server API FPM/FastCGI"
```

# PHPMyAdmin

```
apt-get install phpmyadmin
# phpmyadmin admin password set the same as root password
http://test.svw.info/phpmyadmin
credentials can be found in /etc/phpmyadmin/config-db.php
```

# Private Github Repo
https://github.com/tranmh/portal64.git

# Copy Database Dump
```
scp root@portal.svw.info:/root/mvdsb.sql.gz /root/
gunzip mvdsb.sql.gz
```

# Create Database
```
mysql> create database mvdsb;
mysql> create user 'portal'@'localhost' IDENTIFIED BY 'XXX'; # in /var/www/portal64/config/mivis/configuration.ini
mysql> grant all privileges on mvdsb.* to 'portal'@'localhost';
mysql> flush privileges;
```

# Import Database
```
root@localhost:~# mysql
mysql> use mvdsb
mysql> SET autocommit=0 ;
mysql> source /root/mvdsb_2023-05-14.sql; commit;
```

# Create UUID
```
mysql> ALTER TABLE person ADD COLUMN uuid varchar(36) after ID;
mysql> UPDATE person SET uuid=(SELECT uuid());
mysql> commit;
mysql> ALTER TABLE organisation ADD COLUMN uuid varchar(36) after ID;
mysql> UPDATE organisation SET uuid=(SELECT uuid());
mysql> commit;
mysql> ALTER TABLE funktion ADD COLUMN uuid varchar(36) after ID;
mysql> UPDATE funktion SET uuid=(SELECT uuid());
mysql> commit;
mysql> ALTER TABLE mitgliedschaft ADD COLUMN uuid varchar(36) after ID;
mysql> UPDATE mitgliedschaft SET uuid=(SELECT uuid());
mysql> commit;
mysql> ALTER TABLE adresse ADD COLUMN uuid varchar(36) after ID;
mysql> UPDATE adresse SET uuid=(SELECT uuid());
mysql> commit;
```
