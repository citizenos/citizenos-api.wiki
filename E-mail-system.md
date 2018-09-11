We use https://github.com/bevacqua/campaign to send e-mails.

* Email client source - https://github.com/citizenos/citizenos-api/blob/master/libs/campaign/emailClient.js
* Lib to make up the CitizenOS e-mails and uses `emailClient.js` to send e-mails - https://github.com/citizenos/citizenos-api/blob/master/libs/email.js
* All e-mail layout related files are in `citizenos-api/views/emails` folder.

# E-mail service provider configuration

You can use following providers
* noop - does nothing, emails are sent to emptyness
* terminal - emails are sent to standard output
* nodemailer - emails over SMTP
* mailgun - Mailgun (https://www.mailgun.com/). You need to signup with Mailgun but they have awesome free plan, so for most cases it should be more than enough.


## Sample configuration

### Noop

```
  "email": {
    "provider": {
      "name": "noop"
    }
  },
```

### Terminal

```
  "email": {
    "provider": {
      "name": "terminal"
    }
  },
```

### Nodemailer

#### Using Gmail
```
  "email": {
    "provider": {
      "name": "nodemailer",
      "options": {
        "service": "Gmail",
        "auth": {
          "user": "GMAILUSER@gamil.com",
          "pass": "GEMAILPASSWORD"
        }
      }
    },
    "trap": "YOURSPAMBOX@gmail.com",
    "from": "CitizenOs Dev <YOURSPAMBOX@gmail.com>"
  }
```

#### Plain SMTP 

```
  "email": {
    "provider": {
      "name": "nodemailer",
      "options": {
        "host": "smtp.gmail.com",
        "secureConnection": true, 
        "port": 465,
        "auth": {
            "user": "gmail.user@gmail.com",
            "pass": "userpass"
        }
      }
    },
    "trap": "YOURSPAMBOX@gmail.com",
    "from": "CitizenOs Dev <YOURSPAMBOX@gmail.com>"
  }
```

**NOTES:**

* `trap` - where all e-mails are actually sent despite what the "to" line says. Useful for testing and development environments. If `false`, the e-mail is sent to the "to".
* All possible SMTP configuration options are described here - https://github.com/nodemailer/nodemailer/tree/da2f1d278f91b4262e940c0b37638e7027184b1d#setting-up-smtp


### Mailgun

You need to signup with Mailgun - https://www.mailgun.com/. They have awesome free plan, so for most cases it should be more than enough.

```
  {
    "provider": {
      "name": "mailgun",
      "options": {
        "apiKey": "key-YOURAPIKEY",
        "authority": "YOURDOMAIN.com"
      }
    },
    "from": "CitizenOS <no-reply@YOURDOMAIN.com>",
    "trap": false
  }
```

**NOTES:**

* `trap` - where all e-mails are actually sent despite what the "to" line says. Useful for testing and development environments. If `false`, the e-mail is sent to the "to".

# E-mail layout configuration

All e-mail related files are in `citizenos-api/views/emails` folder.

We offer limited configuration via `citizenos-api/config/emails`, more info here https://github.com/citizenos/citizenos-api/blob/master/config/emails/README.md

