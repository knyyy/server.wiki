# Error Handling

## JSON response structure

Notice that the errors element is an array. This will be deprecated in a future release because in practice the ohmage APIs never return more than one error.

    {
        "errors":[
            {
                "code":0000,
                "text":"explanatory text"
            },
            ...
        ]
    }

Error codes are composed of a four digit code where the first two digits indicate the error domain and the last two digits indicate the specific error within that domain.

## Unknown System Errors

* No response. This can occur in the case of a networking issue (timeout, DNS error).
* HTTP 500 Server Error. This can occur in the case of a server logical error. In cases where known exceptions occur, the server will attempt to respond with error code 103. However, there are certain cases where it may not be possible.  An HTTP 500 error indicates a serious problem.

## Known System Errors

* <s>0100 - unknown subdomain</s>
* 0101 - JSON syntax error (unparseable message)
* 0102 - no data in message
* 0103 - server error (a serious problem: logical, IO, SQL, or other severe error)
* <s>0104 - session expired (used in AJAX communication to handle redirects) - the URL to redirect to is supplied by the server</s>

## Authentication

These error codes can be returned for any feature that is blocked by authentication.

* 0200 - authentication failed (unknown user, bad password, unknown or expired token, user not in campaign)
* 0201 - user's account is disabled
* 0202 - new account attempting to access a service without changing default password first
* 0203 - user attempting to lookup information about another user for which they do not have permission to access
* 0204 - user doesn't have sufficient permissions to create a new campaign
* 0205 - User doesn't belong to any campaigns.
* 0206 - User does not have permissions to modify a class.
* 0207 - Invalid new password.

## URL POST Parameter Errors
* <s>0300 - missing JSON data</s>
* <s>0301 - unknown request type</s>
* 0302 - missing client
* <s>0303 - unknown protocol version</s>
* <s>0304 - invalid campaign id</s>

## General JSON Packet Errors
* 0400 - missing or invalid date
* 0401- missing or invalid time
* 0402 - missing or invalid timezone
* <s>0403 - missing or invalid location</s>
* 0404 - invalid latitude
* 0405 - invalid longitude
* 0406 - invalid accuracy
* 0407 - invalid provider
* 0408 - invalid location_status
* 0409 - location existence problem (it either exists and it shouldn't or it should exist and it doesn't)
* 0410 - invalid location timestamp

## Mobility Upload Errors
* 0500 - missing or invalid subtype
* 0501 - missing or invalid mode
* <s>0502 - missing sensor data ("data" element)</s>
* 0503 - missing accel_data
* 0504 - missing or invalid speed

## Survey Upload Errors
* <s>0600 - missing or invalid version_id></s>
* <s>0601 - missing or invalid group_id</s>
* 0602 - missing responses
* 0603 - invalid response (specifics depend on the prompt type)
* 0604 - invalid campaign URN
* 0605 - missing or invalid survey id
* 0606 - missing or invalid survey_launch_context
* 0607 - invalid user role: only participants can upload surveys
* 0608 - campaign is not running so uploads cannot be accepted
* 0609 - campaign is out of date (this is the rare case where the phone has a campaign that has been replaced on the server with a new campaign with the same URN)
* 0610 - campaign_creation_timestamp is malformed (only used in 2.6+)

## Survey Response (read and update)
* 0700 - missing or invalid date
* 0701 - invalid user in query [user in query does not exist or does not belong to any campaign that the logged in user belongs to]
* <s>0702 - invalid campaign in query [the logged in user is attempting a query against a campaign they don't belong to or a campaign that doesn't exist]</s>
* <s>0703 - invalid prompt id in query [a prompt id maps to the disallowed metadata displayType or the promptId does not exist in the configuration]</s>
* 0704 - too many or too few users in query (max is 10, min is 0); invalid user name in list; for all users, list does not contain urn:sys:special:all
* 0705 - either prompt_id_list or survey_id_list must be sent, not both; too many prompt_ids sent (max is 10); too many survey_ids sent (max is 10)
* <s>0706 - time range is too long (max is 30 days)</s>
* 0707 - invalid survey_id [the surveyId does not exist for the campaign]
* 0708 - invalid column id
* <s>0709 - at least one query user (the u parameter) does not belong to the campaign in the query</s>
* 0710 - invalid output format
* 0711 - both start date and end date must be present or they must both not be present
* 0712 - invalid value for pretty_print
* 0713 - invalid value for return_id
* 0714 - invalid value for suppress_metadata
* 0715 - invalid value for sort_order
* 0716 - campaign running_state is stopped and a participant is attempting to read or update
* 0717 - campaign privacy_state is private and an analyst is attempting to read
* 0718 - a participant is attempting to query another user's data
* <s>0719 - an analyst or author is attempting to change the privacy_state</s>
* 0720 - survey_key parameter is invalid
* 0721 - collapse parameter is invalid
* 0722 - invalid prompt id in query
* 0723 - invalid survey response privacy state

