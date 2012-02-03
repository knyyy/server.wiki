This API will allow end users to annotate different entities in the system: survey_response, prompt_response, annotation, and date.

Here are some example API calls.

# Create an annotation for a survey_response

## Input Parameters
* (r) auth_token = authentication token.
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
     &username=madonna
     &item=survey_response
     &id=a299df12-24c6-4e79-bb09-2563b62d1df0
     &annotation={"text":"get into the groove"}

### Output Format

#### Success
    {
       "result" : "success",
       "id" : "1690c1d7-8929-4db7-96d1-b56d1ac674ae"
    }

#### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.



