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

## System - 01xx
* 0100 - General server error.

## Authentication - 02xx
* 0200 - Authentication failed.
* 0201 - Account disabled.
* 0202 - New account. User must change password.

## Invalid Parameter That is Used Across Multiple Requests - 03xx ==
* 0300 - Invalid JSON data
* 0301 - Client too long
* 0302 - Invalid client
* 0303 - Invalid date
* 0304 - Invalid timestamp
* 0305 - Invalid time
* 0306 - Invalid timezone
* 0307 - Invalid location status
* 0308 - Invalid location

## Mobility - 05xx
* 0500 - Invalid subtype
* 0501 - Invalid mode
* 0502 - Invalid accelerometer data
* 0503 - Invalid speed

## Survey - 06xx 
* 0600 - Invalid responses
* 0601 - Invalid output format
* 0602 - Invalid pretty print value
* 0603 - Invalid survey ID
* 0604 - Invalid prompt ID
* 0605 - Invalid column ID
* 0606 - Invalid privacy state
* 0607 - Invalid sort order
* 0608 - Invalid suppress metadata value
* 0609 - Invalid return ID
* 0610 - Invalid collapse value
* 0611 - Invalid survey key value
* 0612 - Invalid survey function ID
* 0613 - Too many users in query
* 0614 - No users in query
* 0615 - Too many prompt IDs
* 0616 - Too many survey IDs
* 0617 - Insufficient permissions
* 0618 - Either a prompt id list or a survey id list must be present, but not both
* 0619 - Invalid survey launch context
* 0620 - Invalid survey launch context launch time
* 0621 - Malformed user_list
* 0622 - Malformed prompt_id_list
* 0623 - Malformed survey_id_list
* 0624 - Malformed column_list

## Campaign - 07xx
* 0700 - Invalid ID (i.e., invalid campaign URN)
* 0701 - Invalid name
* 0702 - Invalid XML
* 0703 - Invalid running state
* 0704 - Invalid privacy state
* 0705 - Invalid output format
* 0706 - Invalid role
* 0707 - Insufficient permissions
* 0708 - Cannot change campaign ID or name when updating XML
* 0709 - Invalid description
* 0710 - Campaign is out of date (a new campaign with the same URN and a newer (or different) timestamp is stored in the server db)

## Image - 08xx
* 0800 - Invalid ID
* 0801 - Invalid size
* 0802 - Insufficient permissions

## Class - 09xx 
* 0900 - Invalid ID
* 0901 - Invalid name
* 0902 - Invalid description
* 0903 - Invalid role
* 0904 - Invalid roster
* 0905 - Insufficient permissions

## User - 10xx
* 1000 - Invalid username
* 1001 - Invalid password
* 1002 - Invalid admin value
* 1003 - Invalid enabled value
* 1004 - Invalid new account value
* 1005 - Invalid campaign creation privilege value
* 1006 - Invalid first name value
* 1007 - Invalid last name value
* 1008 - Invalid organization value
* 1009 - Invalid personal ID value
* 1010 - Invalid email address
* 1011 - Invalid JSON data
* 1012 - Insufficient permissions
* 1013 - User not in campaign.

## Document - 11xx 
* 1100 - Invalid ID
* 1101 - Invalid name
* 1102 - Invalid contents
* 1103 - Invalid privacy state
* 1104 - Invalid description
* 1105 - Invalid role
* 1106 - Invalid personal documents value
* 1107 - Insufficient permissions
* 1108 - Missing campaign-role and class-role list

## Visualization - 12xx 
* 1200 - Invalid width
* 1201 - Invalid height
* 1202 - General error.

## Audit - 13xx 
* 1300 - Insufficient permissions
* 1301 - Invalid request type
* 1302 - Invalid URI
* 1303 - Invalid client value
* 1304 - Invalid device ID value
* 1305 - Invalid response type
* 1306 - Invalid error code

## Annotation - 14xx

* 1400 - Invalid time
* 1401 - Invalid timezone
* 1402 - Invalid annotation
