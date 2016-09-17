## Dump

### Freeze mysql before dumping
`mysql -u root -p -Ane "flush tables with read lock; select sleep(86400);"`

### Dump database
`mysqldump -u root -p --single-transaction --routines --triggers --events --add-drop-database --add-drop-table --databases <dbname> --master-data=2 --extended-insert --quick --log-error=/tmp/<dbname>.dump.log > /root/<dbname>.dump`

### Dump all databases
`mysqldump -u root -p --single-transaction --routines --triggers --events --add-drop-database --add-drop-table --all-databases --master-data=2 --extended-insert --quick --log-error=/tmp/all.dbs.dump.log > /root/all.dbs.dump`

### Dump all databases exclude something
```
list=`mysql -u root -p -Ane "show databases" | grep -Ev "^(Database|mysql|performance_schema|information_schema)$"`

mysqldump -u root -p --single-transaction --routines --triggers --events --add-drop-database --add-drop-table --databases $list --master-data=2 --extended-insert --quick --log-error=/tmp/some.dbs.dump.log > /root/some.dbs.dump
```
### Dump tables in a database
`mysqldump -u root -p --single-transaction --routines --triggers --events --add-drop-database --add-drop-table <dbname> <tblname1> <tblname2> --master-data=2 --extended-insert --quick --log-error=/tmp/tbls.dump.log > /root/tbls.dump`

### Dump metadata
```
Use --no-data
mysqldump -u root -p --single-transaction --routines --triggers --events --no-data --master-data=2 --databases <dbname> --extended-insert --quick --log-error=/tmp/<dbname>.nodata.dump.log > /root/<dbname>.nodata.dump
```

## User Management

### Create account
```
mysql> grant index, create temporary tables, create view, show view, create routine, alter routine, trigger, delete, insert, select, update, execute on `test`.* to 'user'@'host' identified by 'auth_string';
mysql> flush privileges;
```

### Get user grants
`pt-show-grants --user=root --ask-pass > mysql.users.clone.sql`

### Set password for current user
`alter user user() identified by 'auth_string'`

### Get default password in mysql 5.7
`grep 'temporary password' /var/log/mysqld.log`

### Change root password
`mysql_secure_installation`

### Reset root password
```
service mysqld start --skip-grant-tables --skip-networking
mysql
mysql> flush privileges;
mysql> alter user 'root'@'localhost' identified by 'auth_string';
or
mysql> set password for 'root'@'localhost' = password('auth_string');
```

## Re-initialize mysql datadir

### mysql 5.6 and earlier
```
mysql_install_db
chown -R mysql:mysql /var/lib/mysql
```

### mysql 5.7 and later
```
mysqld --initialize
chown -R mysql:mysql /var/lib/mysql
```

## Debug
```
tail -f /var/log/mysqld.log
pt-summary
pt-mysql-summary --user=root --ask-pass
mysql> show engine innodb status\G
mysql> show full processlist\g
mysql> show global status like '%Threads_running%';
mysql> show global status like '%Threads_cached%';
mysql> show global variables like '%read_only%';
```

## Resolve replication problem

### Skip slave counter
```
mysql> stop slave;
mysql> set global SQL_SLAVE_SKIP_COUNTER = 1;
mysql> start slave;
```

### Skip errors
```
Enter your config
slave_skip_errors = <error_id_1>,<error_id_2>
```

## Filter output

### Filter by less
```
mysql> pager less
reference to `which less` on system
mysql> show engine innodb status\G
```

### Customize by filtering file
```
vi /tmp/filter.sql
#!/bin/bash
grep -A 6 -i "BUFFER POOL AND MEMORY"
chown mysql:mysql /tmp/filter.sql && chmod u+x /tmp/filter.sql
```
```
mysql> pager /tmp/filter.sql
reference to /tmp/filter.sql on system
mysql> show engine innodb status\G
```

### Disable filter
`mysql> nopager`

## Work with character set and collate
```
show collation like 'utf8%';
select _utf8'ê' collate utf8_unicode_520_ci = _utf8'e' collate utf8_unicode_520_ci as equal;
```