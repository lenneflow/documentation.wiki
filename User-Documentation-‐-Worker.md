# Create or Register Cluster
To execute a workflow, a worker is required. Lenneflow provides two primary options for setting up these workers:
* Create a Cluster
* Register an Existing Cluster

### Register cloud credentials
Before creating or registering a cluster, we need to provide the credentials to connect to the cloud platform.
Lenneflow needs cloud credentials in order to connect and create the cluster. Those credentials are also provided via REST call.
#### Sample API Call
```curl
curl \
  --header "Content-Type: application/json" \
  --request POST\
  --data @payload.json \
  http://lenneflowserver/api/workers/cloud/credentials/create
```
#### Sample Payload for AWS

```json
{
    "name" : "Cluster1 credential",
    "accessKey" : "ACCESSKEY",
    "secretKey" : "SECRETKEY"
}      
```

### Register Access Token
If working with a locally running cluster, obtaining a Kubernetes token is required for the connection. Refer to the local cluster documentation for instructions.<br>
https://github.com/lenneflow/documentation/wiki/Setup-MicroK8s-Cluster <br>
and then register the token.
#### Sample API Call
```curl
curl \
  --header "Content-Type: application/json" \
  --request POST\
  --data @payload.json \
  http://lenneflowserver/api/workers/cluster/api-token/create
```
#### Sample Payload for AWS

```json
{
    "description" : "Token of my local k8s",
    "token" : "THETOKEN",
    "expiration" : "dd.MM.yyyy"
}      
```

### Create a Cluster
Lenneflow enables the creation and management of Kubernetes clusters in the cloud. When creating a cluster, you can specify the minimum and maximum number of nodes for autoscaling, allowing the cluster to adjust resources dynamically based on load, as managed by the cloud provider’s autoscaler. Clusters created through Lenneflow are marked as managed clusters.

#### Sample API Call
```curl
curl \
  --header "Content-Type: application/json" \
  --request POST\
  --data @payload.json \
  http://lenneflowserver/api/workers/cluster/cloud/create
```
#### Sample Payload
```json
{
    "clusterName" : "Cluster1",
    "region" : "us-east-2",
    "cloudProvider" : "AWS",
    "kubernetesVersion" : "1.31",
    "desiredNodeCount" : "1",
    "minimumNodeCount" : "1",
    "maximumNodeCount" : "2",
    "instanceType" : "t2.medium",
    "supportedFunctionTypes": ["Type1", "Type2"],
    "amiType" : "AL2_x86_64",
    "cloudCredentialUid" : "36c27311-f664-4ac8-b20f-8cf7d72b0384"
       
}
```
* supportedFunctionTypes<br>
These are the supported types of functions. All defined functions are associated with a specific type, which indicates the types of functions supported.


### Register an Existing Cluster
If you already have fully functional clusters, Lenneflow allows you to register and integrate these clusters for use. This option is ideal for local clusters or other pre-existing clusters you wish to bring into Lenneflow. Registered clusters are marked as unmanaged clusters.
#### Sample API Call
```curl
curl \
  --header "Content-Type: application/json" \
  --request POST\
  --data @payload.json \
  http://lenneflowserver/api/workers/cluster/local/register
```
#### Sample Payload
```json
{
    "clusterName" : "Lenneflowworker",
    "cloudProvider" : "LOCAL",
    "supportedFunctionTypes": ["Type1", "Type2"],
    "description" : "Local worker",
    "apiServerEndpoint" : "https://lenneflowworker:16443",
    "kubernetesAccessTokenUid" : "7fe4e6d3-8bce-4d47-8beb-aba25d022b5a",
     "hostUrl" : "lenneflowworker"  
}
```
*apiServerEndpoint <br>
Refer to this documentation <br>
https://github.com/lenneflow/documentation/wiki/Setup-MicroK8s-Cluster <br>
to see how to get the API Server Endpoint.