Setup: MySQL

## Setup the mysql-server
```
sudo apt-get install -y mysql-server
```


## Create user, schema, privileges
```
mysql -u root -p
create user stackUser@localhost identified by 'stackmy5ql';
CREATE schema if not exists stackexchange_prod;
GRANT ALL PRIVILEGES ON *.* TO stackUser@'localhost';
flush privileges;
GRANT ALL PRIVILEGES ON *.* TO stackUser@'%';
flush privileges;
exit
```

- then: 
```
sudo service mysql restart
```


## Verify
```
mysql -u stackUser -p
```