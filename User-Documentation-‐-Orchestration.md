# Create Global Input Data
So far, we’ve defined input data for each workflow step individually. In the orchestration service, it's also possible to define global input data, which is not linked to any specific workflow step. This global input data is linked to the workflow and is accessible during the entire workflow run.

Let's define global input data.
#### Sample API Call
```curl
curl \
  --header "Content-Type: application/json" \
  --request POST\
  --data @payload.json \
  http://lenneflowserver/api/control/workflows/input-data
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