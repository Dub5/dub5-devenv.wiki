### To enable uuid extension follow the next steps

1. Connect to psql as a superuser

 `$ sudo -u postgres psql`

2. User vagrant must be superuser too.

`postgres=# ALTER USER vagrant WITH SUPERUSER;`

3. Create an uuid schema

`postgres=# CREATE SCHEMA uuid;`

4. Create extension for uuid schema

`postgres=# CREATE EXTENSION uuid-ossp SCHEMA uuid`

5. Exit psql and restart postgres server

`postgress=# Ctrl+d`
`$ sudo service postgresql restart`