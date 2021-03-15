# /Session 
* all the api required for the user to experience one session.
* refer to [API contract template](https://github.com/we-are-number-1/yumble/wiki/API-Contract-template) for help.

Base url: http://yumble.com/session

## Get createRoom
| Method  | Path                            | Description                                                                           | Sample payload and response                                                      |
|---------|---------------------------------|---------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| GET     | /createRoom?groupCode={HX8192}  | Create roomId for others to join in database<br>Note:<br>* no security, global access | Sample 200 Response:<br><br>```{```<br>     ```"roomId": "HX8192"```<br>```}```  |

## Get joinRoom
| Method  | Path                            | Description                                                                           | Sample payload and response                                                      |
|---------|---------------------------------|---------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| GET     | /joinRoom?groupCode={HX8192}  | Create an userId to join a room with its roomId | Sample 200 Response:<br><br>```{```<br>     ```"userId": "24"```<br>```}```  |

## Get Results
| Method  | Path                            | Description                                                                           | Sample payload and response                                                      |
|---------|---------------------------------|---------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| GET     | /Results?groupCode={HX8192}  | Show the final three restaurants in order of most votes to least, preferences, and who was in the lobby | Sample 200 Response:<br><br>```{```<br>     ```"First Choice": "KFC"```<br><br>     ```"Second Choice": "Pizza hut"```<br><br>     ```"Third Choice": "M"```<br>  ```}```  |

## Add new template here