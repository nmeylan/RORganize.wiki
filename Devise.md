# What is devise?
Devise is a flexible authentication solution for Rails based on Warden. [More info](https://github.com/plataformatec/devise)

All you have to do is to create/modify this following file :

In _config/initializers/devise.rb_ : 

    config.mailer_sender = "no-replay@example.com"   
    #SECRET KEY
    config.secret_key = 'generate_a_strong_key' # rake secret
    #Configure the class responsible to send e-mails.
    config.mailer = "Devise::Mailer"