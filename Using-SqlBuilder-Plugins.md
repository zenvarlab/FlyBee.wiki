Tested with:
- PostgreSQL
- MariaDB
- MySQL

### import the plugins

```
from plugins.sql_builder import SqlBuilder
```

### selecting from table

```
sql = SqlBuilder()
sql.select('*').fromTable('category')
=> SELECT * FROM users

sql.SqlBuilder().select('pid, user_id, user_name').fromTable('users').create()
=> SELECT pid, user_id, user_name FROM users
```

### using where

```
sql = SqlBuilder()
sql.select('*').fromTable('users').where('users.pid=1').crate()
=> SELECT * FROM users WHERE users.id=1
```

### using aNd

```
sql = SqlBuilder()
sql.select('*').fromTable('users').where('users.pid=1').aNd('users.name=\'{}\'.format('amru'))
=> SELECT * FROM users WHERE users.id=1 AND name='amru'
```

### using oR

```
sql = SqlBuilder()
sql.select('*').fromTable('users').where('users.pid=1').oR('users.name=\'{}\''.format('amru'))
=> SELECT * FROM users WHERE users.id=1 OR name='amru'
```

### using inSelect

```
sql = SqlBuilder()
selectJob = sql.select('job.uid').fromTable('job').where('job.id=1').create()
sql.select('*').fromTable('users').where('users.id').inSelect(selectJob).create()
=> SELECT * FROM users WHERE users.id IN (SELECT job.uid FROM job WHERE job.id=1)
```

### using like

```
sql = SqlBuilder()
selectJob = sql.select('job.uid').fromTable('job').where('job.name').like('\'{}\''.format('ngetik')).create()
sql.select('*').fromTable('users').where('users.id').inSelect(selectJob).create()
=> SELECT * FROM users WHERE users.id IN (SELECT job.uid FROM job WHERE job.name LIKE 'ngetik')
```

### using not like

```
sql = SqlBuilder()
selectJob = sql.select('job.uid').fromTable('job').where('job.name').notLike('\'{}\''.format('ngetik')).create()
sql.select('*').fromTable('users').where('users.id').inSelect(selectJob).create()
=> SELECT * FROM users WHERE users.id IN (SELECT job.uid FROM job WHERE job.name NOT LIKE 'ngetik')
```

### using orderByDesc

```
sql = SqlBuilder()
selectJob = sql.select('job.uid').fromTable('job').where('job.name').notLike('\'{}\''.format('ngetik')).create()
sql.select('*').fromTable('users').where('users.id').inSelect(selectJob).orderByDesc('users.name, users.id').create()
=> SELECT * FROM users WHERE users.id IN (SELECT job.uid FROM job WHERE job.name NOT LIKE 'ngetik') ORDER BY sers.name, users.id DESC
```

### using orderByAsc

```
sql = SqlBuilder()
selectJob = sql.select('job.uid').fromTable('job').where('job.name').notLike('\'{}\''.format('ngetik')).create()
sql.select('*').fromTable('users').where('users.id').inSelect(selectJob).orderByAsc('users.name, users.id').create()
=> SELECT * FROM users WHERE users.id IN (SELECT job.uid FROM job WHERE job.name NOT LIKE 'ngetik') ORDER BY sers.name, users.id ASC
```

### using limit

```
sql = SqlBuilder()
selectJob = sql.select('job.uid').fromTable('job').where('job.name').notLike('\'{}\''.format('ngetik')).create()
sql.select('*').fromTable('users').where('users.id').inSelect(selectJob).orderByAsc('users.name, users.id').limit(1).create()
=> SELECT * FROM users WHERE users.id IN (SELECT job.uid FROM job WHERE job.name NOT LIKE 'ngetik') ORDER BY sers.name, users.id ASC LIMIT 1
```

### using limitWithOffset

```
sql = SqlBuilder()
selectJob = sql.select('job.uid').fromTable('job').where('job.name').notLike('\'{}\''.format('ngetik')).create()
sql.select('*').fromTable('users').where('users.id').inSelect(selectJob).orderByAsc('users.name, users.id').limitWithOffset(1, 0).create()
=> SELECT * FROM users WHERE users.id IN (SELECT job.uid FROM job WHERE job.name NOT LIKE 'ngetik') ORDER BY sers.name, users.id ASC LIMIT 1 OFFSET 0
```

### using groupBy

```
sql = SqlBuilder()
sql.select('COUNT(job.uid) AS total_job, job.uid').fromTable('job').groupBy('job.uid').create()
=> SELECT COUNT(job.uid) AS total_job FROM job GROUP BY job.uid
```

### using innerJoin

```
sql = SqlBuilder()
sql.select('users.name, job.name, users.id').fromTable('job').innerJoin('users', 'users.id=job.uid').create()
=> SELECT users.name, job.name, users.id FROM job INNER JOIN users ON users.id=job.uid
```

### using join

```
sql = SqlBuilder()
sql.select('users.name, job.name, users.id').fromTable('job').Join('users', 'users.id=job.uid').create()
=> SELECT users.name, job.name, users.id FROM job JOIN users ON users.id=job.uid
```

### using leftJoin

```
sql = SqlBuilder()
sql.select('users.name, job.name, users.id').fromTable('job').leftJoin('users', 'users.id=job.uid').create()
=> SELECT users.name, job.name, users.id FROM job LEFT JOIN users ON users.id=job.uid
```

### using rightJoin

```
sql = SqlBuilder()
sql.select('users.name, job.name, users.id').fromTable('job').rightJoin('users', 'users.id=job.uid').create()
=> SELECT users.name, job.name, users.id FROM job RIGHT JOIN users ON users.id=job.uid
```

### using insert

```
sql = SqlBuilder()
sql.insert('users', ('a', 'b'), (1, 'yes')).create()
=> INSERT INTO users (a,b) VALUES (1, 'yes')

# for insert multiple values
sql.insert('users', ('a', 'b'), ((1, '3'), (1, '6'), (1, '8'))).create()
=> INSERT INTO users (a,b,c) VALUES ((1,2,'yes'),(1,2,'yes'))
```

### using update

```
sql = SqlBuilder()
sql.update('users', ('a', 'b'), (1, 'yes')).create()
=> UPDATE users SET a = 1, b = 'yes'
```

### using delete

```
sql = SqlBuilder()
sql.delete('users').where('uid=1')
=> DELETE FROM users WHERE uid=1
```