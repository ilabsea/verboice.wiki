# Setup instructions for FreePBX

Follow these steps to get Verboice running on top of a FreePBX box. These instructions assume that you already have a FreePBX system installed and running, and you are able to login as **root** to run these shell commands.

## Notes about FreePBX and conflicts with Verboice

The Fail2ban module on FreePBX can interfere with communications to a GSM gateway/SIP server if you are accessing it on its own ipaddress on the network.

Do not install IPv6 networking as this causes conflicts with Verboice.

## Prerequisites

There are some libraries and packages needed to run Verboice.

### Erlang

We will use the prebuilt binaries from [Erlang Solutions](https://www.erlang-solutions.com/). First add the repository:

```
# wget http://packages.erlang-solutions.com/erlang-solutions-1.0-1.noarch.rpm
# rpm -Uvh erlang-solutions-1.0-1.noarch.rpm
```

Then install the Erlang packages using yum:

```
# yum install -y erlang
```

### Tools and libraries

Enable the Extra Packages for Enterprise Linux (EPEL) repository first:

```
# yum install -y epel-release
```

Then install the required tools and libraries:

```
# yum install -y gcc git make openssl-devel libyaml-devel libffi-devel readline-devel zlib-devel gdbm-devel ncurses-devel libxml2-devel libxslt-devel zeromq3-devel mysql-devel nodejs festival monit
```

We will compile and install some libraries from source, so we need to add `/usr/local/lib` to the library path. To do that, create a file `/etc/ld.so.conf.d/local.conf` with the path and run `ldconfig` to update the cache:

```
# echo /usr/local/bin > /etc/ld.so.conf.d/local.conf
# ldconfig
```



=== RVM ===

[[http://rvm.beginrescueend.com/|Ruby Version Manager]] is the most convenient way to run the required version of Ruby.
First, **git** package must be installed:

{{{
install epel repository
http://www.rackspace.com/knowledge_center/article/installing-rhel-epel-repo-on-centos-5x-or-6x

# yum install git
}}}

After that we can proceed with RVM installation:

{{{
# curl -L get.rvm.io | bash -s stable
}}}

For more details about RVM setup read: [[https://rvm.io/rvm/install/]].
Now we can install the required version of Ruby:
{{{
# yum install gcc-c++ patch readline readline-devel zlib zlib-devel libyaml-devel libffi-devel openssl-devel make bzip2 autoconf automake libtool bison

It is necessary to logout and then login again before executing the following command:

# rvm install 1.9.3   (at current time of writing, version: ruby-1.9.3-p429. This will have implications in later steps)
}}}

=== Node.js ===

Rails requires a Javascript runtime to compile the assets. By default, FreePBX comes with the SpiderMonkey engine, which will cause an "Internal error: too much recursion" when running "rake assets:precompile". So be sure to install Node.js as a Javascript runtime:

{{{
su - 
yum install openssl-devel
cd /usr/local/src
wget http://nodejs.org/dist/node-latest.tar.gz
tar zxvf node-latest.tar.gz
(cd into extracted folder: ex "cd node-v0.10.3")
./configure
make
make install
}}}

=== Other packages ===

Run these commands to install other Verboice dependencies:
{{{
# yum install mercurial
# yum install libxml2-devel libxslt-devel mysql-devel   (some of these may have been installed as dependencies earlier)
# yum install curl-devel
# yum install festival
}}}

Also, **lame** must be installed from sources (it is not available as a package)
{{{
# wget http://sourceforge.net/projects/lame/files/lame/3.98.4/lame-3.98.4.tar.gz
# tar xvfz lame-3.98.4.tar.gz
# cd lame-3.98.4
# ./configure --prefix=/
# make
# make install
}}}

== Prepare MySQL database ==

Login to the MySQL console with the root user and the password set during FreePBX setup:
{{{
# mysql -u root -p (note: press enter when prompted for password if you have not set the root password)
}}}

Now run the following commands to create the database for Verboice:
{{{
create database verboice;
create user 'verboice'@'localhost';
grant all on verboice.* to 'verboice'@'localhost';
flush privileges;
exit
}}}


== Prepare Verboice ==

=== Checkout Source Code ===
Let's checkout Verboice code:

{{{
# cd /opt
# hg clone https://bitbucket.org/instedd/verboice
# rvm gemset create verboice
# cd verboice             (accept rvm security message here)
# bundle install --deployment --path .bundle --without development test
# rake assets:precompile
# rvm wrapper 1.9.3-p429@verboice "" bundle
}}}


=== Setup Database ===
Now edit the database configuration file (config/database.yml) and set the username and password for the production database:

{{{
#!yaml
production:
  adapter: mysql2
  encoding: utf8
  reconnect: false
  database: verboice
  pool: 5
  username: verboice
  password:
}}}

Load the database schema:

{{{
rake db:schema:load RAILS_ENV=production
}}}

== Setup Asterisk ==
Edit the file at config/asterisk.yml and change the paths:
{{{
sounds_dir: /var/lib/asterisk/sounds
config_dir: /usr/local/asterisk/etc/asterisk
ami_port: 5038
call_manager_port: 19000
agi_use_pipe_separator: true
}}}

=== Install Passenger (web server) ===
We will use standalone Passenger to run the web frontend:

{{{
# gem install passenger
# rvm wrapper 1.9.3@verboice "" passenger
}}}

Ensure the log file is accessible by Passenger:

{{{
# touch log/production.log
# chmod 0666 log/production.log
}}}

Check if it works fine. It'll probably compile the runtime the first time it runs (stop with Ctrl+C):
{{{
# passenger start -e production
}}}

==Install Nginx==

   # cd /opt
   # wget http://nginx.org/download/nginx-1.2.4.tar.gz
   # tar xvfz nginx-1.2.4.tar.gz
   # yum install pcre-devel
   # cd nginx-1.2.4
   # Configure with necessary module (here you'll have to change the local repository of passenger)
    ./configure --prefix=/opt/nginx --with-http_ssl_module --with-http_gzip_static_module --with-cc-opt=-Wno-error --with-pcre --add-module=/usr/local/rvm/gems/ruby-1.9.3-p385/gems/passenger-3.0.19/ext/nginx
   # make
   # make install

Place the verboice nginx.conf file into your server
   # mv /opt/nginx/conf/nginx.conf /opt/nginx/conf/nginx.conf.orig
   # nano /opt/nginx/conf/nginx.conf (copy the text from the end of this file)

 *Test to make sure it works
  # /opt/nginx/sbin/nginx
If you get no output then it's working. 
If you get nginx: [emerg] bind() to 0.0.0.0:80 failed (98: Address already in use)
then probably apache (httpd) is running
   # service httpd status
   # service httpd stop (if status was running)
   # /opt/nginx/sbin/nginx

== Setup Monit ==
Monit will be used for starting, stopping and monitoring the Verboice processes:

{{{
# yum install monit
}}}

Edit the Monit configuration file (/etc/monit.conf) and uncomment these lines:
{{{
set httpd port 2812 and
     use address localhost  # only accept connection from localhost
     allow localhost        # allow localhost to connect to the server and
}}}

Enable monit to start on boot:
{{{
# chkconfig --add monit
# chkconfig monit on
}}}

Create a new Monit configuration file for Veboice at {{{/etc/monit.d/verboice}}} with the content:

**NOTE:** Please check the exact Ruby version and patch level (1.9.3-p429), it might be different by the time of your setup.
{{{
check process verboice-nginx
  with pidfile /opt/nginx/logs/nginx.pid
  start "/opt/nginx/sbin/nginx"
  stop "/opt/nginx/sbin/nginx -s stop"
  group verboice

check process verboice-broker
  with pidfile /opt/verboice/tmp/pids/verboice_broker.pid
  start "/usr/bin/env BUNDLE_GEMFILE=/opt/verboice/Gemfile /usr/local/rvm/wrappers/ruby-1.9.3-p429@verboice/bundle exec /opt/verboice/lib/services/broker_ctl.rb start -- production"
  stop  "/usr/bin/env BUNDLE_GEMFILE=/opt/verboice/Gemfile /usr/local/rvm/wrappers/ruby-1.9.3-p429@verboice/bundle exec /opt/verboice/lib/services/broker_ctl.rb stop  -- production"
  group verboice

check process verboice-delayed-job
  with pidfile /opt/verboice/tmp/pids/delayed_job.pid
  start "/usr/bin/env BUNDLE_GEMFILE=/opt/verboice/Gemfile RAILS_ENV=production /usr/local/rvm/wrappers/ruby-1.9.3-p429@verboice/bundle exec /opt/verboice/script/delayed_job start -- production"
  stop  "/usr/bin/env BUNDLE_GEMFILE=/opt/verboice/Gemfile RAILS_ENV=production /usr/local/rvm/wrappers/ruby-1.9.3-p429@verboice/bundle exec /opt/verboice/script/delayed_job stop  -- production"
  group verboice
}}}

Now restart Monit and start Verboice services:

{{{
# /etc/init.d/monit restart
# monit -g verboice start all
}}}

== Setup Asterisk ==
Some configuration files has to be changed by hand to connect Asterisk with Verboice.
Let's add a custom context for Verboice. Edit the file /etc/asterisk/extensions_custom.conf and add:

{{{
[verboice]
exten => _X!,1,Answer
exten => _X!,n,Wait(1)
exten => _X!,n,AGI(agi://localhost:19000,,${EXTEN})

[verboice-restart]
exten => _.,1,AGI(agi://localhost:19000,${EXTEN})
}}}

Also, add an AMI account for Verboice editing the file at /etc/asterisk/manager_custom.conf:
{{{
[verboice]
secret=verboice
read=all
write=all
}}}

== Configure FreePBX ==
Now we are ready to set FreePBX to comunicate with Verboice.

=== Create Custom Destination ===
For each Verboice channel we must create a custom destination. For this go to "Tools > Custom Destinations" and add a new destination with the address: "verboice,<channel number>,1", where <channel number> is the ID of the channel create in the Verboice interface.

=== Route calls from outside ===
For calls coming from outside the Asterisk box (FXO or E1 cards for example) go to "Setup > Inbound Routes" and create a route using the Custom Destination created before as the destination of this route.

=== Route calls from inside ===
For calls generated from inside the Asterisk box (calls made from soft phones) go to "Setup > Misc Applications" and create a new application with any desired feature code number and using the Custom Destination created before as the destination of this application.


Nginx.conf (will have to change the two lines that say #CHANGE for the appropiate ruby version
{{{

#user  nobody;
worker_processes  1;

#error_log  logs/error.log;
#error_log  logs/error.log  notice;
#error_log  logs/error.log  info;

#pid        logs/nginx.pid;


events {
    worker_connections  1024;
}


http {
    passenger_root /usr/local/rvm/gems/ruby-1.9.3-p448/gems/passenger-3.0.19; #CHANGE
    passenger_ruby /usr/local/rvm/wrappers/ruby-1.9.3-p448/ruby;  #CHANGE

    include       mime.types;
    default_type  application/octet-stream;

    #log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
    #                  '$status $body_bytes_sent "$http_referer" '
    #                  '"$http_user_agent" "$http_x_forwarded_for"';

    #access_log  logs/access.log  main;

    sendfile        on;
    #tcp_nopush     on;

    #keepalive_timeout  0;
    keepalive_timeout  65;

    gzip  on;

    server {
        listen       3000;
        server_name  localhost;
        root /opt/verboice/public;
        passenger_enabled on;
        passenger_spawn_method conservative;
	client_max_body_size 8M;
    }


    # HTTPS server
    #
    #server {
    #    listen       443;
    #    server_name  localhost;

    #    ssl                  on;
    #    ssl_certificate      cert.pem;
    #    ssl_certificate_key  cert.key;

    #    ssl_session_timeout  5m;

    #    ssl_protocols  SSLv2 SSLv3 TLSv1;
    #    ssl_ciphers  HIGH:!aNULL:!MD5;
    #    ssl_prefer_server_ciphers   on;

    #    location / {
    #        root   html;
    #        index  index.html index.htm;
    #    }
    #}

}

}}}