## Configuration
* Ubuntu 18.04

## setup process
* Add a sudo user and switch to new user

      sudo adduser username
      sudo adduser username sudo
      su - username

* Configure PostgreSQL Database Server

      sudo apt install postgresql

    * PostgreSQL database server will automatically start and listens on `127.0.0.1:5432`, as can be seen with the `sudo netstat -lnpt | grep postgres` command. (If your Ubuntu server doesn’t have the `netstat` command, you can run `sudo apt install net-tools` command to install it.). If you don’t see any output from the above command, then restart PostgreSQL server with below command

           sudo netstat -lnpt | grep postgres


    * Create a database for Discourse, and a database user

           sudo -u postgres psql
           CREATE DATABASE discourse;
           CREATE USER discourse_user;
           ALTER USER discourse_user WITH ENCRYPTED PASSWORD 'your_preferred_password';
           ALTER DATABASE discourse OWNER TO discourse_user;

    * Create the hstore and pg_trgm extension.

           \c discourse;
           CREATE EXTENSION hstore;
           CREATE EXTENSION pg_trgm;
           \q


    
