## Install
```
rpm -ivh mysql57-community-release-el6-8.noarch.rpm
yum -y install mysql-connector-python
rpm -ivh mysql-utilities-1.6.4-1.el6.noarch.rpm
```

## Prerequisites
* Mysql 5.6.10 or later for mysql server managed by fabric: Enable GTID, binlog (must use innodb), log_slave_updates, server_id
* Mysql 5.6.x or later for backing store
* Python 2.6 or later for mysqlfabric utilities
* Fabric connector: Connector/Python 1.2.1 or later

## Setup

### Create account

#### On backing store server
```
GRANT ALTER, CREATE, CREATE VIEW, DELETE, DROP, EVENT, INDEX, INSERT, REFERENCES, SELECT, UPDATE ON \`mysql_fabric\`.* TO 'fabric_store'@'localhost' IDENTIFIED BY 'secret';
```