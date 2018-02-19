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

### searching from the mailbox

search command will return list of the email id rather than email num => ['123', '543', '7856']

```
# show all the email id from the mailbox
imap.search('ALL')

# show answered email id since 06-jul-2016
imap.search('ANSWERED SINCE "06-jul-2016"')
```

### fetching data using email id

```
# fetch the header only
imap.fetchHeader('123')

# default fetach header will not re retrieve if already cached but if we want to force overwrite the cache
imap.fetchHeader('123', overwrite=True)

# fetch the email content
imap.fetchContent('1234')

# fetch the email content with all the attachment
imap.fetchContent('1234', downloadAttachment=True)

# if we want to overwrite the cache
imap.fetchContent('1234', downloadAttachment=True, overwrite=True)
```

output fetchHeader should be look like this:

```
{
    'code': 'ok',
    'message': 'Succsess load /Volumes/DATASDHC/Project/DNEXTS/FlyBee.git/application/myApplication/cached_data/mail/amru.rosyada@gmail.com/42908/42908', 
    'data': 
    {
        'id': '42908', 
        'from': 'Twitter <notify@twitter.com>', 
        'to': 'Amru Rosyada <amru.rosyada@gmail.com>', 
        'cc': None,
        'bcc': None, 
        'subject': '@r0syada, check out the notifications you have on Twitter', 
        'date': 'Sun, 18 Feb 2018 15:05:15 +0000'
    }
}
```

output of fetchContent should be look like this:

```
{
    'code': 'ok', 
    'message': 'Succsess load /Volumes/DATASDHC/Project/DNEXTS/FlyBee.git/application/myApplication/cached_data/mail/amru.rosyada@gmail.com/42908/42908', 
    'data': 
    {
        'id': '42908', 
        'from': 'Twitter <notify@twitter.com>', 
        'to': 'Amru Rosyada <amru.rosyada@gmail.com>', 
        'cc': None,
        'bcc': None, 
        'subject': '@r0syada, check out the notifications you have on Twitter', 
        'date': 'Sun, 18 Feb 2018 15:05:15 +0000', 
        'text': 'Twitter ....', 
        'attachment': [], 
        'inline_attachment': [], 
        'html': '<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional //EN" .... </html>'
    }
}
```