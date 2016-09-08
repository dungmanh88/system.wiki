## Install
```
apt-get install libpq-dev postgresql pgadmin3
pip install pgcli
```

## Change passwd
```
sudo -u postgres psql postgres
postgres=# \password postgres
Enter new password: 
Enter it again: 

Postgresql locks password by default
```

## Run console: psql or pgcli
```
sudo su - postgres
pgcli postgres
```

```
pgcli -h localhost -p 5432 -U postgres <dbname>

enter password for postgres user to get console
```

```
sudo -u postgres psql postgres
```

## Manage with database

### Show database
`\l`

### Show schema
`\dn`

### Show tables
`\dt`

### Choose database
`\c <dbname>`
