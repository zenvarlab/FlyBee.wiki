[Sqlite](https://www.sqlite.org/index.html) is non server side database that will serve local database using single file as data storage. This data model is good for personal blogging engine, standalone application and intranet application that no require lot of connection. But it's possible to create large application using sqlite but we need to tweak the sqlite engine using available pragma or using multi file management structure with async feature.

not recommended using AUTO INCREMENT in sqlite, because it will affect to performance and many overhead on query execution also high memory usage

### Database configuration
The database connection configuration is in appconfig.py:

```
def databaseOptions(self):
    return {
        'sqlite':{
            'conn1':
            {
                'pragma':['foreign_keys=1', 'case_sensitive_like=1', 'auto_vacuum=1'],
                'dbfile':os.path.sep.join((os.getcwd(), 'cached_data', 'sqlite', 'example.db'))
            }
        },
        'mariadb':{ 
        },
        'postgre':{ 
        },
        'mongodb':{ 
        }
    }
```

the pragma list is pragma that will be apply for the sqlite, the dafault pragma is:
- PRAGMA foreign_key=1
- PRAGMA case_sensitive_like=1
- PRAGMA auto_vacuum=1

for more pragma option, please read the [Sqlite pragma documentations](https://www.sqlite.org/pragma.html)

we can add more sqlite configuration rather than 'conn1', the name of connection 'conn1' is not restricted and modifiable.

### usage of SqliteConn

```
# import sqlite conn
from plugins.dbconn import SqliteConn

# connect to sqlite conn1
conn = SqliteConn('conn1')
```

### we also can create table creation if we want to automate new deployement

the structure example of table creation is in folder **models/sqlite_example/example_create_table.py**

```
class CreateTableExample():

    def __init__(self):

        # this self.createOrder is mandatory, which is list of method in this class represent the order of table creation
        self.createOrder = [
            'createUsers',
            'createAddress'
        ]


    def createUsers(self):

        return '''
            CREATE TABLE IF NOT EXISTS Users(
                userid UNSIGNED INT,
                username VARCHAR(255),
                PRIMARY KEY (userid, username)
            );
        '''

    def createAddress(self):

        return '''
            CREATE TABLE IF NOT EXISTS Address(
                uid UNSIGNED INT,
                uname VARCHAR(255),
                addrid UNSIGNED INT,
                addrname VARCHAR(255),
                PRIMARY KEY (addrid),
                FOREIGN KEY (uid, uname) REFERENCES Users(userid, username) ON DELETE CASCADE ON UPDATE NO ACTION
            );
        '''
```

self.createOrder is mandatory, which is list of method name in this class represent the order of table creation

to call this creation table, we can pass the object to the createTable method of SqliteConn Class

```
# import the sqlite connection
from plugins.dbconn import SqliteConn

# import from example table class creation
from models.sqlite_example.example_create_table import CreateTableExample

# call the creation
conn = SqliteConn('conn1')
conn.createTable(CreateTableExample())
```

### Query using SqliteConn

we can pass raw query into execute, fetchAll, fetchOne method

```
# import the sqlite connection
from plugins.dbconn import SqliteConn


# call the creation
conn = SqliteConn('conn1')


# insert example
result = conn.execute('''INSERT INTO Users (userid, username) VALUES (1, 'amru'), (2, 'joe'), (3, 'don')''')
if result.get('code') == SqliteConn.CODE_OK:
    print('Message ok from the result {}'.format(result.get('message')))

else:
    print('Message fail from the result {}'.format(result.get('message')))


# fetch list of user
result = conn.fetchAll('''SELECT (userid, username) FROM Users''')
if result.get('code') == SqliteConn.CODE_OK:
    print('Message ok from the result {}'.format(result.get('message')))
    data = result.get('data')
    for row in data:
        print('value of {} is {}'.format(row['userid'], row['username']))

else:
    print('Message fail from the result {}'.format(result.get('message')))


# fetch only one of data
result = conn.fetchOne('''SELECT (userid, username) FROM Users WHERE userid=1''')
if result.get('code') == SqliteConn.CODE_OK:
    print('Message ok from the result {}'.format(result.get('message')))
    row = result.get('data')
    print('value of {} is {}'.format(row['userid'], row['username']))

else:
    print('Message fail from the result {}'.format(result.get('message')))
```

[we can also using the SqlBuilder class from sql_builder module](https://github.com/zenvarlab/FlyBee/wiki/Using-SqlBuilder-Plugins)

````
# import the sql builder
from plugins.sql_builder import SqlBuilder

# import the sqlite connection
from plugins.dbconn import SqliteConn


# call the creation
conn = SqliteConn('conn1')

# create sql builder
sqlb = SqlBuilder()

# insert example
sqlb.insert('Users', ('userid', 'username'), ((1, 'amru'), (2, 'joe'), (3, 'don')))
result = conn.execute(sqlb.create())
if result.get('code') == SqliteConn.CODE_OK:
    print('Message ok from the result {}'.format(result.get('message')))

else:
    print('Message fail from the result {}'.format(result.get('message')))


# fetch list of user
sqlb.select('userid, username').fromTable('Users')
result = conn.fetchAll(sqlb.create())
if result.get('code') == SqliteConn.CODE_OK:
    print('Message ok from the result {}'.format(result.get('message')))
    data = result.get('data')
    for row in data:
        print('value of {} is {}'.format(row['userid'], row['username']))

else:
    print('Message fail from the result {}'.format(result.get('message')))


# fetch only one of data
sqlb.select('userid, username').fromTable('Users').where('userid=1')
result = conn.fetchOne(sqlb.create())
if result.get('code') == SqliteConn.CODE_OK:
    print('Message ok from the result {}'.format(result.get('message')))
    row = result.get('data')
    print('value of {} is {}'.format(row['userid'], row['username']))

else:
    print('Message fail from the result {}'.format(result.get('message')))
````