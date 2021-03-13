# /Session 
* all the api required for the user to experience one session.
* refer to [API contract template](https://github.com/we-are-number-1/yumble/wiki/API-Contract-template) for help.

Base url: http://yumble.com/session

## Get createRoom
| Method  | Path                            | Description                                                                     | Sample payload and response                             |
|---------|---------------------------------|---------------------------------------------------------------------------------|---------------------------------------------------------|
| GET     | * /createRoom?groupCode={HX8192}  | Create roomId for others to join in database Note: * no security, global access | Sample 200 Response: ``` {    * "roomId": "HX8192" } ```  |

## Add new template here