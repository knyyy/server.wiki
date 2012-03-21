<a name="top" />

* <a href="#userCreate">User Create</a>
* <a href="#userRead">User Read</a>
* <a href="#userInfoRead">User Info Read</a>
* <a href="#userStatsRead">User Stats Read</a>
* <a href="#userSearch">User Search</a>
* <a href="#userUpdate">User Update</a>
* <a href="#userChangePassword">User Change Password</a>
* <a href="#userDelete">User Delete</a>

***
# <a name="userCreate">User Create</a>
***

## What does it do?
Creates a new user in the system. The user will have the capabilities as described by the input parameters.

## URI
    user/create

## Access Rules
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

## cURL Example
    curl -v -d "username=george.costanza&password=serenity.now&admin=false&enabled=true" http://localhost:8080/app/user/create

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

## URI
    user/read

## Access Rules
The requester must be a supervisor in all campaigns present in the campaign_urn_list and privileged in the class_urn_list.

## Input Parameters
* (r) auth_token = Authentication token. May also be set using the Set-Cookie header.
* (r) client = A string representing the client.
* (o) campaign_urn_list = List of campaigns whose users you would like information.
* (o) class_urn_list = List of classes whose users you would like information about.
* (o) num_to_skip = The number of user's to skip.
* (o) num_to_return = The number of user's information to return.

## Example POST
    POST /app/user/read HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
   
     auth_token=abcfcd36-ab25-4494-8434-7798cb1d718e
     &campaign_urn_list=urn:sys:andwellness
     &client=ohmage-gwt

## cURL Example
    curl -v -d "auth_token=d80685d4-db0e-45d8-82b3-ce93f8f37369&campaign_urn_list=urn:campaign:ucla:sleep&client=curl" http://dev.andwellness.org/app/user/read

## Output Format

### Success
    {
        "result" : "success",
        "metadata" : {
            "total_num_results" : <Total number of users that matched the criteria as opposed to those returned from paging.>
        }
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

## URI
    user_info/read

## Access Rules
Requesters may only use this API to query about their own data and relationships in the system.

## Input Parameters
* (r) auth_token = Authentication token. May also be set using the Set-Cookie header.
* (r) client = A string representing the client.

## Example POST
    POST /app/user_info/read HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
   
     auth_token=abcfcd36-ab25-4494-8434-7798cb1d718e
     &client=ohmage-gwt

## cURL Example
    curl -v -d "auth_token=3de9c54f-3797-43c2-9185-fbb1a6b3da99&client=curl" http://localhost:8080/app/user_info/read    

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

## URI
    user_stats/read

## Access Rules
See the access rules for [survey_response/read](https://github.com/cens/ohmageServer/wiki/Survey-Manipulation#wiki-surveyResponseRead).

## Input Parameters
### Supports Token-Based Authentication ...
* (r) auth_token = A valid authentication token from user/auth_token. May also be set using the Set-Cookie header.

### ... or User-Password Authentication
* (r) user = A username of the user attempting to login
* (r) password = A password for the above user. 

### Additional Parameters
* (r) client = A string identifying the client performing the action.
* (r) campaign_urn = A campaign URN specifying the campaign to return stats against.
* (r) username = This is the username of the user's data that the stats are being calculated against.

## Example POST
    POST /app/user_stats/read HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
   
     campaign_urn=urn:ohmage:nih:moms
     &client=ohmage-gwt
     &auth_token=abcfcd36-ab25-4494-8434-7798cb1d718e
     &username=username

## cURL Example
    curl -v -d "auth_token=c01fc44d-d116-43a0-bd7b-9221bc53697d&user=john.c&campaign_urn=urn:campaign:giant_steps&client=curl" http://localhost:8080/app/user_stats/read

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

## URI
    user/search

## Access Rules
Only admins may access this API call.

## Input Parameters
* (r) auth_token = A valid authentication token from user/auth_token. May also be set using the Set-Cookie header.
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

## cURL Example
    curl -v -d "auth_token=abcfcd36-ab25-4494-8434-7798cb1d718e&client=ohmage-gwt&username=bob.bui&new_account=false" http://localhost/app/user/search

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

## URI
    user/update

## Access Rules
Only admins may access this API.

## Input Parameters
* (r) auth_token = Authentication token.
* (r) client = A string representing the client.
* (r) username = The user to be updated's username
* (o) admin = [true | false] Whether this user should be an admin.
* (o) enabled = [true | false] Whether or not this account should be enabled.
* (o) new_account = [true | false] Whether or not the user must change their password before being able to use any of the APIs. The default is 'true'.
* (o) campaign_creation_privilege = [true | false] Whether or not this account can create new campaigns. The default is based on how the system is currently configured.
* (o) delete_personal_info = [true | false] Whether or not all personal info (first name, last name, organization, personal ID) should be deleted.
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

## cURL Example
    curl -v -d "auth_token=c01fc44d-d116-43a0-bd7b-9221bc53697d&username=britney.s&admin=false&enabled=true&new_account=true" http://localhost:8080/app/user/update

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

## URI
    user/change_password

## Access Rules
Admins may change passwords on behalf of other users. All other users may only change their own password.

## Input Parameters
* (r) auth_token = The logged-in user's authentication token.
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
      &client=test

## cURL Example
    curl -v -d "client=curl&username=login_name&password=current_password&new_password=new_password" https://localhost:8080/app/user/change_password
      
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

## URI
    user/delete

## Access Rules
Only admins may delete users.

## Input Parameters
* (r) client = A short description of the client making the request.
* (r) user = Username
* (r) user_list = A list of comma-separated user names to delete.

## Example POST
    POST /app/user/change_password HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
    
      auth_token=84w8fsf9-wjj4-w84f84-h4h84hsf9j4
      &user_list=joe.bob,other.guy

## cURL Example
    curl -v -d "auth_token=c01fc44d-d116-43a0-bd7b-9221bc53697d&user_list=ferris.bueller" http://localhost:8080/app/user/delete

## Output Format

### Success
    {
        "result":"success",
    }

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>