Functions are a crucial component of a workflow and are programming language agnostic. The only requirement is that they must support REST API and be deployable as a container image.<br>

Each function must adhere to the following input payload format and accept asynchronous POST requests:
```json
{
    "callBackUrl" : "",
    "inputData": {
        }
}
```
**callBackUrl** and **inputData** are mandatory fields. <br><br>

The callBackUrl specifies the URL to which the result payload should be sent. The result payload must be structured as follows:
```json
{
    "runStatus" : "COMPLETED",
    "failureReason": "",
    "outputData": {
        }
}
```
**runStatus** and **outputData** are mandatory fields. <br><br>
##### Possible runStatus
* CANCELED
* FAILED
* PAUSED
* STOPPED
* FAILED_WITH_TERMINAL_ERROR
* COMPLETED
* COMPLETED_WITH_ERRORS
* TIMED_OUT
* SKIPPED

<br>In order to be used by Lenneflow, all functions must be deployed on Docker Hub.