Currently, migrating from ML2 to MidoNet is not possible without losing the data created with ML2.  This is currently being worked on.

To migrate from ML2 to MidoNet, follow the steps below:

**Re-create the Neutron Database**
```
 $ service neutron-server stop
 $ mysql -u root -p
 mysql> DROP DATABASE neutron;
 mysql> CREATE DATABASE neutron;
 mysql> GRANT ALL PRIVILEGES ON neutron.* TO 'neutron'@'localhost' \
        -> IDENTIFIED BY 'NEUTRON_DBPASS';
 mysql> GRANT ALL PRIVILEGES ON neutron.* TO 'neutron'@'%' \
        -> IDENTIFIED BY 'NEUTRON_DBPASS';
 mysql> exit

 $ su -s /bin/sh -c "neutron-db-manage --config-file /etc/neutron/neutron.conf \
   --config-file /etc/neutron/plugins/midonet/midonet.ini upgrade juno" neutron

 $ service neutron-server start
```

**Clean up the NSDB Data**

```
 $ service zookeeper stop
 $ rm -rf /var/lib/zookeeper/*
 # Edit the /etc/zookeeper/conf/zoo.cfg file to contain the following (assuming there are 3 ZK nodes):
 server.1=zknode1:2888:3888
 server.2=zknode2:2888:3888
 server.3=zknode3:2888:3888

 # Create the /var/lib/zookeeper/myid file and edit it to contain the host’sID.
 # Repeat this for all the Zookeeper hosts with their IDs
 $ echo 1 > /var/lib/zookeeper/myid

 $ service zookeeper start

 $ service cassandra stop
 $ rm -rf /var/lib/cassandra/*
 $ service cassandra start

 $ service tomcat7 restart
```
