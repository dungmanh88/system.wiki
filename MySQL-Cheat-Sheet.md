## Dump

### Freeze mysql before dumping
`mysql -u root -p -Ane "flush tables with read lock; select sleep(86400);"`

### Dump database
`mysqldump -u root -p --single-transaction --routines --triggers --events --add-drop-database --add-drop-table --databases <dbname> --master-data=2 --extended-insert --quick --log-error=/tmp/<dbname>.dump.log > /root/<dbname>.dump`

### Dump all databases
`mysqldump -u root -p --single-transaction --routines --triggers --events --add-drop-database --add-drop-table --all-databases --master-data=2 --extended-insert --quick --log-error=/tmp/all.dbs.dump.log > /root/all.dbs.dump`

### Dump tables in a database
`mysqldump -u root -p --single-transaction --routines --triggers --events --add-drop-database --add-drop-table <dbname> <tblname1> <tblname2> --master-data=2 --extended-insert --quick --log-error=/tmp/tbls.dump.log > /root/tbls.dump`

### Dump metadata
```
Use --no-data
mysqldump -u root -p --single-transaction --routines --triggers --events --no-data --master-data=2 --databases <dbname> --extended-insert --quick --log-error=/tmp/<dbname>.nodata.dump.log > /root/<dbname>.nodata.dump
```
