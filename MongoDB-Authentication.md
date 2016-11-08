1 . Lift the mongod service without auth flags and run the following commands (in order to patch a known bug in Mongo):
```
use admin
db.system.users.remove({})    <== removing all users
db.system.version.remove({}) <== removing current version 
db.system.version.insert({ "_id" : "authSchema", "currentVersion" : 3 })
```

2 . Restart the mongod and then add new admin user:

```
use admin
db.createUser(
{
  user: "replay",
  pwd: "replay",
  roles: [ { role: "userAdminAnyDatabase", db: "admin" },
{ role: "readWriteAnyDatabase", db: "admin"} ]
}
)
```

3 . Restart the mongod, now lift it with --auth flag.

4 . Verify authentication:
```
use admin
db.auth('replay', 'replay')
```
In case it succeeded, output should be:
```
1
```