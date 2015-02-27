You will learn how I deployed RORganize in a brand new Debian installation. This is more an example than a guide but can helps you to deploy your application! 

The whole installation phase took me ~40 minutes (depending of your connection bandwidth and your machine performance (for compilation phases)).

The more "tricky" part is the deployment phase, but with this guide you should easily succeed!
 
## Step 0 : Installing Ruby

### [Optional] Installing a ruby version manager
I am using RVM to manage my ruby versions.

RVM installation process [here](https://rvm.io/rvm/install)

As I am using RVM to manage my rubies versions : `curl -sSL https://get.rvm.io | bash -s stable`

Reload shell configuration :  `source /etc/profile`

Check if rvm is a function (output should be : _"rvm is a function"_) : `type rvm | head -n 1`

Display available rubies version : `rvm list known`

### Installing Ruby
Install a ruby version with RVM : `rvm install 2.2.0`

Use it as default `rvm use 2.2.0 --default`

**OR**
Install a ruby version from sources : `curl http://cache.ruby-lang.org/pub/ruby/2.2/ruby-2.2.0.tar.gz`
Unpack it, then :
    
    ./configure
    make
    sudo make install

Check which ruby you are using : `which ruby`

Ruby is installed!

# Step 1 : Installing a DBMS
I am using mysql a my DBMS (but RORganize also supports PostgreSql)
`apt-get install mysql-server mysql-client`

## Create a user
Now log into your database CLI client and create a user with granted privileges.
### MySQL
Log into mysql : `mysql --user your_login -p`

    CREATE DATABASE rorganize CHARACTER SET utf8;
    CREATE USER 'rorganize'@'localhost' IDENTIFIED BY 'password';
    GRANT ALL PRIVILEGES ON rorganize.* TO 'rorganize'@'localhost';

# PostgreSql

First create a database : `psql your_default_database -U your_login`

    CREATE ROLE rorganize LOGIN ENCRYPTED PASSWORD 'password' NOINHERIT VALID UNTIL 'infinity';
    CREATE DATABASE rorganize WITH ENCODING='UTF8' OWNER=rorganize;

# Step 2 : Installing image magick
Full manual installion process guide [here](http://www.imagemagick.org/script/binary-releases.php#unix)

On debian, I just ran : `apt-get install imagemagick`

Check if ImageMagick is successfuly installed

    convert logo: logo.gif
    identify logo.gif

Output should be something like : _logo.gif GIF 640x480 640x480+0+0 8-bit PseudoClass 256c 31.7KB 0.000u 0:00.000_

# Step 3 : Get RORganize and configure
In my case rorganize will be installed under **/var/www/RORganize**.
Assuming this configuration for the following steps.

    cd /var/www
    git clone https://github.com/nmeylan/RORganize #There are no release yet, so take master version.
    cd RORganize/
    touch config/database.yml
    vim config/database.yml

Then copy paste : 
    
    production:
      adapter: mysql2 # Also available mysql2, postgresql, sqlite3
      encoding: utf8
      reconnect: false
      database: rorganize
      pool: 5
      username: rorganize
      password: password
      host: localhost

Edit Gemfile and remove SQL adapter (_gem mysql2_, _gem pg_, _gem sqlite3_) you wont use : `vim Gemfile`

**Only if you are using mysql as DBMS**
 
    apt-get install libmysqlclient-dev
    gem install mysql2

**End of mysql exception**

Installing dependencies : `bundle install`

Migrating database : `bundle exec rake db:create db:migrate RAILS_ENV="production"`

Create system folder : `mkdir -p public/system/identicons`

## Create an admin account
Run : `bundle exec rake db:insertion:admin_account RAILS_ENV="production"`. 

Admin will have these defaults credentials : 

* **Login** : administrator
* **Password** : IAm@dm1n

:warning:**Remember to change default credentials after the first connection (_administration panel => users => click on administrator => click on edit_).**

Run to generate avatars : `bundle exec rake user:generate:identicon RAILS_ENV="production"`.

## Compile assets
Installing V8 `apt-get install libv8-dev`

Precompile assets : `bundle exec rake assets:precompile RAILS_ENV=production`

**If you get errors when running the previous command** then you should add these line in your Gemfile `vim Gemfile`

    gem 'execjs'
    gem 'therubyracer'

Then run `bundle install`

Then run again `bundle exec rake assets:precompile RAILS_ENV=production`

**End of errors exception**

## RORganize configuration
RORganize come from a default configuration, but you perhaps want to change this configuration.

`vim config/initializers/rorganize_initializer.rb `

Comments should help you to understand what you should put, if you want to change something.

## Devise configuration
Devise is a flexible authentication solution for Rails based on Warden. [More info](https://github.com/plataformatec/devise)

First generate a strong key : `bundle exec rake secret`. Copy paste the output.
All you have to do is to create/modify this following file :

`vim config/initializers/devise.rb` : 

    # To modify
    config.mailer_sender = "no-replay@example.com"   
    # To modify
    config.secret_key = 'generate_a_strong_key' # run bundle exec rake secret
    # To not modify
    #Configure the class responsible to send e-mails.
    config.mailer = "Devise::Mailer"

## Email notification configuration
If you have enabled email notification, then you should configure a smtp server.

`vim config/environments/production.rb`

Go down to the "#MAILS" comment.
Then edit : 

    config.action_mailer.default_url_options = { host: 'your host' }
    config.action_mailer.default_options = {from: 'your_email'}
     
    config.action_mailer.delivery_method = :smtp
    config.action_mailer.smtp_settings = {
         address:              'smtp.gmail.com', # set your smtp
         port:                 587,
         domain:               'example.com', # set your domain
         user_name:            '<username>',  # set the user name of the account that will send emails
         password:             '<password>',  # set the password of the account that will send emails
         authentication:       'plain',
         enable_starttls_auto: true  }
    config.active_support.deprecation = :notice

## File permissions
You should be careful that the user account running the application must have **write permission** on the following subdirectories:
- log (application log file production.log)
- tmp
- public/system (file upload)

`sudo chmod -R 755 log tmp public/system/`

# Step 4 : Deployment
The easiest way to run RORganize is to use [phusion passenger for apache](http://www.modrails.com/documentation/Users%20guide%20Apache.html) . Follow this previous guide is really simple to set up phusion passenger for apache.

_Phusion Passenger is an application server which can directly integrate into Apache. It is designed to be easy to use, fast, stable and reliable and is used by hundreds of thousands of websites all over the world._

## Passenger installation
In my case I followed [this guide](https://www.phusionpassenger.com/documentation/Users%20guide%20Apache.html#install_on_debian_ubuntu)
    
    apt-get install apache2
    sudo a2enmod rewrite
    sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 561F9B9CAC40B2F7
    sudo apt-get install apt-transport-https ca-certificates
    touch /etc/apt/sources.list.d/passenger.list
    vim /etc/apt/sources.list.d/passenger.list

Added : deb https://oss-binaries.phusionpassenger.com/apt/passenger wheezy main 

    sudo chown root: /etc/apt/sources.list.d/passenger.list
    sudo chmod 600 /etc/apt/sources.list.d/passenger.list
    sudo apt-get update

    sudo apt-get install libapache2-mod-passenger
    sudo a2enmod passenger
    sudo service apache2 restart

## Passenger gem installation
In my case I followed [this guide](https://www.phusionpassenger.com/documentation/Users%20guide%20Apache.html#rubygems_generic_install)
Please read this guide, every steps are detailed and explain what it is really happening.

    gem install passenger
    passenger-install-apache2-module

Follow instructions.
you should get output like that :

     LoadModule passenger_module /usr/local/rvm/gems/ruby-2.2.0/gems/passenger-4.0.59/buildout/apache2/mod_passenger.so

End like that :

     <IfModule mod_passenger.c>
      PassengerRoot /usr/local/rvm/gems/ruby-2.2.0/gems/passenger-4.0.59
      PassengerDefaultRuby /usr/local/rvm/gems/ruby-2.2.0/wrappers/ruby
    </IfModule>

`vim /etc/apache2/mods-enabled/passenger.load`
Then replace the default generated load snippet with:

     LoadModule passenger_module /usr/local/rvm/gems/ruby-2.2.0/gems/passenger-4.0.59/buildout/apache2/mod_passenger.so

`vim /etc/apache2/mods-enabled/passenger.conf`
Then replace the default generated load snippet with:
    
    <IfModule mod_passenger.c>
      PassengerRoot /usr/local/rvm/gems/ruby-2.2.0/gems/passenger-4.0.59
      PassengerDefaultRuby /usr/local/rvm/gems/ruby-2.2.0/wrappers/ruby
    </IfModule>


A last command and you've done : `service apache2 restart`

## Apache virtual host

    touch /etc/apache2/sites-enabled/rorganize
    vim /etc/apache2/sites-enabled/rorganize

Here my virtual host : 

     Listen 3000
    <VirtualHost *:80>
      # eg: rorganize.example.com
      ServerName localhost
      
      # !!! Be sure to point DocumentRoot to 'public'!
      DocumentRoot /var/www/RORganize/public
      <Directory /var/www/RORganize/public>
        # This relaxes Apache security settings.
        AllowOverride all
        # MultiViews must be turned off.
        Options -MultiViews
        #Add you custom confs here
      </Directory>
    </VirtualHost>

A last command and you've done : `service apache2 restart`


## Step 5 : Start the application

Start delayed job (required to send emails, optional otherwise): `RAILS_ENV=production bin/delayed_job start`

Run RORganize : `touch tmp/restart.txt`