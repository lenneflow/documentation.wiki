# Install and configure MongoDB
These instructions are for Ubuntu 22.04.<br>
Follow the instructions provided at official link to set up your MongoDb database server.<br>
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

### Enable Authentication
Edit the mongod.conf file
```
sudo nano /etc/mongod.conf
```
 Add the following to the security section
```
security:
  authorization: enabled
```
Change the Bind IP to 0.0.0.0 to allows connections from outside.
Optionally change the port.
```
net:
  port: 27017
  bindIp: 0.0.0.0
```

### Restart mongod service
```
sudo systemctl restart mongod.service
```

# Install and configure RabbitMQ
Follow the instructions provided at official link to set up your RabbitMQ server.<br>
https://www.rabbitmq.com/docs/install-debian <br><br>
Add new admin User
```
sudo rabbitmqctl add_user username password
```
Give admin rights to the user
```
sudo rabbitmqctl set_user_tags username administrator
```
Set permissions for the user
```
sudo rabbitmqctl set_permissions -p / username ".*" ".*" ".*"
```
If you want to access RabbitMQ vis UI, you can activate the management plugin.
```
sudo rabbitmq-plugins enable rabbitmq_management
```