## Campaign
* 0800 - no campaigns found
* 0801 - General campaign creation failure.
* <s>0802 - Invalid initial running state for new campaign.</s>
* <s>0803 - Invalid initial privacy state for new campaign.</s>
* 0804 - Invalid campaign XML for new campaign.
* <s>0805 - Unable to add class to new campaign.</s>
* <s>0806 - General campaign deletion failure.</s>
* 0807 - Invalid URN.
* 0808 - Campaign not found.
* 0809 - User not allowed to delete campaign.
* 0810 - Invalid output format in campaign/read..
* 0811 - Invalid privacy state in campaign/read.
* 0812 - Invalid running statein campaign/read. 
* 0813 - Invalid user role in campaign/read.
* 0814 - Invalid campaign description.
* 0815 - Campaign update failed.
* 0816 - Insufficient permissions for campaign.
* 0817 - Unknown prompt ID.
* 0818 - New campaign XML and current campaign XML don't have the same URN and/or name.
* 0819 - The user doesn't belong to the campaign.
* <s>0820 - Missing required campaign XML.</s>
* <s>0821 - Missing required running state.</s>
* <s>0822 - Missing required privacy state.</s>
* <s>0823 - Missing required class ID list.</s>
* <s>0824 - The campaign already exists.</s>

## Image Query
* 0900 - no image found
* 0901 - not an image for the campaign name and version found in the query
* 0902 - invalid size parameter
* 0903 - invalid image UUID

## Mobility Query
* <s>1000 - logged-in user and query user do not share a common campaign</s>
* <s>1001 - invalid query name ("i" parameter is invalid)</s>

## Survey Response Function Query
* 1100 - unknown function name

## Class
* 1200 - General class manipulation error.
* 1201 - Invalid class URN.
* 1202 - Invalid class name.
* 1203 - General class read error.
* 1204 - Invalid class list.
* 1205 - Class in class list is unknown to the currently logged in user.
* 1206 - Class does not exist.
* 1207 - Insufficient permissions for class.
* <s>1208 - Missing required class list.</s>
* 1209 - Class already exists.
* 1210 - The class roster is malformed.
* <s>1211 - Unknown class role.</s>
* <s>1212 - Missing required class ID.</s>
* <s>1213 - Missing required class name.</s>
* <s>1214 - User doesn't belong to class.</s>
* <s>1215 - Invalid user class-role list.</s>

## User
* 1300 - Invalid username in request.
* 1301 - User in list does not exist.
* 1302 - Duplicate user in list.
* 1303 - Insufficient permissions to modify a user with the given role.
* 1304 - Duplicate entry in user-role list.
* 1305 - General password change failure.
* 1306 - General user manipulation error.
* <s>1307 - Invalid user-role list.</s>
* 1308 - User doesn't exist.
* <s>1309 - Invalid new username.</s>
* 1310 - Invalid 'enabled' value.
* 1311 - Invalid 'admin' value.
* 1312 - Invalid 'new account' value.
* 1313 - Invalid 'campaign creation privilege' value.
* 1314 - The requesting user is not an admin.
* 1315 - Username already exists service.
* 1316 - User creation failed.
* 1317 - User deletion failed.
* 1318 - Requester has insufficient permissions to modify users in list.
* 1319 - User update failed.
* 1320 - Invalid first name.
* 1321 - Invalid last name.
* 1322 - Invalid organization.
* 1323 - Invalid personal identifier.
* 1324 - Invalid email address.
* 1325 - Invalid user JSON data.
* 1326 - The user doesn't have user personal information and some user personal information is missing from this user update.
* <s>1327 - Invalid password.</s>
* <s>1328 - Invalid token.</s>

## Role
* 1400 - Invalid role in request.

## Document
* 1500 - General document manipulation error.
* <s>1501 - Invalid document URN.</s>
* 1502 - Invalid document name. There really are no limitations at the moment, so I was thinking that this could be a way to check for inappropriate language or file extensions.
* 1503 - Invalid document. This probably means nothing as we aren't going to validate documents, but in case we ever do here is the error code.
* 1504 - Invalid document privacy state.
* <s>1505 - Document with given URN already exists.</s>
* 1506 - Invalid campaign-role list for document.
* 1507 - Invalid class-role list for document.
* 1508 - Insufficient permissions to associate document with campaign.
* 1509 - Insufficient permissions to associate document with class.
* 1510 - Document doesn't exist.
* 1511 - Insufficient permissions to delete a document.
* 1512 - Insufficient permissions to read a document.
* 1513 - Invalid value for personal_documents.
* 1514 - Insufficient permissions to modify the document.
* 1515 - Document doesn't belong to entity.
* 1516 - Requester is granting more permissions for a document than they have.
* <s>1517 - Invalid document role.</s>
* <s>1518 - Missing class-role and campaign-role lists.</s>
* <s>1519 - Missing document ID.</s>
* <s>1520 - Invalid user-role list.</s>

## Data Structure Error
* 1600 - Malformed UUID.
* 1601 - Malformed URN-Role list.
* <s>1602 - Invalid boolean value.</s>
* <s>1603 - Invalid integer value.</s>

## Visualization Error
* 1700 - General Visualization Error
* 1701 - Width dimension is invalid.
* 1702 - Height dimension is invalid.
* 1703 - Missing a prompt ID.
* <s>1704 - Missing the username.</s>

## Duplicates
Duplicate submissions are not treated as errors and are simply logged.
