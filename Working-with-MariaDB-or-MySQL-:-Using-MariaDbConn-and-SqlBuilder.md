[MariaDB](https://mariadb.com) is a community-developed fork of the MySQL relational database management system intended to remain free under the GNU GPL. Development is led by some of the original developers of MySQL, who forked it due to concerns over its acquisition by Oracle Corporation. Contributors are required to share their copyright with the MariaDB Foundation.

### Database configuration
The database connection configuration is in appconfig.py:

```
def databaseOptions(self):
    return {
        'sqlite':{
        },
        'mariadb':{
            'conn1':{
                'host':'127.0.0.1',
                'port':3306,
                'user':'root',
                'password':'',
                'db':'test'
            }
        },
        'postgre':{ 
        },
        'mongodb':{ 
        }
    }
```
### usage of MariaDbConn

```
# import mariadb conn
from plugins.dbconn import MariaDbConn

# connect to mariadb conn1
conn = MariaDbConn('conn1')
```

### we also can create table creation if we want to automate new deployement

the structure example of table creation is in folder **models/mariadb_example/example_create_table.py**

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
                userid INT UNSIGNED,
                username VARCHAR(255),
                PRIMARY KEY (userid, username)
            );
        '''

    def createAddress(self):

        return '''
            CREATE TABLE IF NOT EXISTS Address(
                uid INT UNSIGNED,
                uname VARCHAR(255),
                addrid INT UNSIGNED,
                addrname VARCHAR(255),
                PRIMARY KEY (addrid),
                FOREIGN KEY (uid, uname) REFERENCES Users(userid, username) ON DELETE CASCADE ON UPDATE NO ACTION
            );
        '''
```

self.createOrder is mandatory, which is list of method name in this class represent the order of table creation

to call this creation table, we can pass the object to the createTable method of MariaDbConn Class

```
# import the mariadb connection
from plugins.dbconn import MariaDbConn

# import from example table class creation
from models.mariadb_example.example_create_table import CreateTableExample

# call the creation
conn = MariaDbConn('conn1')
conn.createTable(CreateTableExample())
```

### Query using MariDbConn

we can pass raw query into execute, fetchAll, fetchOne method

```
# import the MariaDbConn connection
from plugins.dbconn import MariaDbConn


# call the creation
conn = MariaDbConn('conn1')


# insert example
result = conn.execute('''INSERT INTO Users (userid, username) VALUES (1, 'amru'), (2, 'joe'), (3, 'don')''')
if result.get('code') == MariaDbConn.CODE_OK:
    print('Message ok from the result {}'.format(result.get('message')))

else:
    print('Message fail from the result {}'.format(result.get('message')))


# fetch list of user
result = conn.fetchAll('''SELECT (userid, username) FROM Users''')
if result.get('code') == MariaDbConn.CODE_OK:
    print('Message ok from the result {}'.format(result.get('message')))
    data = result.get('data')
    for row in data:
        print('value of {} is {}'.format(row['userid'], row['username']))

else:
    print('Message fail from the result {}'.format(result.get('message')))


# fetch only one of data
result = conn.fetchOne('''SELECT (userid, username) FROM Users WHERE userid=1''')
if result.get('code') == MariaDbConn.CODE_OK:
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

# import the MariDbConn connection
from plugins.dbconn import MariaDbConn


# call the creation
conn = MariaDbConn('conn1')

# create sql builder
sqlb = SqlBuilder()

# insert example
sqlb.insert('Users', ('userid', 'username'), ((1, 'amru'), (2, 'joe'), (3, 'don')))
result = conn.execute(sqlb.create())
if result.get('code') == MariaDbConn.CODE_OK:
    print('Message ok from the result {}'.format(result.get('message')))

else:
    print('Message fail from the result {}'.format(result.get('message')))


# fetch list of user
sqlb.select('userid, username').fromTable('Users')
result = conn.fetchAll(sqlb.create())
if result.get('code') == MariaDbConn.CODE_OK:
    print('Message ok from the result {}'.format(result.get('message')))
    data = result.get('data')
    for row in data:
        print('value of {} is {}'.format(row['userid'], row['username']))

else:
    print('Message fail from the result {}'.format(result.get('message')))


# fetch only one of data
sqlb.select('userid, username').fromTable('Users').where('userid=1')
result = conn.fetchOne(sqlb.create())
if result.get('code') == MariaDbConn.CODE_OK:
    print('Message ok from the result {}'.format(result.get('message')))
    row = result.get('data')
    print('value of {} is {}'.format(row['userid'], row['username']))

else:
    print('Message fail from the result {}'.format(result.get('message')))
````