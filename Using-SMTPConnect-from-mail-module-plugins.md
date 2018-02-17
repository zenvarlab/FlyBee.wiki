### import the module

```
from plugins.mail import SMTPConnect, MessageBuilder
```

### add smtp configuration on appconfig.py

in this case I use the google gmail, if you use it turn on less secure application if you plan not using ssl on mail setting [https://support.google.com/accounts/answer/6010255?hl=en](https://support.google.com/accounts/answer/6010255?hl=en)

if you don't know about port, just leave it to zero value, and the script will auto find default standart port for the protocol

if you plan to use ssl connection please specify the certfile and keyfile

if you just want to connect using standart tls just leave blank the certfile and keyfile

```
def smtpOptions(self):
        return {
            'mailer_1':{
                'server':'smtp.gmail.com',
                'port':0,
                'user':'amru.rosyada@gmail.com',
                'password':'mysefretpassword',
                'ssl':{
                    'certfile':None,
                    'keyfile':None
                }
            }
        }
```

### sending plain text email

```
from plugins.mail import SMTPConnect, MessageBuilder

# initialize smtp
smtp = SMTPConnect()
# connect using configuration mailer_1 from appconfig smtpOptions
smtp.connect('mailer_1')

# create message builder
msg = MessageBuilder()
msg.sender('amru.rosyada@gmail.com').sendTo(['myfriends@gmail.com', 'yourfriends@gmail.com']).subject('this is test email').attachText('this is plain text message will sent your friens and myfriends')

# sending the email
smtp.sendMessage(msg)

# clean up after sending the email
smtp.quit()
```

### sending html email

the step is same with sending plain text email, if you want to send html content change the mimeType to 'html'

```
# create message builder
msg = MessageBuilder()
msg.sender('amru.rosyada@gmail.com').sendTo(['myfriends@gmail.com', 'yourfriends@gmail.com']).subject('this is test email').attachText('<html><h1>this is sending html content</h1></html>', mimeType='html')
```

### sending image as attachment

we can use the attachImage method from the MessageBuilder

```
# create message builder
msg = MessageBuilder()
msg.sender('amru.rosyada@gmail.com').sendTo(['myfriends@gmail.com', 'yourfriends@gmail.com']).subject('this is test email').attachText('check out this image').attachImage('/home/amru/wallpaper/wall.jpg').attachImage('/home/amru/wallpaper/wall.png')
```

### sending Audio as attachment

we can use the attachAudio method from the MessageBuilder

```
msg = MessageBuilder()
msg.sender('amru.rosyada@gmail.com').sendTo(['myfriends@gmail.com', 'yourfriends@gmail.com']).subject('this is test email').attachText('check out this audio dude!').attachAudio('/home/amru/wallpaper/sound.ogg').attachImage('/home/amru/wallpaper/bing.mp3')
```

### sending message as attachment

we can also sending other message as attachment

```
msg = MessageBuilder()
msg.sender('amru.rosyada@gmail.com').sendTo(['myfriends@gmail.com', 'yourfriends@gmail.com']).subject('this is test email').attachText('check out this message!').attachMessage(otherMessageObject)
```

### sending unknown file as attachment

if we don't know about the file, just like lazy guy we can use attachBase which auto handle the mime and the file type during sending the message

```
msg = MessageBuilder()
msg.sender('amru.rosyada@gmail.com').sendTo(['myfriends@gmail.com', 'yourfriends@gmail.com']).subject('this is test email').attachText('check out this pdf file dude!').attachBase('/home/amru/wallpaper/thefile.pdf')
```