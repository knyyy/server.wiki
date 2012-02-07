## What does it do?
Returns information about a particular ohmage install.

## URI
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
         "default_campaign_creation_privilege" : <A boolean representing what the default campaign creation privilege is>
         "mobility_enabled" : <A boolean representing the visibility status of mobility visualizations in the front-end>
       }
    }

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.
