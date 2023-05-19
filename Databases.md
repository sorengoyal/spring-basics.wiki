## Postgres
1. Dependencies: runtimeOnly 'org.postgresql:postgresql'
2. Driver class Name: org.postgresql.Driver
3. Create a Database:
```
# start postgresql server
postgres=# CREATE DATABASE metadata_db;
postgres=# CREATE USER admin WITH ENCRYPTED PASSWORD '123456';
postgres=# GRANT ALL PRIVILEGES ON DATABASE metadata_db to admin;
```


