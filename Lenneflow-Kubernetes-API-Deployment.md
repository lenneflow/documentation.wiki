# On Ubuntu

To deploy the kubernetes API on Ubuntu, you must have root access rights to a ubuntu installation.<br>
Please login to ubuntu as **root user**

## Download and Installation

### Install Java JDk
The application is spring boot based and need a Java JDK to run.<br>
```
apt install openjdk-17-jdk -y
```
### Install MongoDB
Please follow the instructions here<br>
https://github.com/lenneflow/documentation/wiki/Install-MongoDB-and-RabbitMQ<br>
to install mongodb on the machine. 

### Download lenneflowk8s
Now we will download the latest release of the application. In our case we download the version 0.0.3
```
wget https://github.com/lenneflow/lenneflow-k8s-api/releases/download/v0.0.3/lenneflow-k8s-api-0.0.3.jar
```
create a directory in /opt for the application and move the jar file into the created directory. 
```
mkdir /opt/lenneflow
```
```
mv lenneflow-k8s-api-0.0.3.jar /opt/lenneflow
```

### Create a Systemd File
Create the lenneflowk8s.service file
```
nano /etc/systemd/system/lenneflowk8s.service
```
and add folowing lines:
```
[Unit]
Description=Lenneflow Kubernetes API
After=syslog.target
After=network.target[Service]

[Service]
ExecStart=/usr/bin/java -jar /opt/lenneflow/lenneflow-k8s-api-0.0.3.jar
Restart=always
User=root
Type=simple
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=lenneflowk8s

[Install]
WantedBy=multi-user.target
```
Save the file, then reload the systemd daemon.
```
systemctl daemon-reload 
```
Start the service
```
systemctl start lenneflowk8s
```
Enable the service
```
systemctl enable lenneflowk8s
```
Check if the service is running
```
systemctl status lenneflowk8s
```

### Access the application
The application is running per default on port **8787**.<br>
Please make sure to allow the port throw the firewall if activated.

## Install Terraform
The Kubernetes API need terraform to work. <br>
Here are the steps to install terraform on Ubuntu.
```
sudo apt-get update && sudo apt-get install -y gnupg software-properties-common
```
Install the HashiCorp GPG key.
```
wget -O- https://apt.releases.hashicorp.com/gpg | \
gpg --dearmor | \
sudo tee /usr/share/keyrings/hashicorp-archive-keyring.gpg > /dev/null
```
Verify the key's fingerprint.
```
gpg --no-default-keyring \
--keyring /usr/share/keyrings/hashicorp-archive-keyring.gpg \
--fingerprint
```
Add the official HashiCorp repository to your system
```
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] \
https://apt.releases.hashicorp.com $(lsb_release -cs) main" | \
sudo tee /etc/apt/sources.list.d/hashicorp.list
```
Update the repositories
```
sudo apt update
```
Install Terraform.
```
sudo apt-get install terraform
```
Verify the installation
```
terraform -help
```

## Install AWS CLI
Download the package
```
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
```

Unzip the package
```
unzip awscliv2.zip
```

Install AWS CLI
```
sudo ./aws/install
```

Check The installation
```
aws
```


