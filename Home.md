## Installation sous Windows 10

1. Installer [Postgres 9.6](https://www.postgresql.org/download/windows/)
2. Facultativement [PostGIS 2.3](http://postgis.net/windows_downloads/) (géolocalisation)
3. Installer [RailsInstaller (Win, Ruby 2.3+)](http://railsinstaller.org/en)
4. Installer [Node.js 7.4](https://nodejs.org/en/)
4. Ajouter `C:\Program Files\PostgreSQL\9.6\bin` et `C:\Program Files\PostgreSQL\9.6\lib` dans `%PATH%`

### Créer la base de données

```
$ psql -U postgres
postgres=# CREATE ROLE hearc WITH NOINHERIT LOGIN PASSWORD 'hearc' VALID UNTIL 'infinity';
CREATE ROLE
postgres=# CREATE DATABASE hearc WITH ENCODING 'UTF8' OWNER hearc;
CREATE DATABASE
postgres=# GRANT ALL PRIVILEGES ON DATABASE hearc TO hearc;
GRANT
postgres=# \c hearc
hearc=# DROP SCHEMA IF EXISTS public CASCADE;
hearc=# CREATE SCHEMA hearc AUTHORIZATION hearc;
CREATE SCHEMA
hearc=# CREATE SCHEMA production AUTHORIZATION hearc;
CREATE SCHEMA
hearc=# CREATE SCHEMA test AUTHORIZATION hearc;
CREATE SCHEMA
hearc=# -- POSTGIS
hearc=# CREATE EXTENSION IF NOT EXISTS postgis WITH SCHEMA hearc;
CREATE EXTENSION
hearc=# CREATE EXTENSION IF NOT EXISTS postgis WITH SCHEMA production;
CREATE EXTENSION
hearc=# CREATE EXTENSION IF NOT EXISTS postgis WITH SCHEMA test;
CREATE EXTENSION
```

### Application Rails

```
$ git clone https://github.com/HE-Arc/rails-intro app
$ cd app
$ bundle
```

### Configuration

```
$ export GROUPNAME=hearc
$ export PASSWORD=hearc
$ # les migrations devraient passer.
$ rails db:migrate
$ RAILS_ENV=test rails db:migrate
```

### The End

```
$ git checkout the-end
$ bundle install
$ rails db:migrate
$ rails s
```