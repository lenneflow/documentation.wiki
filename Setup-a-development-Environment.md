# Instructions
**Note:** To deploy the application without importing the entire source code, please find the kubernetes files under following link<br>
https://github.com/lenneflow/lenneflow-deployment<br>
Refer to the Readme of the repository<br><br>

The Lenneflow application consist of multiple projects, with the main project Lenneflow that can be found in the repository linked below.<br> 
https://github.com/lenneflow/lenneflow.git<br>
Follow these steps to set up your environment:

## Import the Project
Begin by importing the project into your preferred Integrated Development Environment (IDE). We recommend using IntelliJ Ultimate for the best experience.

## Link Projects
Once the project is imported, ensure that all modules are correctly linked. For each module (microservice), locate the build.gradle file, right-click on it, and select "Link Project."

<img src="https://github.com/user-attachments/assets/40fac2f9-08a9-4ace-bd73-74160295e48d" width="500">

## Prepare Prerequisites
Before starting the project, you must complete the following prerequisites:

#### MongoDB and RabbitMQ Setup 
Follow the instructions provided at following links to set up your database and RabbitMQ servers.<br>

* MongoDB <br>
https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-ubuntu/#std-label-install-mdb-community-ubuntu<br>
* RabbitMQ <br>
https://www.rabbitmq.com/docs/install-debian <br>


#### Deploy Lenneflow-k8s-api
You can either deploy the application in a virtual machine or import the source code to run locally using IntelliJ. Ensure to manage the application port to avoid conflicts. By deploying, it is recommended to run the app as a service with admin rights. 

#### Set Up a Local Kubernetes Cluster 
For development purposes, you can install a local Kubernetes cluster using MicroK8s. Detailed instructions can be found here.<br>
https://github.com/lenneflow/documentation/wiki/Setup-MicroK8s-Cluster <br><br>

If you have an AWS account and prefer to run functions on it, you may skip the local Kubernetes setup. After launching the application, provide your AWS credentials, as AWS is the only supported cloud provider at this time. Support for Azure and Google Cloud will be available soon.

## Configuration
After completing the prerequisites, it’s time to configure the application. You will need to provide RabbitMQ and MongoDB credentials for the following modules:
* Function Service
* Worker Service
* Workflow Service
* Orchestration Service

Please locate the application.properties file in every module and edit it. <br>

For MongoDB
```
spring.data.mongodb.host=[hostname]
spring.data.mongodb.username=[username]
spring.data.mongodb.password=[password in clear]
spring.data.mongodb.port=[port]
```
For RabbitMQ
```
rabbit.address=[hostname]
rabbit.password=[password in clear]
rabbit.username=[username]
rabbit.port=[port]
```
Note: The Account Service is still in development, so no credentials are required for it.

## Start the Application
With everything configured, you can start the application by launching each microservice. Make sure to start the Eureka Service first, as it enables service autodiscovery during local runs. 

<img src="https://github.com/user-attachments/assets/17c7bcb3-339e-4117-8fc6-e35ee376a9b3" width="500">


When deploying in a Kubernetes environment, the Eureka Service will not be necessary due to Kubernetes' built-in autodiscovery capabilities.
Now that your application is running, you can begin testing. For guidance, please refer to the user documentation linked here.

#### Swagger Documentation
API documentation is available for each microservice at the following endpoints:
* Function Service: [root url]/api/functions/swagger.html
* Worker Service: [root url]/api/workers/swagger.html
* Workflow Service: [root url]/api/workflows/swagger.html
* Orchestration Service: [root url]/api/control/swagger.html



