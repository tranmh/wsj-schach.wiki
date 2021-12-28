# Server
```
configured with https://scp.strato.de/
Name: wsj-schach 
IP: 212.227.209.166 
Core: 1 vCore 
RAM: 0.5 GB 
SSD: 10 GB	
OS: Ubuntu 20.04
```

# Packages
```
root@localhost:~# apt-get install php apache2 mysql-server htop sendmail
root@localhost:~# systemctl enable mysql
root@localhost:~# systemctl status apache2
```

# Database and files from Idefix (Joomla 3.10.x)
```
scp -rp /var/www/j25wsj/htdocs/* root@212.227.209.166:/var/www/html/
scp -rp /var/mysqlbackup/cms/j25wsj_*.sql root@212.227.209.166:/var/mysqlbackup/cms/
```

# MySQL database and user
```
mysql> create database cms;
mysql> create user 'cms'@'localhost' IDENTIFIED BY 'XXX'; # /var/www/html/configuration.php
mysql> grant all privileges on cms.* to 'cms'@'localhost';
mysql> flush privileges;
```
