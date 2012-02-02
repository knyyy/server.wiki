# API Documentation
<a name="top">Top</a>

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
* <a href="#userCreate">User Create</a>
* <a href="#userRead">User Read</a>
* <a href="#userInfoRead">User Info Read</a>
* <a href="#userStatsRead">User Stats Read</a>
* <a href="#userSearch">User Search</a>
* <a href="#userUpdate">User Update</a>
* <a href="#userChangePassword">User Change Password</a>
* <a href="#userDelete">User Delete</a>
* <a href="#campaignCreate">Campaign Create</a>
* <a href="#campaignRead">Campaign Read</a>
* <a href="#campaignSearch">Campaign Search</a>
* <a href="#campaignUpdate">Campaign Update</a>
* <a href="#campaignDelete">Campaign Delete</a>
* <a href="#classCreate">Class Create</a>
* <a href="#classRead">Class Read</a>
* <a href="#classRosterRead">Class Roster Read</a>
* <a href="#classSearch">Class Search</a>
* <a href="#classUpdate">Class Update</a>
* <a href="#classRosterUpdate">Class Roster Update</a>
* <a href="#classDelete">Class Delete</a>
* <a href="#surveyUpload">Survey Upload</a>
* <a href="#surveyResponseRead">Survey Response Read</a>

***
# <a name="serverConfigurationRead">Server Configuration Read</a>
***

## What does it do?
Returns information about a particular ohmage install.

## URL
    config/read

## Accessibility
Anyone may access this API call.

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

<a href="#top">Back to Top</a>

***
# <a name="statelessAuthentication">Stateless Authentication</a>
***

## What does it do?
Allows one-time authenticated access for initial mobile application logins. Returns the user's hashed password if authentication is successful.

## URL
    user/auth

## Accessibility
Anyone may access this API. It helps if they are already a user in the system.

## Input Parameters
* (r) user = The username of the user attempting to login.
* (r) password = The password of the user attempting to login.
* (r) client = The client name of the device performing the action (e.g., ohmage-android)

## Example POST
    POST /app/user/auth HTTP/1.1
     Host: dev.ohmage.org
     User-Agent: Mozilla/5.0 (Linux; U; Android 1.0; en-us; ...) ...
     Content-Length: byte-length-of-content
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

<a href="#top">Back to Top</a>

***
# <a name="statefulAuthentication">Stateful Authentication</a>
***

## What does it do?
Generates an authentication token that can be used across multiple client requests. The duration of the authentication token is determined by server configuration. All API requests to the ohmage server must be authenticated. The authentication token serves as a stateful proxy in lieu of having to store sensitive user information in a browser cookie.

## URL
    user/auth_token

## Accessibility
Anyone may access this API. It helps if they are already a user in the system.

## Input Parameters
* (r) user = The username of the user attempting to login.
* (r) password = The password of the user attempting to login.
* (r) client = The client name of the device performing the action (e.g., ohmage-android)

## Example POST
    POST /app/user/auth_token HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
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

<a href="#top">Back to Top</a>

***
# <a name="userCreate">User Create</a>
***

## What does it do?
Creates a new user in the system. The user will have the capabilities as described by the input parameters.

## URL
    user/create

## Accessibility
Only users with admin capabilities may access this API.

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
    POST /app/user/create HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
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

<a href="#top">Back to Top</a>

***
# <a name="userRead">User Read</a>
***

## What does it do?
Returns a list of users belonging to the query criteria described by the input parameters.

## URL
    user/read

## Accessibility
TODO

## Input Parameters
* (r) auth_token = Authentication token.
* (r) client = A string representing the client.
* (o) campaign_urn_list = List of campaigns whose users you would like information.
* (o) class_urn_list = List of classes whose users you would like information about.

## Example POST
    POST /app/user/read HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
   
     auth_token=abcfcd36-ab25-4494-8434-7798cb1d718e
     &campaign_urn_list=urn:sys:andwellness
     &client=ohmage-gwt

## Output Format

