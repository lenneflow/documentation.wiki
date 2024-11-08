## Installation Instructions
For development purposes, we are using MicroK8s, though alternatives like Minikube are also available. This guide explains how to set up a MicroK8s cluster on an Ubuntu server 22.04.

#### Install MicroK8s
```bash
sudo snap install MicroK8s --classic
```
#### Add User to microk8s group
```bash
sudo usermod -a -G microk8s $USER 
newgrp microk8s
```
#### Create and Configure the Kube Directory
```bash
mkdir -p ~/.kube 
chmod 0700 ~/.kube
```
#### Check the Status During Kubernetes Startup
```bash
microk8s status --wait-ready
```
It's important to wait until Kubernetes is fully ready before proceeding, as all services need to be installed once the cluster is operational.

####  Enable Required Services
Here, we will activate the services necessary for our development environment.
```bash
microk8s enable dashboard
microk8s enable dns
microk8s enable registry
microk8s enable metrics-server
microk8s enable istio
microk8s enable ingress
```

#### Add a Kubectl Alias
We will set up an alias so that you can use the kubectl command instead of typing “microk8s kubectl” each time.
For that, edit the file bashrc
```bash
sudo nano ~/.bashrc
```
by adding following line
```
alias kubectl="microk8s kubectl"
```

and then save it with the command
```bash
. ~/.bashrc
```

####  Check the Installation
The minimal Kubernetes cluster with one node is now created and ready for use. 
Type this command to check the installation
```bash
kubectl get pods --all-namespaces
```
You should get the list of all pods<br><br>

#### Open port range
Lenneflow expose the deploy functions starting from port 47000.
It's therefore necessary to open those ports in case the firewall in on.<br>
Please open the ports between 47000 and 47999

#### Add additional nodes
To add additional nodes to the cluster, use the command:
```bash
microk8s add-node
```

## Get API Server Endpoint and Generate an API access Token
In order to connect and deploy Functions to the Kubernetes Cluster, Lenneflow need the API Server endpoint and an access token. 

#### Find the API Server Endpoint
To get the API server endpoint you can use the kubectl command. <br>
```
kubectl config view
```
![image](https://github.com/user-attachments/assets/d071ee89-5f99-4a23-83d3-27769ed29d80)

Don't forget the replace the local IP (127.0.0.1) by the hostname while entering the "apiServerEndpoint" value to the cluster payload.

#### Generate Access Token
To generate the access token please follow these steps.<br><br>

First create a service account.
```kubernetes
kubectl create serviceaccount  lenneflow-admin-sa
```
Grant admin access to service account.
```kubernetes
kubectl create clusterrolebinding lenneflow-admin-crb --clusterrole=cluster-admin --serviceaccount=default:lenneflow-admin-sa
```
Then Create a bearer token for the service account
```kubernetes
kubectl create token lenneflow-admin-sa --duration=2160h
```
Please choose a duration that minimizes the need for frequent updates. In this example we choose 2160h = 90 days
