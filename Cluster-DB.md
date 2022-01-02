# HAProxy

```
apt-get install haproxy vim
vi /etc/haproxy/haproxy.cfg
#add
listen mysql-cluster
    bind 127.0.0.1:3306
    mode tcp
    option mysql-check user haproxy_check
    balance roundrobin
    server db_cluster_node_1 82.165.222.185:3306 check # backup
listen stats
        bind 127.0.0.1:1936
        mode            http
        log             global

        stats enable
        stats hide-version
        stats refresh 30s
        stats show-node
        stats auth haproxy:haproxy

systemctl restart haproxy
```

# Cluster Node 1

see https://www.digitalocean.com/community/tutorials/how-to-configure-a-galera-cluster-with-mysql-on-ubuntu-18-04-servers-de

```
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv BC19DDBA

sudo nano /etc/apt/sources.list.d/galera.list
# with content
deb https://releases.galeracluster.com/galera-4/ubuntu focal main
deb https://releases.galeracluster.com/mysql-wsrep-8.0/ubuntu focal main

sudo nano /etc/apt/preferences.d/galera.pref
# with content
# Prefer Codership repository
Package: *
Pin: origin releases.galeracluster.com
Pin-Priority: 1001

sudo apt update

sudo apt install galera-4 mysql-wsrep-8.0
# no password using unix socket
# auth with newer sha256 instead 5.x

sudo ln -s /etc/apparmor.d/usr.sbin.mysqld /etc/apparmor.d/disable/
Cache read/write disabled: interface file missing. (Kernel needs AppArmor 2.4 compatibility patch.)
Warning: unable to find a suitable fs in /proc/mounts, is it mounted?
Use --subdomainfs to override.

sudo nano /etc/mysql/conf.d/galera.cnf
```

```
[mysqld]
binlog_format=ROW
default-storage-engine=innodb
innodb_autoinc_lock_mode=2
bind-address=0.0.0.0

# Galera Provider Configuration
wsrep_on=ON
wsrep_provider=/usr/lib/galera/libgalera_smm.so

# Galera Cluster Configuration
wsrep_cluster_name="svw_cluster"
wsrep_cluster_address="gcomm://82.165.222.185"

# Galera Synchronization Configuration
wsrep_sst_method=rsync

# Galera Node Configuration
wsrep_node_address="82.165.222.185"
wsrep_node_name="db_cluster_node_1"
```

Follow https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-with-ufw-on-ubuntu-20-04-de

```
sudo ufw status
sudo nano /etc/default/ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh
sudo ufw allow 22
sudo ufw allow 3306,4567,4568,4444/tcp
sudo ufw allow 4567/udp
sudo ufw enable
sudo ufw status
```

```
sudo systemctl enable mysql
```

```
sudo mysqld_bootstrap
mysql -u root -p -e "SHOW STATUS LIKE 'wsrep_cluster_size'"
```

```
FIXME: setting no password for mysql may breaks.
```

# Useful Links

- https://www.digitalocean.com/community/tutorials/how-to-configure-a-galera-cluster-with-mysql-on-ubuntu-18-04-servers-de
- https://galeracluster.com/2021/03/installing-galera-4-with-mysql-8-on-ubuntu-20-04/
- https://www.tuxlog.de/bananapi/2018/einen-proxy-fuer-den-galera-cluster/