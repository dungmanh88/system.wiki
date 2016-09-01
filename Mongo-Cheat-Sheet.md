```
mongodump --host 127.0.0.1 --port 38128 --username user --password pass --db db --collection collection --out /data/backup

mongorestore --host 127.0.0.1 --port 38129 --username user --password pass --authenticationDatabase admin  -d database   /data/restore

db.collection.remove({})
```