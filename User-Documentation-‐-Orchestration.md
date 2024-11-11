# Create Global Input Data
So far, we’ve defined input data for each workflow step individually. In the orchestration service, it's also possible to define global input data, which is not linked to any specific workflow step. This global input data is linked to the workflow and is accessible during the entire workflow run.

Let's define global input data.
#### Sample API Call
```curl
curl \
  --header "Content-Type: application/json" \
  --request POST\
  --data @payload.json \
  http://lenneflowserver/api/control/workflows/input-data/create
```
#### Sample Payload
```json
{
  "name": "globalInput",
  "description": "random function",
  "inputData": {
            "minValue": 0,
            "maxValue": 100
        } 
}   
```
When defining a workflow, we specified an **inputDataSchema**. To use global input data with this workflow, the payload must conform to the defined input data schema.

# Start a Workflow Run
There are three ways to initiate a workflow run:
* Without Global Input
* With Global Input as Payload
* With the ID of a Predefined Global Input"

### Start without Global Input
#### Sample API Call
```curl
curl \
  --header "Content-Type: application/json" \
  --request GET\
  http://lenneflowserver/api/control/workflows/{workflow-uid}/start
```

### Start with Global Input as Payload
#### Sample API Call
```curl
curl \
  --header "Content-Type: application/json" \
  --request POST\
  --data @payload.json \
  http://lenneflowserver/api/control/workflows/{workflow-uid}/start
```
#### Sample Payload
```json
{
  "name": "workflowInput",
  "description": "random function",
  "inputData": {
            "minValue": 50,
            "maxValue": 100
        } 
}  
``` 

### Start with the ID of a Predefined Global Input
#### Sample API Call
```curl
curl \
  --header "Content-Type: application/json" \
  --request GET\
  http://lenneflowserver/api/control/workflows/{workflow-uid}/input-data/{input-data-uid}/start
```

# Get the Workflow Run Status
After starting the workflow, you can access the run status.
#### Sample API Call
```curl
curl \
  --header "Content-Type: application/json" \
  --request GET\
  http://lenneflowserver/api/control/workflows/run/{run-uid}/state
```