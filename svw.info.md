# Server
```
configured with https://scp.strato.de/
Name: svw.info 
IP: 212.227.75.118
Core: 1 vCore 
RAM: 0.5 GB 
SSD: 40 GB	
OS: Ubuntu 20.04
```

# Packages
```
apt-get install php apache2 mysql-server htop sendmail vim php7.4-mysqli -y
systemctl enable mysql
systemctl status apache2
apt-get install php-mysql -y
apt-get install php-curl php-gd php-mbstring php-xml php-xmlrpc php-soap php-intl php-zip -y
systemctl restart apache2
```

# MySQL create database and user
```
mysql> create database cms;
mysql> create user 'cms'@'localhost' IDENTIFIED BY 'XXX'; # /var/www/html/configuration.php
mysql> grant all privileges on cms.* to 'cms'@'localhost';
mysql> flush privileges;
```

# php.ini

```
mkdir /var/www/tmp
chown -R www-data:www-data /var/www/tmp

root@localhost:/etc/php/7.4/apache2# diff php.ini php.ini.orig_2021-12-30
215c215
< output_buffering = Off
---
> output_buffering = 4096
694c694
< post_max_size = 200M
---
> post_max_size = 8M
842c842
< upload_tmp_dir = /var/www/tmp
---
> ;upload_tmp_dir =
846c846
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

# ssh authorized_keys from Idefix

```
scp /root/.ssh/authorized_keys root@212.227.75.118:/root/.ssh/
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
    postrotate
                if invoke-rc.d apache2 status > /dev/null 2>&1; then \
                    invoke-rc.d apache2 reload > /dev/null 2>&1; \
                fi;
    endscript
    prerotate
        if [ -d /etc/logrotate.d/httpd-prerotate ]; then \
            run-parts /etc/logrotate.d/httpd-prerotate; \
        fi; \
    endscript
}
```

# Mail forwarding of root user

```
 echo "it@svw.info, /root/mailbox" > /root/.forward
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

# Backup

TODO, need to check cyber proctection console.

# Apache with PHP-FPM

see also https://tecadmin.net/setup-apache-php-fpm-ubuntu-20-04/

```
sudo apt update 
sudo apt install apache2 libapache2-mod-fcgid -y

sudo apt install php7.4 php7.4-fpm -y
a2enmod proxy_fcgi setenvif
a2enconf php7.4-fpm

vim /etc/apache2/sites-available/000-default.conf
#add the following lines:
<FilesMatch \.php$>
	# 2.4.10+ can proxy to unix socket
	SetHandler "proxy:unix:/var/run/php/php7.4-fpm.sock|fcgi://localhost"
</FilesMatch>

# we use the php.ini, which was already configured with apache2
mv /etc/php/7.4/fpm/php.ini /etc/php/7.4/fpm/php.ini_orig_2021-12-30
ln -s /etc/php/7.4/apache2/php.ini /etc/php/7.4/fpm/php.ini

systemctl restart php7.4-fpm
systemctl restart apache2

# tests:
systemctl status php7.4-fpm
echo "<?php phpinfo(); ?>" > /var/www/html/info.php
# you should see "Server API FPM/FastCGI"
```

# Resize / from 20GB to 40GB

using https://www.strato.de/faq/server/was-ist-beim-veraendern-der-block-storage-groesze-zu-beachten/#LVM-Ubuntu

# Database and files from Idefix (Joomla 3.10.x)
```
scp -rp /var/mysqlbackup/cms/j25svw_*.sql root@212.227.75.118:/var/mysqlbackup/cms/

scp -rp /var/www/j25svw/htdocs.tar.gz root@212.227.75.118:/var/www/
mkdir -p /var/mysqlbackup/cms/
root@localhost:/var/www# tar xfvz htdocs.tar.gz
root@localhost:/var/www# mv htdocs html
root@localhost:/var/www# chown -R www-data:www-data html

#chmod -R 777 /var/lib/php/sessions
```

# Useful links

- https://docs.joomla.org/How_do_you_recover_or_reset_your_admin_password%3F
- https://docs.joomla.org/Joomla_3.x_to_4.x_Step_by_Step_Migration
- https://tecadmin.net/setup-apache-php-fpm-ubuntu-20-04/
- https://www.digitalocean.com/community/tutorials/how-to-set-up-time-synchronization-on-ubuntu-20-04
- https://www.rz.uni-osnabrueck.de/Dienste/NTP/ubuntu.htm
- https://github.com/joomla-docker/docker-joomla
- https://serverspace.io/support/help/how-to-get-lets-encrypt-ssl-on-ubuntu/
- https://www.strato.de/faq/server/was-ist-beim-veraendern-der-block-storage-groesze-zu-beachten/#LVM-Ubuntu