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


### Commands
#### Connect to a database 'db' as a user 'user'
\c db user

#### list all tables (relations)
\dt

#### list all databases
\l

#### PostGIS
Setup - https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Appendix.PostgreSQL.CommonDBATasks.PostGIS.html
#### Commands
```sql
CREATE TABLE GeoTest(id SERIAL PRIMARY KEY, geom geometry(POLYGON));

INSERT INTO geotest (id, geom)
VALUES (1, ST_GeomFromGeoJSON('{"type":"Polygon","coordinates":[[[10.0,10.0],[12.0,12.0],[13.0,13.0],[10.0,10.0]]]}'));

SELECT id,  ST_AsText(geom) as geom FROM GeoTest
```

## MYSQL

To login

```
mysql -u root # if root has no password
mysql -u root -p # if root has password
```

### Commands
```sql
CREATE DATABASE blog
CREATE USER 'myuser'@'localhost' IDENTIFIED BY 'mypassword'
GRANT ALL PRIVILEGES ON blog.'*' TO 'myuser'@'localhost'

mysql blog -u blog 

```

Differences from PostgresSQL
1. port is 3306
2. 
