# Install and configure MongoDB
Follow the instructions provided at official link to set up your MongoDb database servers.<br>
https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-ubuntu/#std-label-install-mdb-community-ubuntu<br><br>

After the installation, you must enable the authentication and the remote access.<br>

### Create Admin User
Connect to the DB
```
mongosh
```
Create a user with administrator rights
```
use admin
```
```
db.createUser(
  {
    user: "mongo",
    pwd:  "mongo", 
    roles: [
      { role: "userAdminAnyDatabase", db: "admin" },
      { role: "readWriteAnyDatabase", db: "admin" }
    ]
  }
)
```
exit the DB
```
exit
```