### Success
    {
        "result" : "success",
        "data" : {
            "<First user name>" : {
            "first_name" : "<User's first name>",
            "last_name" : "<User's last name>",
            "organization" : "<The organization to which the user belongs>",
            "personal_id" : "<The personal ID number for the user>",
            "email_address" : "<The email address of the user or an empty string if one doesn't exist>"
            "json_data" : "<Extra JSONObject of data pertaining to this user or an empty JSONObject if no such data exists>"
        },
        "<Second user name>" : {
            ...
        },
        ...
    }

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>

***
# <a name="userInfoRead">User Info Read</a>
***

## What does it do?
Returns detailed user information regarding the logged-in user's permissions in the system and their association with classes and campaigns.

## URL
    user_info/read

## Accessibility
TODO

## Input Parameters
* (r) auth_token = Authentication token.
* (r) client = A string representing the client.

## Example POST
    POST /app/user_info/read HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
   
     auth_token=abcfcd36-ab25-4494-8434-7798cb1d718e
     &client=ohmage-gwt

## Output Format

### Success
    {
        "result" : "success",
        "data" : {
            "<requesting user's username>" : {
            "permissions": {
            "can_create_campaigns" : true
            "is_admin" : true
        },
        "campaigns" : { 
            "<First campaign URN>" : "<First campaign name>", 
            "<Second campaign URN>" : "<Second campaign name>", 
            ... 
        },
        "campaign_roles" : [ 
            "<First unique campaign role>", 
            "<Second unique campaign role>", 
            ... 
        ],
        "classes" : { 
            "<First class URN>" : "<First class name>", 
            "<Second class URN>" : "<Second class name>",
            ...
         },
         "class_roles" : [ 
             "<First unique class role>", 
             "<Second unique class role>",
             ...
         ]
    }

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>

***
# <a name="userStatsRead">User Stats Read</a>
***

## What does it do?
Returns the following statistics about a user: hours since last survey upload, hours since last mobility upload, past day percent successful survey location updates, past day percent successful mobility location updates. The 'user' must be part of the 'campaign'. Also, the 'user' must be either the user that generated the 'auth_token' and the campaign must be running, or they must be a supervisor in the 'campaign'.

## URL
    user_stats/read

## Accessibility
TODO

## Input Parameters
### Supports Token-Based Authentication ...
* (r) auth_token = A valid authentication token from user/auth_token

### ... or User-Password Authentication
* (r) user = A username of the user attempting to login
* (r) password = A password for the above user. 

### Additional Parameters
* (r) client = A string identifying the client performing the action.
* (r) campaign_urn = A campaign URN specifying the campaign to return stats against.
* (r) username = This is the username of the user's data that the stats are being calculated against.

## Example POST
    POST /app/user_info/read HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
   
     campaign_urn=urn:ohmage:nih:moms
     &client=ohmage-gwt
     &auth_token=abcfcd36-ab25-4494-8434-7798cb1d718e
     &username=username

## Output Format

### Success
    {
        "result":"success",
        "stats" : {
            "Hours Since Last Survey Upload" : 3.5,
            "Hours Since Last Mobility Upload" : 6.78,
            "Past Day Percent Successful Survey Location Updates" : 0.45,
            "Past Day Percent Successful Mobility Location Updates" : 1.0
        }
    }

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>

***
# <a name="userSearch">User Search</a>
***

## What does it do?
Designed for administrators to view all of the information in the system, this API provides a user with the ability to see anything about users. Providing no parameters will provide you with everything about all of the users in the system; the proverbial "with great power comes great responsibility" should be greatly considered here.

## URL
    user/search

## Accessibility
Only admins may access this API call.

## Input Parameters
* (r) auth_token = A valid authentication token from user/auth_token
* (r) client = A string identifying the client performing the action.
* (o) username = A partial username string limiting the results only those users whose username contains this string.
* (o) admin = true/false, this limits the results to only those users whose admin status matches this parameter.
* (o) enabled = true/false, this limits the results to only those users whose account's enabled status matches this parameter.
* (o) new_account = true/false, this limits the results to only those users whose new account status matches this parameter.
* (o) campaign_creation_privilege = true/false, this limits the results to only those users whose campaign creation privilege matches this parameter.
* (o) first_name = A partial first name string limiting the results to only those users that have a personal entry and their first name contains this string.
* (o) last_name = A partial last name string limiting the results to only those users that have a personal entry and their last name contains this string.
* (o) organization = A partial organization string limiting the results to only those users that have a personal entry and their organization value contains this string.
* (o) personal_id = A partial personal ID string limiting the results to only those users that have a personal entry and their personal ID contains this string.
* (o) email_address = A partial email address string limiting the results to only those users that have a personal entry and their email address contains this string.
* (o) json_data = A string limiting the results to only those users that have a personal entry and their JSON data contains this value.

## Example POST
    POST /app/user/search HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
   
     auth_token=abcfcd36-ab25-4494-8434-7798cb1d718e&client=ohmage-gwt&username=bob.bui&new_account=false

## Output Format

### Success
    {
        "result":"success",
        "data":{
            "username1":{
                "permissions":{
                    "admin":true,
                    "enabled":true,
                    "new_account":false,
                    "can_create_campaigns":true
                },
                "campaigns":[
                    "urn:campaign:one",
                    "urn:campaign:two"
                ],
                "classes":[
                    "urn:class:one",
                    "urn:class:two",
                    "urn:class:three"
                ]
                "personal":{
                   "first_name":"First",
                   "last_name":"Last",
                   "organization":"CENS",
                   "personal_id":"12345",
                   "email_address":"root@localhost.localdomain"
                }
            },
            ...
        }    
    }

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>

***
# <a name="userUpdate">User Update</a>
***

## What does it do?
Allows updates to user information.

## URL
    user/update

## Accessibility
TODO

## Input Parameters
* (r) auth_token = Authentication token.
* (r) client = A string representing the client.
* (r) username = The user to be updated's username
* (o) admin = [true | false] Whether this user should be an admin.
* (o) enabled = [true | false] Whether or not this account should be enabled.
* (o) new_account = [true | false] Whether or not the user must change their password before being able to use any of the APIs. The default is 'true'.
* (o) campaign_creation_privilege = [true | false] Whether or not this account can create new campaigns. The default is based on how the system is currently configured.
* (Ø) first_name = The user's first name.
* (Ø) last_name = The user's last name.
* (Ø) organization = The organization to which the user belongs.
* (Ø) personal_id = The user's personal ID.
* (∏) email_address = The user's email address.
* (∏) json_data = A JSONObject containing additional information about the user.

Ø = If the user doesn't already have a personal entry, then all of the items with this symbol must be present.<br />
∏ = This is not required to create a new personal enty, but if it is included, the user must already have a personal entry or those labeled with a Ø must be present.

## Example POST
    POST /app/user/update HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
     Cookie: auth_token=dff783ce-cf1a-4cc8-b750-dee774a82e6f
    
      admin=true
      &new_account=true
      &first_name=Bob
      &last_name=Builder
      &organization=Deep Thoughts
      &personal_id=42


## Output Format

### Success
    {
        "result":"success",
    }

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>

***
# <a name="userChangePassword">User Change Password</a>
***

## What does it do?
Allows users to change their passwords. Admins also have access to this API for any user.

## URL
    user/change_password

## Accessibility
TODO

## Input Parameters
* (r) client = A short description of the client making the request.
* (r) user = Username
* (r) password = Plaintext password
* (r) new_password = New password
* (o) username = The username of the user whose password you wish to change. Only admins may use this parameter.

## Example POST
    POST /app/user/change_password HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
     Cookie: auth_token=dff783ce-cf1a-4cc8-b750-dee774a82e6f
    
      username=joe.bob
      &password=my.password
      &new_password=super.cool

## Output Format

### Success
    {
        "result":"success",
    }

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>

***
# <a name="userDelete">User Delete</a>
***

## What does it do?
Deletes users. 

## URL
    user/change_password

## Accessibility
TODO

## Input Parameters
* (r) client = A short description of the client making the request.
* (r) user = Username
* (r) password = Plaintext password
* (r) new_password = New password
* (o) username = The username of the user whose password you wish to change. Only admins may use this parameter.

## Example POST
    POST /app/user/change_password HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
     Cookie: auth_token=dff783ce-cf1a-4cc8-b750-dee774a82e6f
    
      username=joe.bob
      &password=my.password
      &new_password=super.cool

## Output Format

### Success
    {
        "result":"success",
    }

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>

***
# <a name="campaignCreate">Campaign Create</a>
***

## What does it do?
Creates campaigns. 

## URL
    campaign/create

## Accessibility
TODO

## Input Parameters
* (r) auth_token = Token
* (r) client = A short description of the client making the request.
* (r) running_state = Initial running state.
* (r) privacy_state = Initial privacy state.
* (r) class_urn_list = A comma-separated list of classes that already exist in the system and that the currently logged in user is a member of.
* (r) xml = An XML file that defines the campaign.
* (o) description = A description of the campaign.

## Example POST
    POST /app/campaign/create HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
     Set-Cookie: auth_token=dff783ce-cf1a-4cc8-b750-dee774a82e6f
    
      running_state=running
      &client=kermit
      &privacy_state=shared
      &description=Some%20description
      &classes=urn:class:pigs_in_space,urn:another:class
      &xml=xmlFile_withType"text/xml"

## Output Format

### Success
    {
        "result":"success",
    }

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>

***
# <a name="campaignRead">Campaign Read</a>
***

## What does it do?
Reads campaigns. 

## URL
    campaign/read

## Accessibility
TODO

## Input Parameters
* (r) auth_token = A valid authentication token.
* (r) client = A short description of the client making the request.
* (r) output_format = short || long || xml
* (o) campaign_urn_list = urn:campaign:CS101,urn:campaign:CS102
* (o) start_date = 2011-11-01
* (o) end_date = 2011-11-11
* (o) privacy_state = shared || private
* (o) running_state = running || stopped
* (o) user_role = author (used as a filter on the logged-in user)
* (o) class_urn_list = urn:class:class1,urn:class:class2

## Example POST
    POST /app/campaign/read HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
     Set-Cookie: auth_token=dff783ce-cf1a-4cc8-b750-dee774a82e6f
    
      running_state=running
      &client=ohmage-js
      &privacy_state=shared
      &description=Some%20description
      &classes=urn:class:pigs_in_space,urn:another:class
      &xml=xmlFile_withType"text/xml"

## Output Format

### Success -- short output_format
    {
        "result" : "success",
        "metadata" : {
            "number_of_results": 2, 
            "items" : [
                "urn:campaign1", 
                "urn:campaign2"
            ]
        },
        "data": 
        {
            "urn:campaign1": {
                "name":"campaign1",
                "icon_url":http://some.domain/path/to/icon.extension",
                "authored_by":"The name of the entity, not necessarily the user, that authored or owns this campaign.",
                "running_state" : "running",
                "privacy_state" : "shared",
                "creation_timestamp":"2010-04-20 20:08:21",
                "user_roles" : ["author", "participant", "analyst"],
                "description" : "Awesome campaign!"
            },
            "urn:campaign2": {
                "name":"campaign2",
                "running_state" : "inactive",
                "privacy_state" : "private",
                "creation_timestamp":"2010-03-20 20:08:21",
                "user_roles" : ["author"],
                "description" : "Lame campaign o.O"
            }
        }
    }

### Success -- long output_format

    {
        "result":"success", 
        "metadata": {
            "number_of_results": 2, 
            "items" : [
                "urn:campaign:campaign1", 
                "urn:campaign:campaign2"
            ]
        }
        "data":[ {
            "urn:campaign:campaign1": {
                "name":"CHIPTS",
                "creation_timestamp":"2010-04-20 20:08:21.634121"
                "description":"monitoring sleep patterns",
                "icon_url":"http://some.domain/path/to/icon.extension",
                "authored_by":"The name of the entity, not necessarily the user, that authored or owns this campaign.",
                "running_state":"running",
                "privacy_state":"public",
                "user_roles":["author", "participant", "analyst"]
                "classes":["urn:class:CS101", "urn:class:CS202",...]
                "user_role_campaign":{ 
                    "author":["Bob","Jane","Bill"], 
                    "supervisor":["Miss.Jones"],
                    "participant":["Bob","Jane","Anna"],
                    "analyst":["Bob","Joe","Mike"]
                },
               "xml": "<XML Configuration>",
           },
           "urn:campaign:campaign2": {
               ...
           }, 
          ...
         ]
     }

### Success -- xml output_format

    <The contents of the XML.>

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>

***
# <a name="campaignSearch">Campaign Search</a>
***

## What does it do?
This API is intended for administrators to view any information about any of the campaigns in the system. If all of the optional parameters are missing, then all of the information about all of the campaigns in the system is returned. With great power comes great responsibility.

## URL
    campaign/search

## Accessibility
Admin access only.

## Input Parameters
* (r) auth_token = auth_token
* (r) client = ohmage-gwt
* (o) campaign_urn = A partial campaign URN to limit the results to only those campaigns whose URN contain this value.
* (o) campaign_name = A partial campaign name to limit the results to only those campaigns whose name contains this value.
* (o) description = A partial campaign description to limit the results to only those campaigns whose description contains this value.
* (o) xml = A partial XML to limit the results to only those campaigns whose XML contains this value.
* (o) authored_by = A partial authored by value to limit the results to only those campaigns that contain an authored by value and whose value contains this value.
* (o) start_date = An ISO 8601-formatted date to limit the results to campaigns that were created on or after this date.
* (o) end_date = An ISO 8601-formatted date to limit the results to campaigns that were created on or before this date.
* (o) privacy_state = A campaign privacy state limiting the results to campaigns that have this privacy state.
* (o) running_state = A campaign running state limiting the results to campaigns that have this running state.

## Example POST
    POST /app/campaign/search HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
     Set-Cookie: auth_token=dff783ce-cf1a-4cc8-b750-dee774a82e6f
    
      running_state=running
      &client=ohmage-gwt
      &privacy_state=shared
      &description=Some%20description
      &classes=urn:class:pigs_in_space,urn:another:class
      &xml=xmlFile_withType"text/xml"

## Output Format

### Success
    {
        "result" : "success",
        "data" : {
            "urn:campaign1": {
            "name" : "campaign1",
            "description" : "Awesome campaign!",
            "xml" : "<The campaign's XML>",
            "creation_timestamp":"2010-04-20 20:08:21",
            "running_state" : "running",
            "privacy_state" : "shared",
            "user_role_camaign" : {
            "participant" : [
                "user1",
                "user2"
             ],
             "analyst" : [
                 "user1",
                 "user3"
             ],
             "author" : [
                 "user2"
             ],
             "supervisor" : [
                 "user2",
                 "user4
             ]
         },
         "classes" : [
             "urn:class:one",
              "urn:class:two"
         ]
         "icon_url":"http://some.domain/path/to/icon.extension",
         "authored_by":"The name of the entity, not necessarily the user, that authored or owns this campaign."
     },
     "urn:campaign2": {
         ...
    }

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>

***
# <a name="campaignUpdate">Campaign Update</a>
***

## What does it do?
Updates campaigns.

## URL
    campaign/update

## Accessibility
TODO

## Input Parameters
* (r) auth_token = Token
* (r) client = A short description of the client making the request.
* (r) campaign_urn = URN for the campaign being modified.
* (o) running_state = New running state.
* (o) privacy_state =  New privacy state.
* (o) class_list_add = A comma-separated list of classes that already exist in the system and that the currently logged in user is a member of. Any classes that are in this list but the campaign is not current associated with will have a new association created and its members will also be associated with the campaign.
* (o) class_list_remove = A comma-separated list of classes that already exist in the system and that the currently logged in user is a member of. Any classes that are in this list will have their associations removed and the user-campaign relationship removed as well
* (o) xml = A new XML file that defines the campaign.
* (o) description = A new description of the campaign.
* (o) user_role_list_add = A list of users and roles to add to the campaign with the format user1;role1,user2;role1,user1;role2
* (o) user_role_list_remove = A list of users and roles to remove from the campaign with the format user1;role1,user1;role2,user2;role3

## Example POST
    POST /app/campaign/update HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
     Set-Cookie: auth_token=dff783ce-cf1a-4cc8-b750-dee774a82e6f
    
      running_state=running
      &client=ohmage-gwt
      &auth_token=de2c22ac-db47-47a4-8ec6-1522906061e0
      &campaign_urn=urn:some:campaign
      &running_state=running
      &privacy_state=shared
      &description=Some%20description
      &classes=urn:class:artificial_intelligence,urn:another:class
      &xml=xmlFile_withType"text/xml"

## Output Format

### Success
    {
        "result" : "success"
    }

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>

***
# <a name="campaignDelete">Campaign Delete</a>
***

## What does it do?
Deletes campaigns.

## URL
    campaign/delete

## Accessibility
TODO

## Input Parameters
* (r) auth_token = Token
* (r) client = A short description of the client making the request.
* (r) campaign_urn = The URN of the campaign that is to be deleted.

## Example POST
    POST /app/campaign/delete HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
     
      auth_token=fb4f20c4-792e-4106-ac14-1cf82884aaf1&campaign_urn=urn:campaign:quit_smoking&client=ohmage-android

## Output Format

### Success
    {
        "result" : "success"
    }

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>

***
# <a name="classCreate">Class Create</a>
***

## What does it do?
Creates classes.

## URL
    class/create

## Accessibility
TODO

## Input Parameters
* (r) auth_token = The authentication token.
* (r) client = A string representing the client.
* (r) class_urn = The new class' URN.
* (r) class_name = The new class' name.
* (o) description = An optional description for the class.

## Example POST
    POST /app/class/create HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
     
      auth_token=abcfcd36-ab25-4494-8434-7798cb1d718e
      &class_urn=urn:class:new
      &class_name=New class.
      &client=ohmage-js

## Output Format

### Success
    {
        "result" : "success"
    }

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>

***
# <a name="classRead">Class Read</a>
***

## What does it do?
Returns class names, descriptions and users for one or many classes.

## URL
    class/read

## Accessibility
TODO

## Input Parameters
* (r) auth_token = The authentication token.
* (r) client = A string representing the client.
* (r) class_urn_list = A comma-separated list of class URNs.

## Example POST
    POST /app/class/read HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
     
      auth_token=abcfcd36-ab25-4494-8434-7798cb1d718e
      &class_urn=urn:class:los_angeles
      &client=ohmage-MWoC

## Output Format

### Success
    {
        "result":"success",
        "data": {
            "urn:class:user:is:privileged" : {
            "name" : "AndWellness",
            "description" : "Ohmage, formerly known as AndWellness and intermittently known as Mobilize and incorrectly pronounced as homage."
             "users" : {
                "joe.shmoe" : "privileged",
                "other.guy" : "restricted",
                 "some.one" : "restricted",
                 ...
             }
         },
         "urn:class:user:is:restricted" : {
             "name" : "Other",
             "description" : "",
             "users" : {
                 "this.guy" : "",
                 "joe.shmoe" : "",
                 ...
             }
         }
     }

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>

***
# <a name="classRosterRead">Class Roster Read</a>
***

## What does it do?
Returns a CSV text file containing newline-separated lists of users associated with the provided class URNs.

## URL
    class/roster/read

## Accessibility
TODO

## Input Parameters
* (r) auth_token = The authentication token.
* (r) client = A string representing the client.
* (r) class_urn_list = A comma-separated list of class URNs.

## Example POST
    POST /app/class/read HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
     
      auth_token=abcfcd36-ab25-4494-8434-7798cb1d718e
      &class_urn=urn:class:los_angeles
      &client=ohmage-MWoC

## Output Format

### Success
    <class id>,<first username>,<first user's class role>
    <class id>,<second username>,<second user's class role>
    <second class id>,<third username>,<third user's class role>
    <second class id>,<first username>,<first user's second class role>
    ...

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>

***
# <a name="classSearch">Class Search</a>
***

## What does it do?
This API is designed for administrators to allow them to read all of the information about any class. If none of the optional parameters that limit the results are given, then all information about all classes will be returned. Great power, great responsibility.

## URL
    class/search

## Accessibility
TODO

## Input Parameters
* (r) auth_token = The authentication token.
* (r) client = A string representing the client.
* (o) class_urn = A partial class URN limiting the results to only those classes whose URN contains this value.
* (o) class_name = A partial class name limiting the results to only those classes whose name contains this value.
* (o) description = A partial class description limiting the results to only those classes whose description contains this value.

## Example POST
    POST /app/class/search HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
     
      auth_token=abcfcd36-ab25-4494-8434-7798cb1d718e
      &class_urn=urn:class:los_angeles
      &client=ohmage-MWoC

## Output Format

### Success
    {
        "result" : "success",
        "data" : {
            "urn:class:one" : {
                "name" : "Class One",
                "description" : "This class has a description.",
                "usernames" : [
                    "user1",
                    "user2",
                    "user3"
                ],
                "campaigns" : [
                    "urn:campaign:one",
                    "urn:campaign:two"
                ],
            },
            "urn:class:two" : {
                "name" : "Class 2",
                "usernames" : [
                    "user3",
                    "user4",
                    "user5"
                 ],
                 "campaigns" : [
                     "urn:campaign:one"
                 ]
            }
        }
    }     
      

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>

***
# <a name="classUpdate">Class Update</a>
***

## What does it do?
Allows classes to be modified. Users may be added or removed and the class metadata (name and description) may be modified.

## URL
    class/update

## Accessibility
TODO

## Input Parameters
* (r) auth_token = The authentication token.
* (r) client = A string representing the client.
* (r) class_urn = URN for the class being modified.
* (o) class_name = A new name for the class.
* (o) description = A new description of the class.
* (o) user_list_add = A list of users and their roles to add to the class . The format is `<username1>;<role1>,<username2>;<role2>,...` The users will be added to all of the campaigns associated with this class based on the campaign's default role.
* (o) user_list_remove = A list of users to remove from the class and subsequently prunes their permissions if necessary.

## Example POST
    POST /app/class/update HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
     
      auth_token=abcfcd36-ab25-4494-8434-7798cb1d718e
      &client=ohmage-MWoC
      &class_urn=urn:some:class:that:user:is:privileged:in
      &name=New%20name
      &description=Some%20description
      &user_list_add=privileged.gal;privileged,restricted.guy;restricted
      &user_list_remove=user.to.remove1,user.to.remove2

## Output Format

### Success
    {
        "result" : "success"
    }     
      
### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>

***
# <a name="classRosterUpdate">Class Roster Update</a>
***

## What does it do?
Allows the list of users that belong to a class to be updated. The class rosters are CSV files where each line must be of the form: `<Existing class URN>,<Existing username>,<Valid class role>`

## URL
    class/roster/update

## Accessibility
TODO

## Input Parameters
* (r) auth_token = The authentication token.
* (r) client = A string representing the client.
* (r) roster = `<Contents of the roster file.>`

## Example POST
    POST /app/class/roster/update HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
     
      auth_token=abcfcd36-ab25-4494-8434-7798cb1d718e
      &client=ohmage-MWoC
      &roster=<Contents of file.>

## Output Format

### Success
    {
        "result" : "success",
        "warning_messages" : [JSONArray of warning messages]
    }     
      
### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>

***
# <a name="classDelete">Class Delete</a>
***

## What does it do?
Removes a class from the system.

## URL
    class/delete

## Accessibility
TODO

## Input Parameters
* (r) auth_token = The authentication token.
* (r) client = A string representing the client.
* (r) class_urn = The URN of the class to remove.

## Example POST
    POST /app/class/delete HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
     
      auth_token=abcfcd36-ab25-4494-8434-7798cb1d718e
      &client=ohmage-MWoC
      &class_urn=urn:class:out_of_date

## Output Format

### Success
    {
        "result" : "success"
    }     
      
### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>

***
# <a name="surveyUpload">Survey Upload</a>
***

## What does it do?
Allows survey responses for a particular campaign to be uploaded to the system. The content type must be multipart/form-data. Images may be attached with a content type of `image/jpeg`.

## URL
    survey/upload

## Accessibility
TODO

## Input Parameters
* (r) client = A string representing the client.
* (r) campaign_urn = A campaign URN.
* (r) campaign_creation_timestamp = The creation timestamp of the campaign.
* (r) username = The username of the participant taking the survey.
* (r) password = The hashed password of the participant taking the survey.
* (r) client = A string representing the client.
* (r) surveys = A JSON array of data packets (See below for specification.)
* 0...n image attachments for the survey dependent on how many images are present in the data payload. Each image must be represented as an attached file where the filename must refer to a UUID contained the survey data JSON

## Example POST
    POST /app/survey/upload HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
     Content-Type: multipart/form-data, Boundary=AAABBB

       --AAABBB
       content-disposition: form-data; name="campaign_urn"

       urn:mobilize:sleep
       --AAABBB
       content-disposition: form-data; name="campaign_creation_timestamp"

       00:00:01 01-01-01
       --AAABBB
       content-disposition: form-data; name="client"

       android-2.2
       --AAABBB
       content-disposition: form-data; name="username"

       beyonce
       --AAABBB
       content-disposition: form-data; name="password"

       hashedPassword
       --AAABBB
       content-disposition: form-data; name="surveys"

       ... JSON data ...
       --AAABBB 
       content-disposition: attachment; name="f1718569-2d54-4706-b3ac-2e6d63ad023b"
       content-type: image/jpeg
       content-transfer-encoding: binary
        
       ... contents of jpeg ...
       --AAABBB

## Survey Response JSON Format

Each campaign running in an ohmage application represents a grouping of surveys. Each survey upload is represented by a JSON object that must adhere to the following specification. TODO: link to campaign docs

All fields are required.

<table border="1" cellpadding="10" cellspacing="0">
<tr bgcolor="#99CCFF"><th>JSON Key</th><th>Usage/Description</th></tr>
<tr><td>survey_key</td><td>A UUID unique to this survey response.</td></tr>
<tr><td>time</td><td>An int specifying the survey completion time by the number of milliseconds since the UNIX epoch.</td></tr>
<tr><td>timezone</td><td>The timezone ID for the timezone of the device when this survey was taken.</td></tr>
<tr><td>location_status</td><td>A string describing location status. Must be one of: unavailable, valid, inaccurate, stale. <u>If the status is unavailable, it is an error to send a location object.</u></td></tr>
<tr><td>location</td><td>A JSON object for housing location data.<br />
<table border="1">
<tr><td>latitude</td><td>A double representing latitude.</td></tr>
<tr><td>longitude</td><td>A double representing longitude.</td></tr>
<tr><td>provider</td><td>A non-empty string representing the location provider. (e.g., GPS or network).</td></tr>
<tr><td>accuracy</td><td>A float representing accuracy in meters from actual location.</td></tr>
<tr><td>time</td><td>A long value representing the milliseconds since the UNIX epoch at which time this location value was collected.</td></tr>
<tr><td>timezone</td><td>The timezone ID for the timezone of the device when this location value was collected.</td></tr>
</table>
</td></tr>
<tr><td>survey_id</td><td>A string defining a survey in the campaign's associated configuration file at the XPath <tt>/surveys/survey/id</tt></td></tr>
<tr><td>survey_launch_context</td><td>A JSON object with variable properties that describes the survey's launch context. <br />
<table border="1">
<tr><td>launch_time</td><td>The milliseconds since the UNIX epoch when this survey was started.</td></tr>
<tr><td>launch_timezone</td><td>The timezone of the device when this survey was started.</td></tr>
<tr><td>active_triggers</td><td>A JSONArray of the names of the triggers (reminders) that were active when the survey was launched. If no reminders were active (i.e., the survey was launched manually), this must be an empty JSON array.</td></tr>
</table>
</td></tr>
<tr><td>responses</td><td>A JSON array composed of JSON object prompt responses and/or JSON object repeatable set responses. 
<br />
<table border="1">
<tr><td colspan="2">Repeatable Set: A JSON object with the following elements.</td></tr>
<tr><td>repeatable_set_id</td><td>A string id for a repeatable set of prompts.</td></tr>
<tr><td>skipped</td><td>A boolean string which identifies that the extra iterations of the repeatable set were skipped (the end user refused to answer another iteration instead of just stopping normally).</td></tr>
<tr><td>not_displayed</td><td>A boolean string. If true, identifies that the repeatable set was not displayed to the end user. If true, the responses element must be an empty array.</td></tr>
<tr><td>responses</td><td>An array of objects representing the prompt responses in this repeatable set.<br /></td></tr>
</table>
<table border="1">
<tr><td colspan="2">Single Prompt Response: A JSON object with the following elements.</td></tr>
<tr><td>prompt_id</td><td>A string id for a prompt.</td></tr>
<tr><td>value</td><td>The data type of this value is dependent on the prompt type.</td></tr>
</table>
</td></tr>
</table>

## Data Type Examples
<table border="1" cellpadding="10" cellspacing="0">
<tr bgcolor="#99CCFF">
<th>Prompt Type</th><th>Constraints</th><th>Example</th>
</tr>
<tr>
<td><tt>number</tt> or <tt>hours_before_now</tt></td><td>An integer within a range.</td><td>`"value":1</td>
</tr>
<tr>
<td><tt>text</tt></td><td>Free-form text.</td><td>`"value":"I just tweeted that I updated my Facebook status."</td>
</tr>
<tr>
<td><tt>multi_choice</tt></td><td>A JSON array of items where each item is an integer key from a table of key-value pairs representing the choices.</td><td>`"value":[0,1,2]</td>
</tr>
<tr>
<td><tt>multi_choice_custom</tt></td><td>A JSON array of label values chosen by the user.</td><td>`"value":["apple","banana"]</td>
</tr>
<tr>
<td><tt>single_choice</tt></td><td>An item that is an integer key from a table of key-value pairs representing the choices</td><td>`"value":1</td>
</tr>
<tr>
<td><tt>single_choice_custom</tt></td><td>The label value of the item the user chose.</td><td>`"value":"spork"</td>
</tr>
<tr>
<td><tt>photo</tt></td><td>A UUID for uniquely labeling the upload of the binary data.</td><td>`"value":"fb788b16-34f4-4bdb-886a-e76926399adc"</td>
</tr>
</table>

## An Example Survey Response
    [
        {
            "time":1257272467077,
            "timezone":"PT",
            "location_status":"valid"
            "location": {
                "latitude":38.8977,
                "longitude":-77.0366,
                "accuracy":30,
                "time":1257272467077,
                "timezone":"PT"
            },
            "survey_launch_context": {
                "launch_time":1257272467077,
                "launch_timezone":"PT",
                "active_triggers":[]
            }
            "survey_id":"specificStressfulEvent",
            "responses: [
                {
                    "prompt_id":"specificStressfulEventHoursAgo",
                    "value":1
                },
                {
                    "prompt_id":"specificStressfulEventWhatHappened",
                    "value":"I sat on the 405 for an hour in practically stopped traffic."
                },
                {
                    "prompt_id":"specificStressfulEventPhoto",
                    "value":"e5bc0c9a-5773-4088-80ad-af7d0e3c14fb"
                }
            ] 
        }
    ]

## Prompt Response When a User Skips a Prompt

When the user intentionally skips a question (i.e., by pressing "Skip"), the response must be set to the special string `SKIPPED`. Whether a prompt is skippable or not depends on its configuration.
  
    "responses":[
        {
            "prompt_id":"advertisingType",
            "value":"SKIPPED"
        },...
    ]

## Prompt Response When a Prompt Is Conditionally Not Displayed 

When a prompt is not displayed because of a condition evaluating to false, the string `NOT_DISPLAYED` must be sent as the response.  

    "responses":[
        {
            "prompt_id":"snackChoice",
            "value":"NOT_DISPLAYED"
        },...
     ]

## Output Format

### Success
    {
        "result" : "success"
    }     
      
### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>

***
# <a name="surveyResponseRead">Survey Response Read</a>
***

## What does it do?
Allows reading of survey responses with a variety of output formats and many different ways of controlling the items present in the response. 

## URL
    survey_response/read

## Accessibility
TODO

## Input Parameters
### Supports Token-Based Authentication ...
* (r) auth_token = A valid authentication token from user/auth_token

### ... or User-Password Authentication
* (r) user = A username of the user attempting to login
* (r) password = A password for the above user. 

### Additional Parameters
* (r) campaign_urn = A valid campaign URN for the currently logged in user.
* (r) client = The name of the software client accessing the API.
* (r) column_list = One or more of the URNs in the table belown in a comma-separated list or urn:ohmage:special:all.
* (o) end_date = Must be present if start_date is present; allows querying against a date range
* (r) output_format = One of json-rows, json-columns, or csv.
* (o) pretty_print = A boolean that if true will indent JSON output.
* (o) prompt_id_list = Optional, but must be present if survey_id_list is not present. A comma separated list of prompt ids which must exist in the campaign being queried. urn:ohamge:special:all is also allowed.
* (o) privacy_state = If present, must be one of "private" or "shared". The output is dependent on the access-control rules governing the role of the logged-in user.
* (o) sort_order = Controls the SQL ORDER BY clause: a comma separated list containing user, timestamp, survey in any order. 
* (o) start_date = Optional, but must be present if end_date is present: allows querying against a date range.
* (o) suppress_metadata = A boolean [true|false] to control whether the metadata section of the output will be returned.
* (o) survey_id_list = Optional, but must be present if prompt_id_list is not present. A comma separated list of survey ids which must exist in the campaign being queried. urn:ohamge:special:all is also allowed.
* (r) user_list = A comma separated list of usernames that must be valid for the campaign being queried. urn:ohmage:special:all is also allowed.
* (o) return_id = A boolean indicating whether to return the primary key of the survey for client update/delete purposes. This parameter is only available for json-rows output.
* (o) collapse = A boolean indicating whether to collapse duplicate results: this is most useful when asking the API to provide specific columns e.g., when you only want the a list of unique users to be returned.
* (o) num_survey_responses_to_skip = The number of survey responses to skip in chronological order in which they were taken.
* (o) num_survey_responses_to_process = The number of survey responses to process after the skipping those to be skipped via 'num_survey_responses_to_skip'.

## Notes on Input Parameters
* csv output is returned as an attached file
* column_list must a comma-separated list with a maximum length of 10 column URNs or <tt>urn:ohmage:special:all</tt> may be used to retrieve all columns. For row-based output, this parameter contains the attributes that appear with each "record" in the output.
* both start_date and end_date must be ISO 8601 formatted date values. Both start_date and end_date are optional, but if one is present, the other must also be present. The server will return data for all dates if neither is present.
* For output_format=csv, pretty_print is ignored.
* Both prompt_id_list and survey_id_list are optional, but at least one of them must be present. The maximum number of prompts or surveys is ten. If you want all of the prompts or surveys in a particular campaign, use <tt>urn:ohmage:special:all</tt>.
* suppress_metadata will cause the metadata section of the output not to be returned. This parameter is ignored for JSON output.

## URNs for column_list Parameter

<table border="1">
<tr><th>URN</th><th>Description/Notes</th></tr>
<tr><td><tt>urn:ohmage:user:id</td><td>The user's username in the system.</td></tr>
<tr><td><tt>urn:ohmage:context:client</td><td>The "client" parameter set on the request for a survey upload. Client here refers to software client as opposed to user.</td></tr>
<tr><td><tt>urn:ohmage:context:location:timezone</td><td>The timezone of the device when the location object was generated.</td></tr>
<tr><td><tt>urn:ohmage:context:timezone</td><td>The timezone sent with a survey upload.</td></tr>
<tr><td><tt> urn:ohmage:context:utc_timestamp </td><td>The epoch millis sent with the survey uploaded converted to a human-readable datetime</td></tr>
<tr><td><tt> urn:ohmage:context:launch_context_short </td><td>The survey_launch_context sent with a survey upload. The short version contains the launch time and launch timezone.</td></tr>
<tr><td><tt> urn:ohmage:context:launch_context_long </td><td>The survey_launch_context sent with a survey upload. The long version contains all reminder information that was uploaded with the survey is returned.</td></tr>
<tr><td><tt>urn:ohmage:context:location:status </td><td>One of unavailable, valid, stale, inaccurate.</td></tr>
<tr><td><tt> urn:ohmage:context:location:latitude</td><td>If the location_status, is unavailable, this value will be null or the empty string for csv output, otherwise it will be a double representing the latitude.</td></tr>
<tr><td><tt> urn:ohmage:context:location:longitude </td><td>If the location_status, is unavailable, this value will be null or the empty string for csv output, otherwise it will be a double representing the longitude.</td></tr>
<tr><td><tt> urn:ohmage:context:location:timestamp </td><td>The epoch milliseconds representing when the location was generated. If the location_status, is unavailable, this value will be null or the empty string for csv output.</td></tr>
<tr><td><tt> urn:ohmage:context:location:accuracy </td><td>The location accuracy in meters. If the location_status is unavailable, this value will be null or the empty string for csv output.</td></tr>
<tr><td><tt>urn:ohmage:context:location:provider</td><td>The location provider (e.g., GPS or network). If the location_status is unavailable, this value will be null or the empty string for csv output.</td></tr>
<tr><td><tt> urn:ohmage:repeatable_set:id</td><td>The repeatable set id, if one exists.</td></tr>
<tr><td><tt> urn:ohmage:repeatable_set:iteration </td><td>The repeatable set iteration, if one exists.</td></tr>
<tr><td><tt> urn:ohmage:survey:id </td><td>The survey id of the uploaded survey. Also the same value as the survey id from the associated campaign configuration.</td></tr>
<tr><td><tt> urn:ohmage:survey:id </td><td>The survey id of the uploaded survey. Also the same value as the survey id from the associated campaign configuration.</td></tr>
<tr><td><tt> urn:ohmage:survey:title </td><td>The survey title retrieved from the associated campaign configuration.</td></tr>
<tr><td><tt> urn:ohmage:survey:description </td><td>The survey description retrieved from the associated campaign configuration.</td></tr>
<tr><td><tt> urn:ohmage:survey:privacy_state </td><td>The survey's privacy state: private or shared.</td></tr>
<tr><td><tt> urn:ohmage:prompt:response </td><td>The user's prompt response. This value may be a number, a string, a JSON Array, or a JSON Object, depending on its prompt type When this URN is present in the column list passed to the API, the server will generate a unique column for each prompt in the query output. The label on the prompt column will be urn:ohmage:prompt:promptId where promptId is the actual id of the prompt in its associated configuration file.</td></tr>
<tr><td><tt> urn:ohmage:context:epoch_millis </td><td>The milliseconds since the UNIX epoch at which time this survey was completed.</td></tr>
<tr><td><tt> urn:ohmage:special:all </td><td>A special value that tells this API to return all items for a specific parameter e.g., all users would be user_list=urn:special:ohmage:all. This value is supported for user_list, prompt_id_list, survey_id_list, and column_list.</td></tr>
</table>

## Paging

To do paging, you will need to use the num_survey_responses_to_skip, which will skip responses immediately after aggregating the data beginning with the first record, and num_survey_responses_to_process parameters, which will process this number of records starting after the records to be skipped have been. The responses are aggregated in descending chronological order, so the first survey response to be skipped will be the most recently generated survey response.

For example, if there are 100 records that would be returned, the number of records per page are 10, and the user wants to view the third page, you should pass 20 for num_survey_responses_to_skip and 10 for num_survey_responses_to_process. This will return survey responses 21 through 30.

The numbers do not need to coincide in any way. You may skip 13 and process 43. Also, you may skip and/or process more records than would be returned. If there are only 50 records, you may skip and/or process 100. If you skip more records than would be returned, you will be returned no survey responses. If you attempt to process more than would be returned, it will begin after the number skipped, if any remain, and process until the end of the list and stop.

## Example POST
    
    POST /app/survey_response/read HTTP/1.1
     Host: www.andwellness.org
     User-Agent: Mozilla/5.0 (Linux; U; Android 1.0; en-us; ...) ...
     Content-Length: byte-length of content
     Content-Type: application/x-www-form-urlencoded
       
      campaign_urn=urn:campaign:mobilize:sleep
      &client=r_web
      &user_list=user1,user2
      &start_date=2010-09-13
      &end_date=2010-09-14
      &auth_token=auth_token
      &prompt_id_list=urn:ohmage:special:all
      &output_format=json-columns

## Output Format -- JSON Columns
The column output is defined by two sections.

### Metadata
* campaign_name = An echo of the campaign provided to the API
* campaign_version = An echo of the campaign version provided to the API (to be discontinued)
* number_of_prompts = The number of prompt responses in the output
* number_of_surveys = The number of survey responses in the output
* items = An array of the included column names
### Data
* An array of objects where each object is labelled by column name (from the items array in the metadata section) and contains an array of values specific to that column. For prompt responses, the values array is accompanied by a context object with the relevant prompt metadata.

### Example
    {
        "result": "success",
        "metadata": {
            "campaign_urn":"urn:campaign:nih",
            "number_of_prompts": 3, 
            "number_of_surveys":1,
            "items:[           
                "urn:ohmage:prompt:id:whatDidYouEat",
                "urn:ohmage:prompt:id:foodGroup",
                "urn:ohmage:prompt:id:howDoesItMakeYouFeel",
                "urn:ohmage:context:user",
                "urn:ohmage:context:timestamp",
                "urn:ohmage:context:timezone", 
                "urn:ohmage:context:location:longitude",
                "urn:ohmage:context:location:latitude"
            ]
        }, 
        "data": {
            "urn:ohmage:context:user":{
                "values":["user1","user1","user1"]
            }
           "urn:ohmage:prompt:id:whatDidYouEat":{
               "context": {
                   "unit":"food unit",
                   "prompt_type":"single_choice",
                   "display_type:"category",
                  "choice_glossary":{
                      "0":"broccoli",
                      "1":"salad",
                      "2":"cookies"
                  }
              }
              "values":[0,1,2]
          }, 
          "urn:ohmage:prompt:id:foodGroup":{
              "context": {
                  "unit":"food unit",
                  "prompt_type":"single_choice",
                  "display_type:"category"
                  "choice_glossary":{
                      "0":"vegetable",
                      "1":"fruit",
                      "2":"snack"
                  }
              },
              values:[0,0,2]
          },
          "urn:ohmage:prompt:id:howDoesItMakeYouFeel":{
              "context": {
                  "prompt_type":"single_choice",
                  "display_type:"category"
                  "choice_glossary":{
                      "0":"full",
                      "1":"empty",
                      "2":"fun"
                  }
              },
              values:[0,1,2],
          },
          "urn:ohmage:context:epoch_millis":{
              "values": [
                  7238973829,2783972895,23894023834
              ]
          },
          "urn:ohmage:context:timezone":{
              "values": [ "MST", "CST", "EST" ]
          },
          "urn:ohmage:context:location:longitude":{
              "values":[ 43.106, 5.674, -9.7096 ]
          },
          "urn:ohmage:context:location:latitude":{
              "values": [ -84.603, -84.765, 51.579 ]
          }
      }
    }

## Output Format -- JSON Rows
    {
        "data": [
        {
            "client": "android",
            "latitude": null,
            "launch_context_long": {
                "active_triggers": [],
                "launch_time": 2390983229,
                "launch_timezone":"America/LosAngeles"
             },
             "launch_context_short": {"launch_time":2390983229, "launch_timezone":"America/LosAngeles"},
             "location_accuracy": null,
             "location_provider": null,
             "location_status": "unavailable",
             "location_timestamp": null,
             "longitude": null,
             "privacy_state": "private",
             "repeatable_set_id": null,
             "repeatable_set_iteration": null,
             "responses": {
                 "ActivityBeforeSleep": {
                     "prompt_choice_glossary": {
                         "0": {"label": "Homework"},
                         "1": {"label": "Internet"},
                         "2": {"label": "Games"},
                         "3": {"label": "TV"},
                         "4": {"label": "Socializing"},
                         "5": {"label": "Social-networking"},
                         "6": {"label": "Chores"},
                         "7": {"label": "Reading"},
                         "8": {"label": "Other"}
                     },
                     "prompt_display_type": "category",
                     "prompt_response": 3,
                     "prompt_text": "What were you doing during the hour before going to bed?",
                     "prompt_type": "single_choice",
                     "prompt_unit": "Activity",
                     "prompt_index":0
                 },
                 "HoursOfSleep": {
                     "prompt_display_type": "measurement",
                     "prompt_response": 8,
                     "prompt_text": "How many hours of sleep did you get?",
                     "prompt_type": "number",
                     "prompt_unit": "Hours",
                     "prompt_index":1
                 },
                 "PhoneInterruption": {
                     "prompt_choice_glossary": {
                         "0": {
                             "label": "No",
                             "value": "0"
                         },
                         "1": {
                             "label": "Yes",
                             "value": "1"
                         }
                     },
                     "prompt_display_type": "category",
                     "prompt_response": 0,
                     "prompt_text": "If you woke up during the night, was it because of phone calls/text messages?",
                     "prompt_type": "single_choice",
                     "prompt_unit": "Unit",
                     "prompt_index":2
                 },
                 "SleepQuality": {
                     "prompt_choice_glossary": {
                         "0": {
                             "label": "Very bad",
                             "value": "-2"
                         },
                         "1": {
                             "label": "Bad",
                             "value": "-1"
                         },
                         "2": {
                             "label": "Ok",
                             "value": "0"
                         },
                         "3": {
                             "label": "Good",
                             "value": "1"
                         },
                         "4": {
                             "label": "Very good",
                             "value": "2"
                         }
                     },
                     "prompt_display_type": "category",
                     "prompt_response": 3,
                     "prompt_text": "How would you rate your sleep quality?",
                     "prompt_type": "single_choice",
                     "prompt_unit": "Level",
                     "prompt_index":3
                 },
                 "SleepTime": {
                     "prompt_choice_glossary": {
                         "0": {"label": "Before 9 pm"},
                         "1": {"label": "9:00-9:30 pm"},
                         "10": {"label": "1:30-2:00 am"},
                         "11": {"label": "After 2:00 am"},
                         "2": {"label": "9:30-10:00 pm"},
                         "3": {"label": "10:00-10:30 pm"},
                         "4": {"label": "10:30-11:00 pm"},
                         "5": {"label": "11:00-11:30 pm"},
                         "6": {"label": "11:30 pm-12:00 am"},
                         "7": {"label": "12:00-12:30 am"},
                         "8": {"label": "12:30-1:00 am"},
                         "9": {"label": "1:00-1:30 am"}
                     },
                     "prompt_display_type": "event",
                     "prompt_response": 3,
                     "prompt_text": "What time did you go to bed last night?",
                     "prompt_type": "single_choice",
                     "prompt_unit": "Time",
                     "prompt_index":4
                 },
                 "TimesWakeup": {
                     "prompt_choice_glossary": {
                         "0": {
                             "label": "0",
                             "value": "0"
                         },
                         "1": {
                             "label": "1",
                             "value": "1"
                         },
                         "2": {
                             "label": "2",
                             "value": "2"
                         },
                         "3": {
                             "label": "3 or more",
                             "value": "3"
                         }
                     },
                     "prompt_display_type": "category",
                     "prompt_response": 1,
                     "prompt_text": "How many times did you wake up during the night?",
                     "prompt_type": "single_choice",
                     "prompt_unit": "Times",
                     "prompt_index":5
                 },
                 "WakeupTime": {
                     "prompt_choice_glossary": {
                         "0": {"label": "Before 5:00 am"},
                         "1": {"label": "5:00-5:30 am"},
                         "10": {"label": "9:30-10:00 am"},
                         "11": {"label": "10:00-10:30 am"},
                         "12": {"label": "10:30-11:00 am"},
                         "13": {"label": "11:00-11:30 am"},
                         "14": {"label": "11:30 am-12:00 pm"},
                         "15": {"label": "After 12:00 pm"},
                         "2": {"label": "5:30-6:00 am"},
                         "3": {"label": "6:00-6:30 am"},
                         "4": {"label": "6:30-7:00 am"},
                         "5": {"label": "7:00-7:30 am"},
                         "6": {"label": "7:30-8:00 am"},
                         "7": {"label": "8:00-8:30 am"},
                         "8": {"label": "8:00-9:00 am"},
                         "9": {"label": "9:00-9:30 am"}
                     },
                     "prompt_display_type": "event",
                     "prompt_response": 2,
                     "prompt_text": "What time did you wake up this morning?",
                     "prompt_type": "single_choice",
                     "prompt_unit": "Time",
                     "prompt_index":6
                 },
                 "timeToFallAsleep": {
                     "prompt_choice_glossary": {
                         "0": {"label": "Shorter"},
                         "1": {"label": "Normal"},
                         "2": {"label": "Longer"}
                     },
                     "prompt_display_type": "category",
                     "prompt_response": 0,
                     "prompt_text": "Compared to normal, how long did it take you to fall asleep?",
                     "prompt_type": "single_choice",
                     "prompt_unit": "Time",
                     "prompt_index":7
                 }
             },
             "survey_description": "Observe and collect sleep pattern",
             "survey_id": "SleepPattern",
             "survey_title": "Sleep Pattern",
             "time": 239892893289
             "timezone": "America/Los_Angeles",
             "user": "hollywood.bbf",
             "utc_timestamp": "2011-06-01 15:57:32"
         }
         "number_of_prompts": 7,
         "number_of_surveys": 1
     },
         "result": "success"
     }

## Output Format -- CSV

This example query

    curl -v -d "auth_token=928368c8-b78f-49eb-a214-d98165df01a1
              &campaign_urn=urn:campaign:ca:lausd:Addams_HS:CS101:Fall:2011:Sleep
              &client=curl
              &user_list=josh.test
              &start_date=2011-04-16
              &end_date=2011-04-26
              &prompt_id_list=urn:ohmage:special:all
              &output_format=csv
              &column_list=urn:ohmage:survey:id,urn:ohmage:survey:title,urn:ohmage:prompt:response"
              http://localhost:8080/app/survey_response/read

leads to the following output.

    ##begin metadata
    #     {"result":"success";"campaign_urn":"urn:campaign:ca:lausd:Addams_HS:CS101:Fall:2011:Sleep";"number_of_prompts":80;"number_of_surveys":16}
        ## end metadata
    ## begin prompt contexts
     #{"HowTired":{"unit":null;"display_label":"Tiredness Level";"prompt_type":"single_choice";"choice_glossary":[{"2":{"value":"1";"label":"Less tired"}};{"1":{"value":"0";"label":"Normal"}};{"0":{"value":"-1";"label":"More tired"}}]}}
     #{"PhoneInterruption":{"unit":null;"display_label":"Phone/SMS Sleep Interruption";"prompt_type":"single_choice";"choice_glossary":[{"1":{"value":"1";"label":"Yes"}};{"0":{"value":"0";"label":"No"}}]}}
     #{"timeToFallAsleep":{"unit":null;"display_label":"Time to Sleep";"prompt_type":"single_choice";"choice_glossary":[{"2":{"label":"Longer"}};{"1":{"label":"Normal"}};{"0":{"label":"Shorter"}}]}}
     #{"WakeupTime":{"unit":null;"display_label":"Wakeup time";"prompt_type":"single_choice";"choice_glossary":[{"15":{"label":"After 12:00 pm"}};{"13":{"label":"11:00-11:30 am"}};{"14":{"label":"11:30 am-12:00 pm"}};{"11":{"label":"10:00-10:30 am"}};{"12":{"label":"10:30-11:00 am"}};{"3":{"label":"6:00-6:30 am"}};{"2":{"label":"5:30-6:00 am"}};{"1":{"label":"5:00-5:30 am"}};{"10":{"label":"9:30-10:00 am"}};{"0":{"label":"Before 5:00 am"}};{"7":{"label":"8:00-8:30 am"}};{"6":{"label":"7:30-8:00 am"}};{"5":{"label":"7:00-7:30 am"}};{"4":{"label":"6:30-7:00 am"}};{"9":{"label":"9:00-9:30 am"}};{"8":{"label":"8:00-9:00 am"}}]}}
     #{"SleepTime":{"unit":null;"display_label":"Sleep time";"prompt_type":"single_choice";"choice_glossary":[{"3":{"label":"10:00-10:30 pm"}};{"2":{"label":"9:30-10:00 pm"}};{"10":{"label":"1:30-2:00 am"}};{"1":{"label":"9:00-9:30 pm"}};{"0":{"label":"Before 9 pm"}};{"7":{"label":"12:00-12:30 am"}};{"6":{"label":"11:30 pm-12:00 am"}};{"5":{"label":"11:00-11:30 pm"}};{"4":{"label":"10:30-11:00 pm"}};{"9":{"label":"1:00-1:30 am"}};{"8":{"label":"12:30-1:00 am"}};{"11":{"label":"After 2:00 am"}}]}}
     #{"SleepQuality":{"unit":null;"display_label":"Sleep quality";"prompt_type":"single_choice";"choice_glossary":[{"3":{"value":"1";"label":"Good"}};{"2":{"value":"0";"label":"Ok"}};{"1":{"value":"-1";"label":"Bad"}};{"0":{"value":"-2";"label":"Very bad"}};{"4":{"value":"2";"label":"Very good"}}]}}
     #{"TimesWakeup":{"unit":null;"display_label":"Times wakeup";"prompt_type":"single_choice";"choice_glossary":[{"3":{"value":"3";"label":"3 or more"}};{"2":{"value":"2";"label":"2"}};{"1":{"value":"1";"label":"1"}};{"0":{"value":"0";"label":"0"}}]}}
     #{"Concentration":{"unit":null;"display_label":"Concentration Level";"prompt_type":"single_choice";"choice_glossary":[{"2":{"value":"1";"label":"More clear"}};{"1":{"value":"0";"label":"Normal"}};{"0":{"value":"-1";"label":"Less clear"}}]}}
     #{"HoursOfSleep":{"unit":null;"display_label":"Number hours of sleep";"prompt_type":"number";"choice_glossary":null}}
     #{"ActivityBeforeSleep":{"unit":null;"display_label":"Activity before Sleep";"prompt_type":"single_choice";"choice_glossary":[{"3":{"label":"TV"}};{"2":{"label":"Games"}};{"1":{"label":"Internet"}};{"0":{"label":"Homework"}};{"7":{"label":"Reading"}};{"6":{"label":"Chores"}};{"5":{"label":"Social-networking"}};{"4":{"label":"Socializing"}};{"8":{"label":"Other"}}]}}
    ## end prompt contexts
    ## begin data
     #HowTired,PhoneInterruption,WakeupTime,TimesWakeup,Concentration,timeToFallAsleep,survey:id,HoursOfSleep,SleepTime,SleepQuality,survey:title,ActivityBeforeSleep
      1,null,null,null,-1,null,SleepImpact,null,null,null,Sleep Impact,null
      null,1,8,2,null,0,SleepPattern,19,7,-2,Sleep Pattern,1
      -1,null,null,null,0,null,SleepImpact,null,null,null,Sleep Impact,null
      null,1,3,0,null,2,SleepPattern,12,6,0,Sleep Pattern,8
      -1,null,null,null,-1,null,SleepImpact,null,null,null,Sleep Impact,null
      null,1,1,3,null,1,SleepPattern,3,5,1,Sleep Pattern,0
      1,null,null,null,1,null,SleepImpact,null,null,null,Sleep Impact,null
      null,1,15,1,null,0,SleepPattern,12,0,2,Sleep Pattern,5
      -1,null,null,null,-1,null,SleepImpact,null,null,null,Sleep Impact,null
      null,1,15,1,null,0,SleepPattern,1,7,-2,Sleep Pattern,7
      1,null,null,null,1,null,SleepImpact,null,null,null,Sleep Impact,null
      null,0,1,3,null,1,SleepPattern,10,7,1,Sleep Pattern,1
      -1,null,null,null,0,null,SleepImpact,null,null,null,Sleep Impact,null
      null,0,3,3,null,0,SleepPattern,24,6,2,Sleep Pattern,4
      1,null,null,null,1,null,SleepImpact,null,null,null,Sleep Impact,null
      null,1,5,2,null,2,SleepPattern,3,11,-2,Sleep Pattern,8
    ## end data


### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>
