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


* Install Ruby 

       sudo apt remove ruby
       sudo apt install snapd

    * There are multiple versions of Ruby in the Snap store, which can be seen with: `snap info ruby`. We can install Ruby from the 2.6/stable channel.


          sudo snap install ruby --classic --channel=2.6/stable

    * To check your Ruby version number, run `ruby -v`.If this is the first time you install a Snap package on the server, you need to log out and log back in, in order to use the snap version of Ruby.Or you might need to close your console and restart it.


* Download and Configure Discourse

      sudo apt install git
      git clone https://github.com/discourse/discourse.git
      sudo mkdir /var/www/
      sudo mv discourse/ /var/www/

   * Change directory and use the latest stable release of Discourse. You can go to the [Github Release Page](https://github.com/discourse/discourse/releases) to see the latest stable version. I’m now using v2.4.1.


          cd /var/www/discourse/
          git checkout v2.4.1
          /snap/bin/gem install bundler
          sudo apt-get install gcc build-essential ruby-dev libxslt-dev libxml2-dev zlib1g-dev libpq-dev imagemagick
          RAILS_ENV=production /snap/bin/bundle config set path '/var/www/discourse/vendor/bundle/'
          RAILS_ENV=production /snap/bin/bundle install    

   * Copy the default configuration file to a new file.
 
          cp config/discourse_defaults.conf config/discourse.conf   

   * Edit the new file

          vi config/discourse.conf   

   * Configure the database connection

          # host address for db server
          # This is set to blank so it tries to use sockets first
          db_host = localhost

          # port running db server, no need to set it
          db_port = 5432

          # database name running discourse
          db_name = discourse

          # username accessing database
          db_username = discourse_user

          # password used to access the db
          db_password = your_password

          # hostname running the forum
          hostname = "community.example.com"

    * Save and close the file


    
