In order to use the Forgot Your Password features the Agra KMS application must be able to send email to users.  That features is implemented using Amazon SES and this page describes how that was set up.

1. Login to Amazon Webservices Console Simple Email Service page using your IAM credentials

https://console.aws.amazon.com/ses/ 

2. Create SES credentials as described here:

https://docs.aws.amazon.com/ses/latest/DeveloperGuide/smtp-credentials.html

Click the “Create My SMTP Credentials” button. Amazon will ask you for a new IAS user name (IAS stands for Identity and Access Management), but they will provide you with a default one that you can safely accept. Click the “Create” button at the very bottom of the page.  Download the credentials to a .csv file





