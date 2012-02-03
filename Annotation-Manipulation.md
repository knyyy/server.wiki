<a name="top" />

* <a href="#userCreate">Annotation Create</a>

***
# <a name="userCreate">Annotation Create</a>
***
This API will allow end users to annotate different entities in the system: survey_response, prompt_response, annotation, and date. On successful annotation creation, an id (a UUID) is returned.

## Create an annotation for a survey_response

## Input Parameters
* (r) auth_token = authentication token.
* (r) client = the ubiquitous client parameter
* (r) item = survey_response
* (r) username = the username of the user who owns the survey_response being annotated
* (r) id = the UUID of the survey_response being annotated
* (r) time = epoch milliseconds since the UNIX epoch
* (r) timezone = the timezone the client application is running in
* (r) annotation = a JSON object with arbitrary key-value pairs

## Example POST
    POST /app/annotation/create HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
   
     auth_token=02c59bf6-65a2-478e-bcb4-675b543ace26
     &client=omh.dvu
     &username=madonna
     &item=survey_response
     &id=a299df12-24c6-4e79-bb09-2563b62d1df0
     &annotation={"text":"get into the groove"}
     &time=1328312397
     &timezone=GMT

## Create an annotation for a prompt_response

## Input Parameters
* (r) auth_token = authentication token.
* (r) client = the ubiquitous client parameter
* (r) item = prompt_response
* (r) username = the username of the user who owns the prompt response being annotated
* (r) id = the UUID of the survey response that contains the prompt response being annotated
* (r) prompt_id = the prompt id of the prompt response being annotated
* (o) repeatable_set_id = the repeatable set id of the prompt_response being annotated
* (o) repeatable_set_iteration = the repeatable set iteration of the prompt_response being annotated
* (r) time = epoch milliseconds since the UNIX epoch
* (r) timezone = the timezone the client application is running in
* (r) annotation = a JSON object with arbitrary key-value pairs

## Example POST
    POST /app/annotation/create HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
   
     auth_token=02c59bf6-65a2-478e-bcb4-675b543ace26
     &client=omh.dvu
     &username=madonna
     &item=prompt_response
     &id=a299df12-24c6-4e79-bb09-2563b62d1df0
     &prompt_id=lyrics
     &annotation={"text":"if we took a holiday"}
     &time=1328312397
     &timezone=GMT

### Output Format

#### Success
    {
       "result" : "success",
       "id" : "1690c1d7-8929-4db7-96d1-b56d1ac674ae"
    }

#### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.



