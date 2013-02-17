Setup: MySQL

## Setup the mysql-server
`sudo apt-get install -y mysql-server`


## Create user
```
mysql -u root -p

create user restUser@localhost identified by 'somepass';

CREATE schema if not exists rest_prod;

GRANT ALL ON *.* TO restUser;
``` 
