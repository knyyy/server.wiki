<a name="top" />

* <a href="#userCreate">Annotation Create</a>

***
# <a name="userCreate">Annotation Create</a>
***
This API will allow end users to annotate different entities in the system: survey_response, prompt_response, annotation, and date. On successful annotation creation, an id (a UUID) is returned.

## Annotate a Survey Response

### Input Parameters
* (r) auth_token = authentication token.
* (r) client = the ubiquitous client parameter
* (r) item = survey_response
* (r) username = the username of the user who owns the survey_response being annotated
* (r) id = the UUID of the survey_response being annotated
* (r) time = epoch milliseconds since the UNIX epoch
* (r) timezone = the timezone the client application is running in
* (r) annotation = a JSON object with arbitrary key-value pairs

### Example POST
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

## Annotate a Prompt Response

### Input Parameters
* (r) auth_token = authentication token.
* (r) client = the ubiquitous client parameter
* (r) item = prompt_response
* (r) username = the username of the user who owns the prompt response being annotated
* (r) id = the UUID of the survey response that contains the prompt response
* (r) prompt_id = the prompt id of the prompt response
* (o) repeatable_set_id = the repeatable set id of the prompt_response, if one exists
* (o) repeatable_set_iteration = the repeatable set iteration of the prompt_response, if one exists
* (r) time = epoch milliseconds since the UNIX epoch
* (r) timezone = the timezone the client application is running in
* (r) annotation = a JSON object with arbitrary key-value pairs

### Example POST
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

## Annotate an Annotation

### Input Parameters
* (r) auth_token = authentication token.
* (r) client = the ubiquitous client parameter
* (r) item = annotation
* (r) username = the username of the user who owns the annotation being annotated
* (r) id = the UUID of the annotation being annotated
* (r) time = epoch milliseconds since the UNIX epoch
* (r) timezone = the timezone the client application is running in
* (r) annotation = a JSON object with arbitrary key-value pairs

### Example POST
    POST /app/annotation/create HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
   
     auth_token=02c59bf6-65a2-478e-bcb4-675b543ace26
     &client=omh.dvu
     &username=madonna
     &item=annotation
     &id=aa4805a2-4ec0-11e1-900f-e4ce8f075a7e
     &annotation={"text":"it would be so nice"}
     &time=1328312397
     &timezone=GMT

## Annotate a Date

### Input Parameters
* (r) auth_token = authentication token.
* (r) client = the ubiquitous client parameter
* (r) item = date
* (r) username = the username of the user this annotation refers to
* (r) id = the UUID of the annotation being annotated
* (r) time = epoch milliseconds since the UNIX epoch
* (r) timezone = the timezone the client application is running in
* (r) annotation = a JSON object with arbitrary key-value pairs

### Example POST
    POST /app/annotation/create HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
   
     auth_token=02c59bf6-65a2-478e-bcb4-675b543ace26
     &client=omh.dvu
     &username=madonna
     &item=date
     &id=aa4805a2-4ec0-11e1-900f-e4ce8f075a7e
     &annotation={"text":"4 minutes to save the world."}
     &time=1328312397
     &timezone=GMT

### Output Format

#### Success
    {
       "result" : "success",
       "id" : "89a206c6-4ec1-11e1-a26e-e4ce8f075a7e"
    }

#### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.



