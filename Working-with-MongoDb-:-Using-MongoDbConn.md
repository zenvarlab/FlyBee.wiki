[MongoDB](https://www.mongodb.com) is a free and open-source cross-platform document-oriented database program. Classified as a NoSQL database program, MongoDB uses JSON-like documents with schemas. MongoDB is developed by MongoDB Inc., and is published under a combination of the GNU Affero General Public License and the Apache License.

### Database configuration

Default mongodb installation is not require the username and password

The database connection configuration is in appconfig.py:

```
def databaseOptions(self):
    return {
        'sqlite':{
        },
        'mariadb':{            
        },
        'postgre':{ 
        },
        'mongodb':{
            'conn1':{
                'host':'127.0.0.1',
                'port':27017,
                'user':'',
                'password':'',
                # ssl conn
                'ssl':{
                    'ssl_certfile':None,
                    'ssl_keyfile':None,
                    'ssl_pem_passphrase':None
                }
            }
        }
    }
```

### usage of MongoDbConn

```
# import mongo conn
from plugins.dbconn import MongoDbConn

# connect to mongo conn1
# the MongoDbConn('conn1').connect() will return MongoClient object see [pymongo](https://api.mongodb.com/python/current/tutorial.html)
conn = MongoDbConn('conn1').connect()

```