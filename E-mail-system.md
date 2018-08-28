We use https://github.com/bevacqua/campaign to send e-mails.

Email client source - https://github.com/citizenos/citizenos-api/blob/master/libs/campaign/emailClient.js

# E-mail service provider configuration

You can use following providers
* noop - does nothing, emails are sent to emptyness
* terminal - emails are sent to standard output
* nodemailer - emails over SMTP
* mailgun - Mailgun (https://www.mailgun.com/)

## Sample configuration

### Noop
...
```
  "email": {
    "provider": {
      "name": "noop"
    }
  },
...
```
