### Overview
The Lenneflow ecosystem consist of multiple spring boot projects
-	Lenneflow
-	Lenneflow-k8s-api
-	Lenneflow-qms-api
-	Lenneflow-client


### Lenneflow

This is the main project. It is developed in a microservice architecture and consist of following microservices.
#### Account Service
The "account-service" microservice manages user accounts within the lenneflow application. It handles functionalities such as user registration, authentication, profile management, and password recovery. It interacts with all other microservices and ensures data integrity and privacy.

#### Function Service
The "function-service" microservice is designed to define, deploy, and manage containerized functions within a Kubernetes cluster. These functions can be invoked via REST APIs, enabling efficient workflows and seamless integration of functionalities. The service also handles horizontal scaling, automatically adjusting the number of function instances based on demand to optimize resource utilization and performance. 

#### Worker Service
The "worker-service" microservice manages Kubernetes clusters within various cloud platforms and supports local clusters as well. It enables the creation, updating, and management of these clusters. It allows also the integration with existing cloud clusters. Additionally, the worker-service manages the vertical scalability of worker nodes, optimizing resource allocation and performance.
By providing other microservices with access to the clusters, the worker-service facilitates function deployments and API communication with Kubernetes, streamlining operations and enhancing the overall efficiency of the Lenneflow application ecosystem.

#### Workflow Service
#### Orchestration Service



