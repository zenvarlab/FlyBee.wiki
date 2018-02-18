The configuration is rather same with [SMTP](https://github.com/zenvarlab/FlyBee/wiki/Using-SMTPConnect-from-mail-module-plugins) protocol, but in IMAP we use data caching for retrieved email.

The configuration in the appconfig.py look like this:

```
def imapOptions(self):
        return {
            'imap1':{
                'server':'imap.gmail.com',
                'port':None,
                'user':'',
                'password':'',
                'ssl':{
                    'certfile':None,
                    'keyfile':None,
                    'password':None
                },
                'data_dir':os.path.sep.join((os.getcwd(), 'cached_data', 'mail'))
            }
        }
```

we can have multiple configuration just add more dictionary configuration:

```
def imapOptions(self):
        return {
            'imap1':{
                'server':'imap.gmail.com',
                'port':None,
                'user':'',
                'password':'',
                'ssl':{
                    'certfile':None,
                    'keyfile':None,
                    'password':None
                },
                'data_dir':os.path.sep.join((os.getcwd(), 'cached_data', 'mail'))
            },
            'imap2':{
                'server':'imap.gmail.com',
                'port':None,
                'user':'',
                'password':'',
                'ssl':{
                    'certfile':None,
                    'keyfile':None,
                    'password':None
                },
                'data_dir':os.path.sep.join((os.getcwd(), 'cached_data', 'mail'))
            }
        }
```

