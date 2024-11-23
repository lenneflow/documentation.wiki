## Overview
The Lenneflow ecosystem consist of multiple spring boot projects
-	Lenneflow
-	Lenneflow-k8s-api
-	Lenneflow-client

<img src="https://github.com/user-attachments/assets/c3f3a855-3680-410b-9651-61684b34c40f" width="650">

## Lenneflow

This is the main project. It is developed in a microservice architecture and consist of following microservices.
#### Account Service
The "account-service" microservice manages user accounts within the lenneflow application. It handles functionalities such as user registration, authentication, profile management, and password recovery. It interacts with all other microservices and ensures data integrity and privacy.

#### Function Service
The "function-service" microservice is designed to define, deploy, and manage containerized functions within a Kubernetes cluster. These functions can be invoked via REST APIs, enabling efficient workflows and seamless integration of functionalities. The service also handles horizontal scaling, automatically adjusting the number of function instances based on demand to optimize resource utilization and performance. 

#### Worker Service
The "worker-service" microservice manages Kubernetes clusters within various cloud platforms and supports local clusters as well. It enables the creation, updating, and management of these clusters. It allows also the integration with existing cloud clusters. Additionally, the worker-service manages the vertical scalability of worker nodes, optimizing resource allocation and performance.
By providing other microservices with access to the clusters, the worker-service facilitates function deployments and API communication with Kubernetes, streamlining operations and enhancing the overall efficiency of the Lenneflow application ecosystem.

#### Workflow Service
The "workflow-service" microservice is focused on defining and managing workflows within the application. It provides an API interface for creating, updating, and monitoring workflows, ensuring that all steps are clearly outlined. the workflow-service plays a crucial role in specifying the sequence of functions and their dependencies.

#### callback-Service 
The "callback-service" microservice is specifically designed to handle incoming callbacks from various workers/clusters. It efficiently manages and forwards these payloads to a RabbitMQ queue, facilitating structured message processing. It is bridge between distributed worker operations and the centralized RabbitMQ workflow message handling, ensuring reliable and ordered processing.

#### Orchestration Service
The "orchestration-service" microservice is responsible for the execution and coordination of workflows defined by the workflow-service. It manages the sequencing and timing of tasks across various microservices, ensuring that each step is executed in the correct order and that dependencies are respected. This service handles different triggers, error handling, and retries, allowing for dynamic responses to real-time conditions.


## Lenneflow-k8s-api
Lenneflow-k8s-api is a lenneflow dedicated Kubernetes API designed to master the management and orchestration of Kubernetes clusters on diverse cloud platforms. By utilizing Terraform as its core infrastructure-as-code solution, Lenneflow-k8s-api automates and standardizes the deployment, scaling, and lifecycle management of clusters, reducingcomplexity. This integration with Terraform enables provisioning, configuration, and resource management across multi-cloud environments.<br>
Follow the link below to deploy Lenneflow-k8s-api.<br>
https://github.com/lenneflow/documentation/wiki/Lenneflow-Kubernetes-API-Deployment

## Lenneflow-client
Lenneflow-client is a robust client interface for the Lenneflow application, built with Spring Boot and Bootstrap to deliver a responsive and user-friendly experience. Designed for interaction with the Lenneflow backend vis REST API, it enables users to configure, monitor, and manage workflows efficiently, ensuring good task orchestration. 



