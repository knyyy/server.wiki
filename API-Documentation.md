# API Documentation
The client-server protocol uses [JSON](json.org) over HTTP. For domains that have SSL certificates, SSL/TLS 1.0 is supported.

Most server APIs may only be accessed using an HTTP POST. Exceptions are documented in the appropriate API call. Clients that attempt to use GET where it is not allowed will receive an HTTP 405.

All API calls comply with the HTTP Header `Content-Encoding: gzip`, and similarly all API calls will comply with the HTTP Header `Accept-Encoding: gzip`.

Data posted to an ohmage server must be encoded using UTF-8.

The out-of-the-box ohmage server install roots the application at /app.

In the parameter lists below, **(r)** specifies a required parameter and **(o)** specifies an optional parameter.

This API documentation is for versions 2.9 and above specified by the `ohmage-2.9` branch.

* <a href="#serverConfigurationRead">Server Configuration Read</a>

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
    {
        "result" : "failure",
        "errors":[
            {
                "code":0000,
                "text":,"<explanatory text>"
            }
        ]
    }
