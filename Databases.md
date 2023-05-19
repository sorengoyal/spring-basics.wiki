## Postgres
1. Dependencies: runtimeOnly 'org.postgresql:postgresql'
2. Driver class Name: org.postgresql.Driver
3. Create a Database:
```SQL
# start postgresql server
CREATE DATABASE metadata_db;
CREATE USER admin WITH ENCRYPTED PASSWORD '123456';
GRANT ALL PRIVILEGES ON DATABASE metadata_db to admin;
\c metadata_db postgres # assuming postgres is also the name of the super user
GRANT ALL ON SCHEMA public TO admin # Only for PostgresSQL 15 Ref: (https://www.cybertec-postgresql.com/en/error-permission-denied-schema-public/)
```


