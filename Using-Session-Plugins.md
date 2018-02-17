### import session plugins

```
from plugins.session import Session
```

### add new session

```
session = Session()
session.add('cd', '3')
session.add('dvd', 3)
```

### remove the session key

```
session.remove('cd')
```

### get the session data

```
# will return all dictionary of session if empty will return empty dictionary {}
sessionData = session.get()

# will return for specific session value if not present will return None value
valueOfCd = session.get('cd')
```

### clear all session data

```
session.clear()
```