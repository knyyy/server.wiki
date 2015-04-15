<a name="top" />

* <a href="#all">All</a>
* <a href="#rpe">Rpe</a>
* <a href="#wellness">Wellness</a>
* <a href="#injury">Injury</a>

# <a name="rpe-well-inj-data">Rpe, Wellness, Injury data</a>

## What does it do?
Allows one-time authenticated access for initial mobile application logins. Returns the user's hashed password if authentication is successful.

## URI
    user/validate

## Access Rules
Anyone may access this API.

## Input Parameters
* (r) user = The username of the user attempting to login.
* (r) password = Hashed password.
* (r) client = The client name of the device performing the action (e.g., ohmage-android)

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
