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

## Run pgcli
```
sudo su - postgres
pgcli postgres
```