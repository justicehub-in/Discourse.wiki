##### Table of Contents 
[Configuration](#configuration)  
[Add sudo user](#add-a-sudo-user-and-switch-to-new-user)  
[Configure DataBase](#configure-postgreSQL-database-server)  
[Install Ruby](#install-ruby)    
[Download Discourse](#download-and-configure-discourse)  
[Start Discourse](#start-discourse)  
[Configure Nginx](#configure-nginx-reverse-proxy)  
[Enable HTTPS](#enable-https)  
[Create Admin Account](#Create-admin-account)  
[Configure Sidekiq](#configure-background-processing-service:-sidekiq)  
[Discourse Systemd](#create-systemd-service-for-discourse)  
[Configure SMTP](#configure-smtp)  
[Email Troubleshoot](#unable-to-send-email)  
[Optimize RAM Usage](#optimize-ram-usage)  
[Upgrade Discourse](#upgrade-discourse)  

## Configuration
* Ubuntu 18.04

## setup process
* #### Add a sudo user and switch to new user

      sudo adduser username
      sudo adduser username sudo
      su - username

* #### Configure PostgreSQL Database Server

      sudo apt install postgresql

    * PostgreSQL database server will automatically start and listens on `127.0.0.1:5432`, as can be seen with the `sudo netstat -lnpt | grep postgres` command. (If your Ubuntu server doesn’t have the `netstat` command, you can run `sudo apt install net-tools` command to install it.). If you don’t see any output from the above command, then restart PostgreSQL server with below command

          sudo systemctl start postgresql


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


* #### Install Ruby 

       sudo apt remove ruby
       sudo apt install snapd

    * There are multiple versions of Ruby in the Snap store, which can be seen with: `snap info ruby`. We can install Ruby from the 2.6/stable channel.


          sudo snap install ruby --classic --channel=2.6/stable

    * To check your Ruby version number, run `ruby -v`.If this is the first time you install a Snap package on the server, you need to log out and log back in, in order to use the snap version of Ruby.Or you might need to close your console and restart it.


* #### Download and Configure Discourse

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
          hostname = "discourse.justicehub.in"

    * Save and close the file


* #### Start Discourse

    * Install required packages.

           sudo apt install redis-server optipng pngquant jhead jpegoptim gifsicle

    * Edit the production environment config file.

           vi /var/www/discourse/config/environments/production.rb 

    * Add the following code as the fifth line.

           require 'uglifier'

    * Replace line `config.assets.js_compressor = :uglifier` with

           config.assets.js_compressor = Uglifier.new(harmony: true)

    * Save and close the file. Then run the following command to initialize the database. If you see any errors during this step, simply run the command again.

           RAILS_ENV=production /snap/bin/bundle exec rake db:migrate

    * we will compile static assets such as JavaScript, but before doing that, we need to edit below file.

           vi /var/www/discourse/lib/tasks/assets.rake

    * We need to find the lines that contain brotli and comment them out to disable Brotili compression, because the JavaScript files will be compressed with Gzip. If Gzip and Brotili compression are both enabled, there will be some annoying errors when we compile the assets. Find the following line (line 273) and comment it out.

           brotli(path, max_compress)

    * Save and close the file. Next, run the following command to compile assets.

           RAILS_ENV=production /snap/bin/bundle exec rake assets:precompile

    * Edit the puma.rb file

           vi  /var/www/discourse/config/puma.rb

    * Replace the line `APP_ROOT = '/home/discourse/discourse'` with following

           APP_ROOT = '/var/www/discourse'

    * Save and close the file. Then create the sockets and process ID directory.

           mkdir /var/www/discourse/tmp/sockets/
           mkdir /var/www/discourse/tmp/pids/ 

    * Start Discourse.
 
           RAILS_ENV=production bundle exec puma -C /var/www/discourse/config/puma.rb


    * Discourse would be listening now on Unix socket: /var/www/discourse/tmp/sockets/puma.sock. Sample output:

           [24161] Puma starting in cluster mode...
           [24161] * Version 4.3.1 (ruby 2.6.6-p146), codename: Mysterious Traveller
           [24161] * Min threads: 8, max threads: 32
           [24161] * Environment: development
           [24161] * Process workers: 4
           [24161] * Preloading application
           [24161] * Listening on unix:///var/www/discourse/tmp/sockets/puma.sock
           [24161] ! WARNING: Detected 4 Thread(s) started in app boot:
           [24161] ! #<Thread:0x000055c7d2b72d08@/var/www/discourse/vendor/bundle/ruby/2.6.0/gems/concurrent-ruby-1.1.6/lib/concurrent-            ruby/concurrent/atomic/ruby_thread_local_var.rb:38 sleep_forever> - /var/www/discourse/vendor/bundle/ruby/2.6.0/gems/concurrent-ruby-1.1.6/lib/concurrent-ruby/concurrent/atomic/ruby_thread_local_var.rb:40:in `pop'
           [24161] ! #<Thread:0x000055c7d543cfb8@/var/www/discourse/vendor/bundle/ruby/2.6.0/gems/message_bus-2.2.3/lib/message_bus.rb:667    sleep> - /var/www/discourse/vendor/bundle/ruby/2.6.0/gems/redis-4.1.3/lib/redis/connection/ruby.rb:68:in `select'
           [24161] ! #<Thread:0x000055c7d543cd88@/var/www/discourse/vendor/bundle/ruby/2.6.0/gems/message_bus-2.2.3/lib/message_bus/timer_thread.rb:38 sleep> - /var/www/discourse/vendor/bundle/ruby/2.6.0/gems/message_bus-2.2.3/lib/message_bus/timer_thread.rb:123:in `sleep'
           [24161] ! #<Thread:0x000055c7d5f04680@lib/discourse.rb:708 sleep> - lib/discourse.rb:711:in `sleep'
           [24161] * Daemonizing...


* #### Configure Nginx Reverse Proxy

    * Install Nginx web server from the default Ubuntu 18.04 software repository.

            sudo apt install nginx

    * Copy the sample Nginx virtual host configuration file.

            sudo cp /var/www/discourse/config/nginx.sample.conf /etc/nginx/conf.d/discourse.conf

    * Edit the new file.

            sudo vi /etc/nginx/conf.d/discourse.conf

    * Find the following lines and comment them out because we are going to use puma.

            upstream discourse {
            server unix:/var/www/discourse/tmp/sockets/thin.0.sock;
            server unix:/var/www/discourse/tmp/sockets/thin.1.sock;
            server unix:/var/www/discourse/tmp/sockets/thin.2.sock;
            server unix:/var/www/discourse/tmp/sockets/thin.3.sock;}

    * Find the following lines and uncomment them.

            # upstream discourse {
            #       server unix:/var/www/discourse/tmp/sockets/puma.sock;
            # }  

     * Find the line `server_name enter.your.web.hostname.here;` and Change the server name. Don’t forget to add DNS A record for the domain name.

            server_name discourse.justicehub.in;

     * Nginx by default doesn’t support Brotli compression, so comment out the following line.

            brotli_static on;

     * Save and close the file. Create the cache directory.

            sudo mkdir -p /var/nginx/cache/

     * Test Nginx configuration.
   
            sudo nginx -t

     * If the test is successful, reload Nginx for the changes to take effect.

            sudo systemctl reload nginx

     * Now you should be able to see the Discourse forum at http://discourse.justicehub.in



* #### Enable HTTPS
   
     * To encrypt HTTP traffic, we can enable HTTPS by installing a free TLS certificate issued from Let’s Encrypt. Run the following command to install Let’s Encrypt client (certbot) on Ubuntu 18.04 server.

            sudo apt install certbot python3-certbot-nginx


     * Run the following command to obtain and install TLS certificate.

            sudo certbot --nginx --agree-tos --redirect --hsts --staple-ocsp --email you@example.com -d discourse.justicehub.in


     * The certificate should now be obtained and automatically installed. And you can access Discourse forum via HTTPS `(https://discourse.justicehub.in)`.

     * If Firefox shows a yellow triangle in the browser address bar, that’s because some images are still served on HTTP protocol. To solve this problem, you can edit the Discourse Nginx configuration file.

            sudo vi /etc/nginx/conf.d/discourse.conf

     * Add the following line in the SSL server block to upgrade insecure requests.

            add_header Content-Security-Policy upgrade-insecure-requests;

     * Save and close the file. And reload Nginx.

            sudo nginx -t
            sudo systemctl reload nginx


* #### Create Admin Account

     * Go to the discourse directory (/var/www/discourse/) and run the following command to create an admin account.

            RAILS_ENV=production /snap/bin/bundle exec rake admin:create

     * You will be asked to enter an email address and password for the admin account.After that, restart Discourse.

            RAILS_ENV=production bundle exec pumactl -P /var/www/discourse/tmp/pids/puma.pid restart


     * Now refresh the Discourse web page and you will be able to login. If you see the 502 bad gateway error, then the restart command wasn’t successful, you need to start Discourse with:

            RAILS_ENV=production bundle exec puma -C /var/www/discourse/config/puma.rb


    * Once logged in, you can start the setup wizard. (https://discourse.justicehub.in/wizard) and follow the instructions to finish the installation. 



* #### Configure background Processing Service: Sidekiq

    * Sidekiq is an open source job scheduler. Many tasks, like sending emails, are executed asynchronously by sidekiq. Edit the sidekiq.yml file.`vi /var/www/discourse/config/sidekiq.yml`

    * Add the following lines to the end of the file. This configuration is suitable for a Discourse forum with low user activity and RAM. If there are lots of users activities, consider doubling the concurrency and number of queues.

           production:
              :concurrency: 2
              :queues:
                   - [critical, 4]
                   - [default, 2]
                   - [low]
                   - [ultra_low]   

    * Save and close the file. Then create a Systemd service for sidekiq.

            sudo nano /etc/systemd/system/discourse-sidekiq.service


    * Add the following lines in the file. Replace username with your real username.

            [Unit]
            Description=Discourse sidekiq background processing service
            After=multi-user.target

            [Service]
            Type=simple
            User=username
            PIDFile=/var/www/discourse/tmp/pids/sidekiq.pid
            WorkingDirectory=/var/www/discourse
            Environment=RAILS_ENV=production
            ExecStart=/snap/bin/bundle exec sidekiq -C config/sidekiq.yml
            Restart=on-failure
            RestartSec=5

            [Install]
            WantedBy=multi-user.target

     * Save and close the file. Then start and enable this service.

            sudo systemctl start discourse-sidekiq
            sudo systemctl enable discourse-sidekiq

     * Check the status. Make sure it’s runing.

            sudo systemctl status discourse-sidekiq

* #### Create Systemd Service for Discourse
 
     * First, stop the current Discourse process with

            cd /var/www/discourse/
            RAILS_ENV=production /snap/bin/bundle exec pumactl -P /var/www/discourse/tmp/pids/puma.pid stop

     * Then edit the puma.rb file.

            vi /var/www/discourse/config/puma.rb

     * Comment out the following two lines (Add the # symbol at the beginning of each line) because Systemd will handle process ID and daemonization.

            pidfile "#{APP_ROOT}/tmp/pids/puma.pid"
            daemonize true

     * Next, create a Systemd service for Discourse.

            sudo vi /etc/systemd/system/discourse.service

     * Add the following lines in the file.  Replace username with your real username.

           [Unit]
           Description=Discourse service

           [Service]
           Type=simple
           User=username
           PIDFile=/var/www/discourse/tmp/pids/puma.pid
           WorkingDirectory=/var/www/discourse
           Environment=RAILS_ENV=production
           ExecStart=/snap/bin/bundle exec puma -C config/puma.rb
           Restart=on-failure
           RestartSec=5

           [Install]
           WantedBy=multi-user.target

     * Save and close the file. Then start and enable this service.

           sudo systemctl start discourse
           sudo systemctl enable discourse

     * Check the status. Make sure it’s running.

           sudo systemctl status discourse



* #### Configure SMTP

     * Discourse needs to send emails so that visitors can register account on your forum and receive notifications. To edit SMTP settings, open the `discourse.conf` file.

           vi /var/www/discourse/config/discourse.conf

     * You can find the following lines to configure SMTP server. Normally you would want to use 587 as the SMTP port. The below is an example configuration for gmail as your mail server. Use the configuration provided by your mail server below.

           # hostname running the forum
           hostname = "discourse.justicehub.in"

           # backup hostname mainly for cdn use
           backup_hostname =

           # address of smtp server used to send emails
           smtp_address = "smtp.gmail.com"

           # port of smtp server used to send emails
           smtp_port = 587

           # domain passed to smtp server
           smtp_domain =

           # username for smtp server
           smtp_user_name = 'tech@justicehub.in'

           # password for smtp server
           smtp_password = 'password'

           # smtp authentication mechanism
           smtp_authentication = login

           # enable TLS encryption for smtp connections
           smtp_enable_start_tls = true

           # mode for verifying smtp server certificates
           # to disable, set to 'none'
           smtp_openssl_verify_mode = 'none'

           # From: address
           notification_email = "info@justicehub.in"



    * After saving the SMTP settings, restart Discourse service.

           sudo systemctl restart discourse

    * Then you can test email sending in your Discourse admin dashboard.


* #### Unable to Send Email

    * If your Discourse instance doesn’t send emails and you see the following message on the Discourse web page,

            All outgoing email has been globally disabled by an administrator. No email notifications of any kind will be sent.

    * you need to go to Settings -> Email, set disable emails to no. Then restart Discourse.

            sudo systemctl restart discourse discourse-sidekiq

    * If you are getting error `There was a problem sending the test email. Please double-check your mail settings, verify that your host is not blocking mail connections, and try again.` while sending test mail please use (https://meta.discourse.org/t/troubleshooting-email-on-a-new-discourse-install/16326/2) to troubleshoot.

    * If you are using gmail mail server try below steps to troubleshoot.

            - you might receive a mail from google for security alert. Go to your mail and verify it. 
            - Go to `https://www.google.com/settings/security/lesssecureapps` and enable lesssecureapps access for your gmail account.
            - Go to `http://www.google.com/accounts/DisplayUnlockCaptcha`, login with your gmail account and click continue.
            - wait for 5 mins and try re-sending test mail.

    * If you are able to send test mails, but not other mails e.g. invitation, registration mail, then probably there is some problem with your sidekiq configuration. Please go to `https://discourse.justicehub.in/sidekiq`, go to 'busy' tab and check if there are any tasks failed or pending.

            - vi /var/www/discourse/config/sidekiq.yml
            - make sure your configuration looks something like below
                   production:
                     :concurrency: 2
                     :queues:
                        - [critical, 4]
                        - [default, 2]
                        - [low]
                        - [ultra_low]
            - double check it says 'production' and not 'development' in above configuration
            - save and close the file 
            - sudo systemctl restart discourse-sidekiq
            - sudo systemctl restart discourse
            - wait for a minute and then retry sending the mail.   
 

* #### Optimize RAM Usage

     * The default puma configuration makes Discourse use a lot of RAM. By default, my Discourse uses 4 workers, 8 minimal threads, 32 maximal threads. If your RAM isn’t enough, the redis server will be stopped. To reduce RAM usage, you can decrease the number of workers and threads in puma.rb file.

            nano /var/www/discourse/config/puma.rb

     * Find the following two lines.

            workers "#{num_workers}"
            threads 8, 32

     * You can change the values like below, which tells puma to use 2 workers, 4 minimal threads and 16 maximal threads. This setting is suitable for servers with only 1GB RAM.

            workers 2
            threads 4, 16

    * Save and close the file. Then restart the Discourse service.

            sudo systemctl restart discourse

   

* #### Upgrade Discourse


    * To upgrade Discourse, first stop the service.

           sudo systemctl stop discourse

    * Go to the Discourse installation directory.

           cd /var/www/discourse/

    * Get new tags from the Github repository.

           git fetch --tags

    * Before checking out the latest stable version, I recommend backing up the configuration file to your home directory.

           cp config/puma.rb ~
           cp config/environments/production.rb ~
           cp config/sidekiq.yml ~
           cp config/discourse.conf ~

    * Then delete the Gemfile.lock file.

           rm Gemfile.lock

    * And check out the latest stable version. For instance,

           git checkout v2.4.5

    * Install dependencies for the new Discourse version. This process could use a lot of RAM.

           RAILS_ENV=production bundle install --path vendor/bundle/

    * Edit the assets.rake file.

           vi /var/www/discourse/lib/tasks/assets.rake

    * Find the following line (line 273) and comment it out.

           brotli(path, max_compress)

    * Save and close the file. Next, run the following commands to prepare for production.

           RAILS_ENV=production bundle exec rake db:migrate
           RAILS_ENV=production bundle exec rake assets:precompile

    * Then you can check if the new puma.rb configuration file has added some new lines, compared to the original file. If there’s nothing new, then you can simply replace the file with the original one.

           mv ~/puma.rb /var/www/discourse/config/puma.rb
           mv ~/production.rb /var/www/discourse/config/environments/production.rb
           mv ~/sidekiq.yml /var/www/discourse/config/sidekiq.yml

    * Finally, start Discourse.

           sudo systemctl start discourse

