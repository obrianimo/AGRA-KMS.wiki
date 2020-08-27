In order to use the Forgot Your Password features the Agra KMS application must be able to send email to users.  That features is implemented using Amazon SES (Simple Email Service) and this page describes how that was set up.

1. Login to Amazon Webservices Console Simple Email Service page using your IAM credentials

https://console.aws.amazon.com/ses/ 

2. Select the SMTP Settings link and note the Server Name, for example:

email-smtp.us-east-1.amazonaws.com

3. Create SES credentials as described here:

https://docs.aws.amazon.com/ses/latest/DeveloperGuide/smtp-credentials.html

4. After the User SMTP Security Credentials have been created, click the  Download the credentials button to save the credentials on your system in a .csv file

5.  Add Environment variables to the config/local_env.yml file in the application. 
``` 
SMTP_ADDRESS:           'email-smtp.us-east-1.amazonaws.com' # use the value from the SMTP Server Name
SMTP_USER_NAME:         'USERNAME' # use the value SMTP Username from the credentials csv file
SMTP_PASSWORD:          '###' # use the value from SMTP Password from the credentials csv file.
```

6. Modify the config/enviroments/development.rb file. Replace any properties which define properties for config.action_mailer with the following:

```
config.action_mailer.delivery_method = :smtp
  config.action_mailer.raise_delivery_errors = false
  config.action_mailer.default_url_options = { :host => ENV['MAILER_HOST'] }

  config.action_mailer.smtp_settings = {
    port: 465,
    domain: 'kms.agra.org',
    address: ENV['SMTP_ADDRESS'],
    user_name: ENV['SMTP_USER_NAME'],
    password: ENV['SMTP_PASSWORD'],
    authentication: :plain,
    enable_starttls_auto: true,
    ssl: true
  }
```

7.  Modify the config/initializers/devise.rb file.  Change the following line such that it has a valid email address.

config.mailer_sender = 'no-reply@agra.org'

change to:

config.mailer_sender = 'kms@agra.org'

Initially the Amaazon SES instance is set up using the Sandbox.  This only allows sending mail to verified emails addresses. A request was made to update the Amazon SES Sending Limit.  Once that is in place the application will be able to send mail to any valid user of the AGRA KMS system.  Use this page to create and verify an email address: [https://console.aws.amazon.com/ses/home?region=us-east-1#verified-senders-email:](https://console.aws.amazon.com/ses/home?region=us-east-1#verified-senders-email:)








