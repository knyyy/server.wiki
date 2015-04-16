<a name="top" />

* <a href="#validateUser">CustomData read</a>

# <a name="validateUser">CustomData read</a>

## What does it do?
Allows one-time authenticated access for initial mobile application logins. Returns the user's hashed password if authentication is successful.

## URI
    customData/read

## Access Rules
Anyone may access this API.

## Input Parameters
* (r) user = The username of the user attempting to login.
* (r) password = Hashed password.

## OR
* (r) auth_token = Auth token

## AND

* (r) client = The client name of the device performing the action (e.g., ohmage-android)
* (r) campaign_urn = campaign urn
* (r) user_list = comma separated list with users
* (r) survey_id_list = comma separated list with surveys
## Example POST
    POST /app/user/auth HTTP/1.1
     Host: dev.ohmage.org
     User-Agent: Mozilla/5.0 (Linux; U; Android 1.0; en-us; ...) ...
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded

     user=user&password=password&client=ohmage-android

## cURL Example
    curl -v -d "user=josh.test&password=password&client=curl" http://localhost:8080/app/user/auth

## Output Format

### Success
    {
       "result" : "success",
       "status": "true"
    }

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">↑ Back to Top</a>
