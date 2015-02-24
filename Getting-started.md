# Getting started

RORganize require those following dependencies :
* Ruby >= 2.1
* [ImageMagick](http://www.imagemagick.org/script/binary-releases.php#unix) (for image upload)
* [Phusion passenger](https://www.phusionpassenger.com/documentation/Users%20guide%20Apache.html#installation) (for deployment)

* [Clone this repo on your server](https://github.com/nmeylan/RORganize.git)

### Step by step guide

# Step 0 : Installing Ruby and dependencies
The first step is to install Ruby!

Find here some useful resources that will helps you to install ruby.

**With a manager**
* [RVM](http://rvm.io/)
* [rbenv](https://github.com/sstephenson/rbenv#readme)

**From sources**
* [Ruby lang](https://www.ruby-lang.org/en/documentation/installation/#building-from-source)

## Installing image magick
Find here a useful [resource](http://www.imagemagick.org/script/binary-releases.php) that will helps you to install ImageMagick.


***

# Step 1 : Get RORganize
[Download RORganize](https://github.com/nmeylan/RORganize/releases)

***

# Step 2 : Configuring RORganize
## Configure database
RORganize supports as well MySQL, Postgresql or SQlite.
**TODO : add explanation on how create user with these dbms**

configure your _config/database.yml_ file : 

	production:
	adapter: # mysql2, postgresql, sqlite3
	encoding: utf8
	reconnect: false
	database: rorganize
	pool: 5
	username: your user name
	password: your password
	host: your host address

Run migration script : `rake db:create db:migrate RAILS_ENV="production" `

## Create an admin account
For the moment, only administrator can create users accounts.
Run the following rake task to create an admin accout : 

`rake db:insertion:admin_account RAILS_ENV="production" `. 

Default credentials : 

* **Login** : administrator
* **Password** : IAm@dm1n

:warning:**Remember to change default credentials after the first connection.**

## Generate default avatar for admin
`rake user:generate:identicon RAILS_ENV="production" `.

## Precompile assets
`bundle exec rake assets:precompile RAILS_ENV=production`

***

# Step 3 : Deploying RORganize
## Start with phusion-passenger
The easiest way to run RORganize is to use [phusion passenger for apache](http://www.modrails.com/documentation/Users%20guide%20Apache.html) . Follow this previous guide is really simple to set up phusion passenger for apache.

_Phusion Passenger is an application server which can directly integrate into Apache. It is designed to be easy to use, fast, stable and reliable and is used by hundreds of thousands of websites all over the world._

**Here an example of apache virtual host**

	Listen 3000
	<VirtualHost *:80>
	ServerName your_host_here : eg: rorganize.example.com

		  # !!! Be sure to point DocumentRoot to 'public'!
		DocumentRoot /your_path/RORganize/public
		  <Directory /your_path/RORganize/public>
			 # This relaxes Apache security settings.
			 AllowOverride all
			 # MultiViews must be turned off.
			 Options -MultiViews
			 #Add you custom confs here
		  </Directory>
	</VirtualHost>

Then when you have done **restart you apache service**.



## This is the end.
Now you can log in the application and start configurations.