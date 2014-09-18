In _config/initializers/devise.rb_ : 

> config.mailer_sender = "no-replay@example.com"
>   
>   #SECRET KEY
>   config.secret_key = 'generate_a_strong_key' # rake secret

>   # Configure the class responsible to send e-mails.
>    config.mailer = "Devise::Mailer"