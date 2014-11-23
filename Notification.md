In config/environements/_environement_.rb :

  config.action_mailer.default_url_options = { host: 'example.com' }

  config.action_mailer.default_options = {from: 'no-reply@example.com'}

Delayed_job :

`rails generate delayed_job:active_record`

`rake db:migrate`

### Start/Stop job
`RAILS_ENV=production bin/delayed_job start`

`RAILS_ENV=production bin/delayed_job stop`
