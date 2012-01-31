# API Documentation
The client-server protocol uses [JSON](http://json.org) over HTTP. For domains that have SSL certificates, SSL/TLS 1.0 is supported.

Most server APIs may only be accessed using an HTTP POST. Exceptions are documented in the appropriate API call. Clients that attempt to use GET where it is not allowed will receive an HTTP 405.

All API calls comply with the HTTP Header `Content-Encoding: gzip`, and similarly all API calls will comply with the HTTP Header `Accept-Encoding: gzip`.

Data posted to an ohmage server must be encoded using UTF-8.

The out-of-the-box ohmage server install roots the application at /app.

In the parameter lists below, **(r)** specifies a required parameter and **(o)** specifies an optional parameter.

This API documentation is for versions 2.9 and above specified by the `ohmage-2.9` branch.

* <a href="#serverConfigurationRead">Server Configuration Read</a>
* <a href="#statelessAuthentication">Stateless Authentication</a>
* <a href="#statefulAuthentication">Stateful Authentication</a>
* <a href="#createUser">Create User</a>

***
# <a name="serverConfigurationRead" style="font-color:black;">Server Configuration Read</a>
***

## What does it do?
Returns information about a particular ohmage install.

## URL
    config/read

## Input Parameters
None.

## Example GET
    http://localhost/app/config/read

## Output Format

### Success
    {
       "result" : "success",
       "data" : {
         "application_name" : "<Name of the application>",
         "application_version" : "<Version of the application>",
         "application_build" : "<Git version number>",
         "default_survey_response_sharing_state" : "<Default response sharing state>",
         "survey_response_privacy_states" : <A JSONArray of all possible survey response sharing states for this deployment>
         "default_campaign_creation_privilege" : <A boolean representing what the default campaign creation privilege is.>
       }
    }

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<br />

***
# <a name="statelessAuthentication">Stateless Authentication</a>
***

## What does it do?
Allows one-time authenticated access for initial mobile application logins. Returns the user's hashed password if authentication is successful.

## URL
    user/auth

## Input Parameters
* (r) user -- The username of the user attempting to login.
* (r) password -- The password of the user attempting to login.
* (r) client -- The client name of the device performing the action (e.g., ohmage-android)

## Example POST
    POST /app/user/auth HTTP/1.1
     Host: www.andwellness.org
     User-Agent: Mozilla/5.0 (Linux; U; Android 1.0; en-us; ...) ...
     Content-Length: 17
     Content-Type: application/x-www-form-urlencoded

     user=user&password=password&client=ohmage-android

## Output Format

### Success
    {
       "result" : "success",
       "hashed_password": "42..."
    }

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<br />

***
# <a name="statefulAuthentication">Stateful Authentication</a>
***

## What does it do?
Generates an authentication token that can be used across multiple client requests. The duration of the authentication token is determined by server configuration. All API requests to the ohmage server must be authenticated. The authentication token serves as a stateful proxy in lieu of having to store sensitive user information in a browser cookie.

## URL
    user/auth_token

## Input Parameters
* (r) user -- The username of the user attempting to login.
* (r) password -- The password of the user attempting to login.
* (r) client -- The client name of the device performing the action (e.g., ohmage-android)

## Example POST
    POST /app/user/auth_token HTTP/1.1
     Host: www.andwellness.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: 17
     Content-Type: application/x-www-form-urlencoded

     user=user&password=password&client=ohmage-gwt

## Output Format

### Success
    {
       "result" : "success",
       "token": "1234567890"
    }

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<br />

***
# <a name="createUser">Create User</a>
***

## What does it do?
Creates a new user in the system. The user will have the capabilities as described by the input parameters. Only admin users may create new users.

## URL
    user/create

## Input Parameters
* (r) auth_token = Authentication token.
* (r) client = A string representing the client.
* (r) username = The new user's username.
* (r) password = The new user's password.
* (r) admin = [true | false] Whether this user should be an admin.
* (r) enabled = [true | false] Whether or not this account should be enabled.
* (o) new_account = [true | false] Whether or not the user must change their password before being able to use any of the APIs. The default is 'true'.
* (o) campaign_creation_privilege = [true | false] Whether or not this account can create new campaigns. The default is based on how the system is currently configured.

## Example POST
    POST /app/user/auth_token HTTP/1.1
     Host: www.andwellness.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: 1234
     Content-Type: application/x-www-form-urlencoded
     Cookie: auth_token=dff783ce-cf1a-4cc8-b750-dee774a82e6f
   
     username=new.user
     &password=new.pass
     &admin=false
     &enabled=true
     &client=ohmage-gwt

## Output Format

### Success
    {
       "result" : "success",
    }

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<br />
