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

## Run pgcli or psql
```
sudo su - postgres
pgcli postgres
```

```
sudo -u postgres psql postgres
```

## Show database via pgcli
```
postgres@(none):postgres> \l
```

### Show schema via pgcli
```
postgres@(none):postgres> \dn
```