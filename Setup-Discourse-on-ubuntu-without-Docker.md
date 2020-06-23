## Configuration
* Ubuntu 18.04

## setup process
* Add a sudo user and switch to new user

      sudo adduser username
      sudo adduser username sudo
      su - username

* Configure PostgreSQL Database Server

      sudo apt install postgresql

    *   _PostgreSQL database server will automatically start and listens on `127.0.0.1:5432`, as can be seen with the following command. (If your Ubuntu server doesn’t have the `netstat` command, you can run `sudo apt install net-tools` command to install it.)_


    
