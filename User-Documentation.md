# Create or Register Worker
To execute a workflow, a worker is required. Lenneflow provides two primary options for setting up these workers:

### Create a Cluster
Lenneflow enables the creation and management of Kubernetes clusters in the cloud. When creating a cluster, you can specify the minimum and maximum number of nodes for autoscaling, allowing the cluster to adjust resources dynamically based on load, as managed by the cloud provider’s autoscaler. Clusters created through Lenneflow are marked as managed clusters.

* Sample API Call
```curl
curl \
  --header "Content-Type: application/json" \
  --request POST\
  --data @payload.json \
  http://localhost:47004/api/workers/cluster/create
```
* Sample Payload
* Sample Response

### Register an Existing Cluster
If you already have fully functional clusters, Lenneflow allows you to register and integrate these clusters for use. This option is ideal for local clusters or other pre-existing clusters you wish to bring into Lenneflow. Registered clusters are marked as unmanaged clusters.
* Sample API Call
```curl
curl \
  --header "Content-Type: application/json" \
  --request POST\
  --data @payload.json \
  http://localhost:47004/api/workers/cluster/register
```
* Sample Payload
* Sample Response