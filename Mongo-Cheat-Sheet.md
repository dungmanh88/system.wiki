## Mongo Backup and Restore

### Mongo Backup
`mongodump --host 127.0.0.1 --port 38128 --username user --password pass --db db --collection collection --out /data/backup`

### Mongo Restore
`mongorestore --host 127.0.0.1 --port 38129 --username user --password pass --authenticationDatabase admin  -d database   /data/restore`

## Mongo Management

### Collection Manipulation
`db.collection.remove({})`

## Debug Mongo

### Mongo Activity
```
mongostat
mongotop
```

### Mongo status
```
db.serverStatus()
db.stats()
db.collection.stats()
rs.status()
rs.conf()
sh.status()
db.serverCmdLineOpts()
```

### Check log mongo
`tail -f /var/log/mongod/mongod.log`