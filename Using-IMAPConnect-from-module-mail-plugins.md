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

### using IMAPConnect

```
# import the module
from plugins.mail import IMAPConnect

# initialize whict configuration should we use
imap = IMAPConnect('imap1')

# then just connect to the imap server
imap.connect()
```

### before starting retrieving email

we need to select which mailbox to be retrieved

```
# the default is using 'INBOX', and just call
imap.selectMailbox()

# to view available mailbox we can retrive list of mailbox using
imap.mailboxList()

# to choose other mailbox just call
imap.selectMailbox(mailbox='your mailbox')

# default readonly is False, we can change the value using
imap.selectMailbox(mailbox='your mailbox', readonly=True)
```
