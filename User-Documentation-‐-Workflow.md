# Create Workflow
After creating workers and functions, the next step is to create a workflow.<br>
In the Lenneflow application, workflow creation is distinct from creating individual workflow steps. This separation improves the visibility of the payloads.<br>
Let's start by creating a workflow.<br>
The resource path is "**/api/workflows/**".
#### Sample API Call
```curl
curl \
  --header "Content-Type: application/json" \
  --request POST\
  --data @payload.json \
  http://lenneflowserver/api/workflows/create
```
#### Sample Payload

```json
{
    "name" : "Workflow1",
    "description": "test workflow",
    "timeOutInSeconds": "100000",
    "inputDataSchemaUid": "031e2972-8067-4571-ba03-01c89ff499d0",
    "outputDataSchemaUid": "4573537b-a2cf-490b-9af3-71402f010744"
}      
```
Explanations
* **timeOutInSeconds**. The timeout of a workflow run. It is optional
* **inputDataSchemaUid** and **outputDataSchemaUid** . Same like for the functions. Refer to the function documentation to know more.<br>
https://github.com/lenneflow/documentation/wiki/User-Documentation-%E2%80%90-Function<br>

# Create Workflow Steps
There are four types of workflow steps, differing to each other in control structure:

* **Simple Step:** A standard step.
* **Switch Step:** Handles switch cases.
* **Do While Step:** Executes repeatedly until a condition is met.
* **Sub-Workflow Step:** Calls another workflow."

## Create a simple Step
#### Sample API Call
```curl
curl \
  --header "Content-Type: application/json" \
  --request POST\
  --data @payload.json \
  http://lenneflowserver/api/workflows/steps/simple/create
```
#### Sample Payload

```json
{
    "name" : "W1Step4",
    "workflowUid" : "ef2484eb-2fa0-4216-8c7b-e9bb9baca80f",
    "description": "Step 4 of workflow 1",
    "executionOrder" : 4,
    "retryCount" : 0,
    "functionId" : "4650fed2-81da-4ee2-b4b6-43251440324b",
     "inputData" : {
            "minValue": "[W2Step2.output.randomValue]",
            "maxValue": 100
        } 
}
```
Explanations
* **workflowUid**: The UID of the workflow to which this step belongs.
* **executionOrder**: Specifies the step's order of execution in the workflow, as an integer.
* **retryCount**: Number of retry attempts if the step fails to execute.
* **functionId**: ID of the function to be executed in this step.
* **inputData**: The step's input data, which must match the input schema defined for the function.

Note that **input.MinValue** is an expression. During a workflow run, you can access input and output data from each step at any time. For more information, refer to the **Access Workflow And Steps Data** section."

## Create a switch Step
#### Sample API Call
```curl
curl \
  --header "Content-Type: application/json" \
  --request POST\
  --data @payload.json \
  http://lenneflowserver/api/workflows/steps/switch/create
```
#### Sample Payload

```json
{
    "name" : "W2Step3",
    "workflowUid" : "ef2484eb-2fa0-4216-8c7b-e9bb9baca80f",
    "description": "Step 3 of workflow 2",
    "executionOrder" : 3,
    "retryCount" : 0,
    "switchCase" : "[W2Step2.output.randomValue] > 10",
    "decisionCases" : [
        {
            "name" : "true",
            "functionId" : "3c01d5ff-6a4b-4258-83f0-06416f17a6f9",
            "retryCount" : 0,
            "inputData" : {
                "sleepTimeInSeconds": 15
            }
        },
        {
            "name" : "default",
            "functionId" : "4650fed2-81da-4ee2-b4b6-43251440324b",
            "retryCount" : 0,
            "inputData" : {
                "minValue": 5,
                "maxValue": 500
            }
        }

    ]
}
```
Explanations
* **switchCase**: Specifies the case to evaluate, which can be a value or an expression as shown in the example. The result should match one of the decision case names.
* **Decision Cases**: A list of possible cases. The case that matches the result of the switchCase field will be executed. If there’s no match, the default case is executed. Note that every switch step requires a default case.

## Create a do while Step
#### Sample API Call
```curl
curl \
  --header "Content-Type: application/json" \
  --request POST\
  --data @payload.json \
  http://lenneflowserver/api/workflows/steps/while/create
```
#### Sample Payload

```json
{
    "name" : "W1Step4",
    "workflowUid" : "ef2484eb-2fa0-4216-8c7b-e9bb9baca80f",
    "description": "Step 4 of workflow 1",
    "executionOrder" : 4,
    "retryCount" : 0,
    "stopCondition" : "[W1Step4.output.randomValue] > 10"
    "functionId" : "4650fed2-81da-4ee2-b4b6-43251440324b",
     "inputData" : {
            "minValue": "[W2Step2.output.randomValue]",
            "maxValue": 100
        } 
}
```
Explanations
* **stopCondition**: The stop condition of the loop.

## Create a sub workflow Step
#### Sample API Call
```curl
curl \
  --header "Content-Type: application/json" \
  --request POST\
  --data @payload.json \
  http://lenneflowserver/api/workflows/steps/sub-workflow/create
```
#### Sample Payload

```json
{
    "name" : "W1Step4",
    "workflowUid" : "ef2484eb-2fa0-4216-8c7b-e9bb9baca80f",
    "subWorkflowUid" : "b4b6s4f8-4ee2-4216-8c7b-e9bb9bac984g",
    "description": "Step 4 of workflow 1",
    "executionOrder" : 4,
    "functionId" : "4650fed2-81da-4ee2-b4b6-43251440324b",
     "inputData" : {
            "minValue": "[W2Step2.output.randomValue]",
            "maxValue": 100
        } 
}
```
Explanations
* **subWorkflowUid**: The ID of the subworkflow to call.

# Access Workflow and Steps Data
As previously discussed, you can access both defined input and output data during a workflow run. The syntax for accessing this data is as follows:

#### Accessing Data:
For Workflow Step Data: <br>
Example<br>
**[myStep.input.minValue]**

* My Step: The name of the workflow step.
* Input: Specifies the type of data to select, which can be **input** data for the step or **output** data from it.
* MinValue: The starting point in the data path, with further segments separated by dots (e.g., data.subdata.subsubdata).<br>

There is also a special key word named **runCount** . <br>
It can be used to define the stop condition in a do while step for example **"[runCount]>7"**. The step will run 6 times. <br>

To Access Global Input Data:<br>
**[workflow.input.path.to.the.data]**<br>
The term workflow.input is static and should not be changed.

#### Creating Expressions:
For switch cases or loops, it’s necessary to create expressions for evaluation. Lenneflow can evaluate basic expressions such as + , - , >, <= and more. <br>
These can be combined with accessed data, for example, **"[myStep.input.minValue] > 0"**.