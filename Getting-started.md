# Getting started

Prerequisites :
* Ruby >= 2.1
* A dbms (Mysql or Postgresql)
* Imagemagick

You can find the full step installation guide [here](https://github.com/nmeylan/RORganize/wiki/Full-step-installation)

Note : in this guide, Ruby refers to MRI(CRuby), for the moment RORganize wasn't tested with other implementations as JRuby or Rubinius.

# Quick RORganize installation
Assuming you got a dbms installed, you know how to deploy a rails app, and get prerequisites Install.

It should takes you only 15 minutes, if you are familiar with rails and ruby it should take you even less!

## Step 0 : Get rorganize
In my case rorganize will be installed under **/var/www/RORganize**.
Assuming this configuration for the following steps.

    cd /var/www
    git clone https://github.com/nmeylan/RORganize #There are no release yet, so take master version.
    cd RORganize/

## Step 1 : Configure database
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

## Step 2 : install gems
Edit Gemfile and remove SQL adapter (_gem mysql2_, _gem pg_, _gem sqlite3_) you wont use : `vim Gemfile`

**Only if you are using mysql as DBMS**
 
    apt-get install libmysqlclient-dev
    gem install mysql2

**End of mysql exception**

Installing dependencies : `bundle install`

Migrating database : `bundle exec rake db:create db:migrate RAILS_ENV="production"`

Create system folder : `mkdir -p public/system/identicons`

## Step 3 : Create an admin account
Run : `bundle exec rake db:insertion:admin_account RAILS_ENV="production"`. 

Admin will have these defaults credentials : 

* **Login** : administrator
* **Password** : IAm@dm1n

:warning:**Remember to change default credentials after the first connection (_administration panel => users => click on administrator => click on edit_).**

Run to generate avatars : `bundle exec rake user:generate:identicon RAILS_ENV="production"`.

## Step 4 : Compile assets
Installing V8 `apt-get install libv8-dev`

Precompile assets : `bundle exec rake assets:precompile RAILS_ENV=production`

**If you get errors when running the previous command** then you should add these line in your Gemfile `vim Gemfile`

    gem 'execjs'
    gem 'therubyracer'

Then run `bundle install`

Then run again `bundle exec rake assets:precompile RAILS_ENV=production`

**End of errors exception**

## Step 5 : Configure the application
RORganize come from a default configuration, but you perhaps want to change this configuration.

`vim config/initializers/rorganize_initializer.rb `

Comments should help you to understand what you should put, if you want to change something.

## Step 6 : Devise configuration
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

## [Optional] Step 7 : Email notification configuration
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

## Step 8 : File permissions
You should be careful that the user account running the application must have **write permission** on the following subdirectories:
- log (application log file production.log)
- tmp
- public/system (file upload)

`sudo chmod -R 755 log tmp public/system/`

## Step 11 : Create secrets.yml
```touch config/secrets.yml```
```vim config/secrets.yml```
    
    production:
       secret_key_base: 'your_key # rake secret'
       secret_token: 'your_token # rake secret'

## Step 10 : Run the application

Start delayed job (required to send emails, optional otherwise): `RAILS_ENV=production bin/delayed_job start`

Run RORganize : `touch tmp/restart.txt`