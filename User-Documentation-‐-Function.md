# Create a Function
Each workflow step requires a function ID, which specifies the function to be executed in that step. To begin, we’ll define the necessary functions.

## Prerequisites: 
The function you want to define must already be available as a Docker image on Docker Hub, as it’s currently the only supported package repository. For guidance on developing a function, please refer to this link.<br>
https://github.com/lenneflow/documentation/wiki/How-to-develop-a-Function <br>

For testing purposes, we’ve created and deployed two dummy functions to Docker Hub. To learn more about their functionality, input, and output formats, refer to the following links:<br>
https://github.com/lenneflow/dummy-function-random<br>
https://github.com/lenneflow/dummy-function-sleep<br>

## Create Input and Output Schema
Each function requires input and output data at runtime. To ensure the accuracy of this data and enable seamless data exchange, it’s essential to define JSON schemas for both inputs and outputs. Lenneflow supports all official JSON Schema versions.

Here’s how to define a JSON schema:
#### Sample API Call
```curl
curl \
  --header "Content-Type: application/json" \
  --request POST\
  --data @payload.json \
  http://localhost:47003/api/functions/json-schema/create
```
#### Sample Payload

```json
{
"name" : "RandomInputSchema",
"description" : "The input schema of the function random",
"schema" : "{\"$schema\": \"http://json-schema.org/draft-04/schema#\",\"type\": \"object\",\"properties\":{\"callBackUrl\": {\"type\": \"string\"},\"inputData\": {\"type\": \"object\",\"properties\": {\"minValue\": {\"type\": \"integer\"},\"maxValue\": {\"type\": \"integer\"}},\"required\": [\"minValue\",\"maxValue\"]}},\"required\": [\"callBackUrl\",\"inputData\"]}",
"schemaVersion": "V4"

}   
```
* **schemaVersion**: The schema version. Supported versions are V3, V4, V6, V7, V201909, V202012.

## Create the function
In the following examples, we’ll use these dummy functions.<br>
To define a function, use the resource URI api/functions.
#### Sample API Call
```curl
curl \
  --header "Content-Type: application/json" \
  --request POST\
  --data @payload.json \
  http://localhost:47003/api/functions/create
```
#### Sample Payload

```json
{
  "name": "functionrandom",
  "description": "random function",
  "type": "Type7",
  "packageRepository": "DOCKER_HUB",
  "cpuRequest": "250m",
  "memoryRequest": "250Mi",
  "resourcePath": "/api/dummy/random",
  "imageName": "lenneflow/dummy-function-random",
  "lazyDeployment": false,
  "servicePort": 8080,
  "inputSchemaUid": "8c95f0f0-b210-429b-961d-3e36ac8606b1",
  "outputSchemaUid": "c6d4d62b-783b-4f8f-9b80-06a4ce3525d8"
}   
```
Some explanations.<br>
* **type**: Specifies the function type. Each cluster maintains a list of supported function types.
* **cpuRequest (optional)**: The CPU Request for the function.
* **memoryRequest (optional)**: The Memory request of the function.
* **resourcePath**: The resource path for accessing the function.
* **imageName**: The name of the Docker image on Docker Hub.
* **lazyDeployment**: If set to true, the function is deployed only when the workflow run starts.
* **servicePort**: The port exposed by the application, which becomes the container port after deployment. Lenneflow maps this to a host port between 47000 and 47999.
* **inputSchemaUid** and **outputSchemaUid**: UIDs for the respective input and output schemas.