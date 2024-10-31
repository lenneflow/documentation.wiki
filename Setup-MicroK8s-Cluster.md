## Instructions
For development purposes, we are using MicroK8s, though alternatives like Minikube are also available. This guide explains how to set up a MicroK8s cluster on an Ubuntu server 22.04.

#### Install MicroK8s
```bash
install MicroK8s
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

To add additional nodes, use the command:
```bash
microk8s add-node
```