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

systemctl restart haproxy
```

# Cluster Node 1



# Useful Links

https://www.digitalocean.com/community/tutorials/how-to-configure-a-galera-cluster-with-mysql-on-ubuntu-18-04-servers-de
https://galeracluster.com/2021/03/installing-galera-4-with-mysql-8-on-ubuntu-20-04/
https://www.tuxlog.de/bananapi/2018/einen-proxy-fuer-den-galera-cluster/