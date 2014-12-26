Before to start check that you are using the good ruby version, this will display your current ruby version: 

`which ruby`

Then install the phusion passenger gem for your current ruby version:

`gem install passenger`

Then compile passenger module for your current ruby version:

`passenger-install-apache2-module`

`Press 1`

`Select Ruby`

This could take a while...

Copy the console output, into : _/etc/apache2/mods-available/passenger.load_

Configure your apache virtual host.

It's work.

Details : https://www.phusionpassenger.com/documentation/Users%20guide%20Apache.html#install_on_debian_ubuntu