# Getting started

All you need to run RORganize is 
* Ruby >= 1.9.3 
* Rails >= 4.0
* Clone this repo on your server

RORganize start as all rails application and doesn't require any particular configuration.

## Configure database
RORganize use MySQL.
Create a db schema for your RORganize application's database. For example create a schema called **rorganize**

configure your _config/database.yml_ file : 

	production:
	adapter: mysql2
	encoding: utf8
	reconnect: false
	database: rorganize
	pool: 5
	username: your user name
	password: your password
	host: your host address

Run migration script : `rake db:migrate RAILS_ENV="production" `

## Precompile assets
`bundle exec rake assets:precompile`