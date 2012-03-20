<a name="top" />

* <a href="#mobilityUpload">Mobility Upload</a>
* <a href="#mobilityRead">Mobility Read</a>
* <a href="#mobilityReadChunked">Mobility Read - Chunked</a>
* <a href="#mobilityDatesRead">Mobility Dates Read</a>

***
# <a name="mobilityUpload">Mobility Upload</a>
***

## What does it do?
Allows users to upload mobility data to the system. Mobility data is not attached to a campaign or a class.

## URI
    mobility/upload

## Access Rules
Any authenticated ohmage user may upload mobility data.

## Input Parameters

* (r) user = A valid username.
* (r) password = The hashed password for the above user.
* (r) client = A short description of the software client performing the upload.
* (r) data = A JSON Array of mobility data points.

## Data Point JSON Syntax
Mobility data points come in two flavors: `mode_only` and `sensor_data`. The former contains only a mobility mode while the latter contains the mobility mode and the sensor data belonging to that mode.

## mode_only subtype

<table border="1" cellpadding="10" cellspacing="0">
<tr bgcolor="#99CCFF"><th>JSON Key</th><th>Usage/Description</th></tr>
<tr><td>time</td><td>The integer milliseconds since the UNIX epoch representing the time when this data point was created.</td></tr>
<tr><td>timezone</td><td>The timezone ID for the timezone on the device when this data point was created.</td></tr>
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
<tr><td>subtype</td><td>Must be mode_only.</td></tr>
<tr><td>mode</td><td>A string defining a mobility mode. Must be one of: still, walk, run, bike, drive</td></tr>
</table>

### JSON Example

    "data":[
        {
            "time":1328659200,
            "timezone":"PT",
            "subtype":"mode_only",
            "location_status":"accurate"
            "location": {
                "latitude":41.891,
                "longitude":-87.628,
                "accuracy":10,
                "provider":"GPS",
                "time":1328659369,
                "timezone":"PT"
            },
            "mode":"still"
        },
        ...
    ]

## sensor_data subtype

<table border="1" cellpadding="10" cellspacing="0">
<tr bgcolor="#99CCFF"><th>JSON Key</th><th>Usage/Description</th></tr>
<tr><td>time</td><td>The integer milliseconds since the UNIX epoch representing the time when this data point was created.</td></tr>
<tr><td>timezone</td><td>The timezone ID for the timezone on the device when this data point was created.</td></tr>
<tr><td>location_status</td><td>A string describing location status. Must be one of: unavailable, valid, inaccurate, stale. <u>If the status is unavailable, it is an error to send a location object.</u></td></tr>
<tr><td>location</td><td>A JSON object for housing location data.<br />
<table border="1">
<tr><td>latitude</td><td>A double representing latitude.</td></tr>
<tr><td>longitude</td><td>A double representing longitude.</td></tr>
<tr><td>provider</td><td>A non-empty string representing the location provider. (e.g., GPS or network).</td></tr>
<tr><td>accuracy</td><td>A float representing accuracy in meters from actual location.</td></tr>
<tr><td>time</td><td>An integer value representing the milliseconds since the UNIX epoch at which time this location value was collected.</td></tr>
<tr><td>timezone</td><td>The timezone ID for the timezone of the device when this location value was collected.</td></tr>
</table>
</td></tr>
<tr><td>subtype</td><td>Must be sensor_data.</td></tr>
<tr><td>mode</td><td>A string defining a mobility mode. Must be one of: still, walk, run, bike, drive.</td></tr>
<tr><td>speed</td><td>A double representing device speed.</td></tr>
<tr><td>accel_data</td><td>
A JSON Array of JSON Objects of the form <tt>[{"x":0.0,"y":0.0,"z":0.0}, ...]</tt>.
</td></tr>
<tr><td>wifi_data</td>
<td>A JSON object for housing wi-fi scan data.<br />
<table border="1">
<tr><td>time</td><td>An integer value representing the milliseconds since the UNIX epoch at which time this wifi data value  collected.</td></tr>
<tr><td>timezone</td><td>A string value defining the timezone in which the scan took place.</td></tr>
<tr><td>scan</td><td>A JSON Array of JSON Objects of the form <tt>[{"ssid":"ssid_name", "strength":0.0},...]</tt></td></tr>
</table></td></tr>
</table>

### JSON Example

    "data":[
        {
            "time":1328659200,
            "timezone":"PT",
            "subtype":"sensor_data",
            "location_status":"accurate"
            "location": {
                "latitude":41.891,
                "longitude":-87.628,
                "accuracy":10,
                "provider":"GPS",
                "time":1328659369,
                "timezone":"PT"
            },
            "mode":"still",
            "speed":0.0,
            "accel_data":[{"x":0.0,"y":0.0,"z":0.0},...],
            "wifi_data":{
                 "time":1328660189,
                 "timezone":"PT",
                 "scan":[{"ssid":"ssid_name", "strength":0.0},...]
            }
        },
        ...
    ]

## Example POST
    POST /app/mobility/upload HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
  
      user=username
      &password=hashed_password
      &client=curl
      &data=<A JSON Array of JSON Objects matching either the mode_only or sensor_data syntax.>

## cURL Examples
### Uncompressed
    curl --trace-ascii ~/curltrace.txt -d @/mobility_data_and_auth_params.txt http://localhost:8080/app/mobility/upload
### Compressed
    curl --trace-ascii ~/curltrace.txt -H "Content-Encoding: gzip" --data-binary @/mobility_data_and_auth_params.tgz http://localhost:8080/app/mobility/upload

## Output Format

### Success
    {
       "result" : "success"
    }

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>

***
# <a name="mobilityRead">Mobility Read</a>
***

## What does it do?
Allows users to read mobility data.

## URI
    mobility/read

## Access Rules
Mobility data is private to the user uploading the data. There is a configuration flag in ohmage that allows privileged class users to view other user's mobility data provided that the two users have a class in common and the requesting user is  privileged in the common class (or classes).

## Input Parameters

### Supports Token-Based Authentication ...

* (r) auth_token = A valid authentication token from user/auth_token. May also be set using the Set-Cookie header.

### ... or User-Password Authentication

* (r) user = A username of the user attempting to login
* (r) password = A password for the above user. 

### Additional Parameters

* (r) client = A short description of the software client performing the upload.
* (r) date = An ISO8601-formatted date from which to retrieve mobility data points.
* (o) username = The username of the user whose data is desired. This is only applicable if the requesting user is an admin or if the server allows it (the "mobility_enabled" flag from config/read) and the requesting user is privileged in any class to which the desired user belongs.
* (o) with_sensor_data = true/false Indicates whether or not to return the sensor data with the regular data. The default is false.

## Example POST
    POST /app/mobility/read HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
  
      user=username
      &password=hashed_password
      &client=curl
      &date=2012-02-29

## cURL Example
    curl -v -d "client=curl&start_date=2012-03-15&auth_token=abcfcd36-ab25-4494-8434-7798cb1d718e" https://dev.andwellness.org/app/mobility/read

## Output Format
The output is "minified" JSON due to the possible high frequency of mobility data collection. The typical number of points is 1440 per day (once per minute).

The output contains the standard <tt>result</tt> element along with a JSON Array of JSON Objects with the following schema.

Note: The mode may be "ERROR" meaning that any of the data in the sensor data fields may not be available. This is signified by having the key be missing from the JSON.

<table border="1" cellpadding="10" cellspacing="0">
<tr bgcolor="#99CCFF"><th>JSON Key</th><th>Usage/Description</th></tr>
<tr><td>id</td><td>The unique identifier for this mobility point.</td></tr>
<tr><td>m</td><td>A string defining the mobility mode for this point. Not present if the data point represents a point with sensor data.</td></tr>
<tr><td>t</td><td>An integer representing the milliseconds since the UNIX epoch when this data point was created.</td></tr>
<tr><td>tz</td><td>A string timezone ID for the timezone on the device when this data point was created.</td></tr>
<tr><td>ts</td><td>An ISO8601-formatted date-time string above the above time and timezone.</td></tr>
<tr><td>ls</td><td>A string describing location status. Must be one of: unavailable, valid, inaccurate, stale. <u>If the status is unavailable, the location object below will not be present.</u></td></tr>
<tr><td>l</td><td>A JSON object for housing location data.<br />
<table border="1">
<tr><td>la</td><td>A double representing latitude.</td></tr>
<tr><td>lo</td><td>A double representing longitude.</td></tr>
<tr><td>pr</td><td>A non-empty string representing the location provider. (e.g., GPS or network).</td></tr>
<tr><td>ac</td><td>A float representing accuracy in meters from actual location.</td></tr>
<tr><td>t</td><td>An integer value representing the milliseconds since the UNIX epoch at which time this location value was collected.</td></tr>
<tr><td>tz</td><td>The timezone ID for the timezone of the device when this location value was collected.</td></tr>
</table>
</td></tr>
<tr><td>st</td><td>The subtype which must be one of "mode_only" or "sensor_data". This will only appear if "with_sensor_data" is true.</td></tr>
<tr><td>data</td><td>This will only appear if "with_sensor_data" is true as a JSONObject with the following key-value pairs.<br />
<table border="1">
<tr><td>sp</td><td>The speed of the device when the recording was made as a double.</td></tr>
<tr><td>wd</td><td>The WiFi data collected when the recording was made as a JSONObject.<br />
<table border="1">
<tr><td>t</td><td>The time of this reading as a long value representing the milliseconds since the epoch.</td></tr>
<tr><td>tz</td><td>The timezone of the device at the time of this reading as a string.</td></tr>
<tr><td>sc</td><td>A JSONArray of JSONObjects where each JSONObject has the following format:<br />
<table border="1">
<tr><td>ss</td><td>The SSID of the wireless access point as a string.</td></tr>
<tr><td>st</td><td>The strength of the signal from the wireless access point as a double.</td></tr>
</table></td></tr>
</table></td></tr>
<tr><td>ad</td><td>A JSONArray of JSONObjects representing the accelerometer data where each JSONObject has the following format:<br />
<table border="1">
<tr><td>x</td><td>The "x" component of the accelerometer data as a double.</td></tr>
<tr><td>y</td><td>The "y" component of the accelerometer data as a double.</td></tr>
<tr><td>z</td><td>The "z" component of the accelerometer data as a double.</td></tr>
</table></td></tr>
</table></td></tr>
</table>

### Success
    {
       "result" : "success"
       "data" : [
           {
               "id":"81DB3AE9-16CB-4B63-B2F6-9E30404B7C65",
               "m":"still",
               "ts":"2012-02-07 18:07:44",
               "t":1328666862,
               "tz":"PT",
               "ls":"valid",
               "l":{
                   "la":41.891,
                   "lo":-87.628,
                   "pr":"GPS",
                   "t":1328666862,
                   "tz":"PT"
                   "ac":30
               },
               "st":"sensor_data",
               "data":{
                   "sp":83.4389,
                   "wd":{
                       "t":1328666321,
                       "tz":"America/Los_Angeles",
                       "sc":[
                           {
                               "ss":"72:3b:39:11:8a",
                               "st":-3.389289
                           },
                           ...
                       ]
                   },
                   "ad":[
                       {
                           "x":3982.3902,
                           "y":89.8928094,
                           "z":39.93092899
                       },
                       ...
                   ],
               }
           },
           ...
       ]
   } 


### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>

***
# <a name="mobilityReadChunked">Mobility Read Chunked</a>
***

## What does it do?
Allows users to read a "chunked" version of mobility data over a date range. Mobility data is aggregated into ten-point chunks where the count of the mobility modes is returned in each chunk.

## URI
    mobility/read/chunked

## Access Rules
See access rules for mobility/read above.

## Input Parameters

### Supports Token-Based Authentication ...

* (r) auth_token = A valid authentication token from user/auth_token. May also be set using the Set-Cookie header.

### ... or User-Password Authentication

* (r) user = A username of the user attempting to login
* (r) password = A password for the above user. 

### Additional Parameters

* (r) client = A short description of the software client performing the upload.
* (r) start_date = An ISO8601-formatted date indicating the start of a date range.
* (r) end_date = An ISO8601-formatted date indicating the end of a date range.
* (o) chunk_mins = The number of minutes per chunk. The default is 10.

## Example POST
    POST /app/mobility/read/chunked HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
  
      user=username
      &password=hashed_password
      &client=curl
      &start_date=2012-02-29
      &end_date=2012-03-15

## cURL Example
    curl -v -d "start_date=2012-03-15&end_date=2012-03-16&auth_token=abcfcd36-ab25-4494-8434-7798cb1d718e&client=curl" https://dev.andwellness.org/app/mobility/read/chunked

## Output Format
The output is "minified" JSON due to the possible high frequency of mobility data collection.

The output contains the standard <tt>result</tt> element along with a JSON Array of JSON Objects with the following schema.

<table border="1" cellpadding="10" cellspacing="0">
<tr bgcolor="#99CCFF"><th>JSON Key</th><th>Usage/Description</th></tr>
<tr><td>mc</td><td>A JSON Object defining mobility modes and their counts in the format <tt>{"still:1,"walk":2,"run":7}</tt>
TODO - need to verify the modes allowed in the object -- we used to have an INVALID mode indicating that for some portion of the chunk there was no data.
</td></tr>
<tr><td>d</td><td>An integer representing the chunk duration in milliseconds.</td></tr>
<tr><td>tz</td><td>A string timezone ID for the timezone on the device when this data point was created.</td></tr>
<tr><td>ts</td><td>An ISO8601-formatted date-time string representing the time at which the earliest point in this chunk was generated.</td></tr>
<tr><td>ls</td><td>A string describing location status of the first point in the chunk. Must be one of: unavailable, valid, inaccurate, stale. <u>If the status is unavailable, the location object below will not be present.</u></td></tr>
<tr><td>l</td><td>A JSON object for housing location data for the first point in the chunk. If the location status is "unavailable", this will not exist.<br />
<table border="1">
<tr><td>la</td><td>A double representing latitude.</td></tr>
<tr><td>lo</td><td>A double representing longitude.</td></tr>
<tr><td>pr</td><td>A non-empty string representing the location provider. (e.g., GPS or network).</td></tr>
<tr><td>ac</td><td>A float representing accuracy in meters from actual location.</td></tr>
<tr><td>t</td><td>An integer value representing the milliseconds since the UNIX epoch at which time this location value was collected.</td></tr>
<tr><td>tz</td><td>The timezone ID for the timezone of the device when this location value was collected.</td></tr>
</table>
</td></tr>
</table>

### Success
    {
       "result" : "success"
       "data" : [
           {
               "mc":{"still:1,"walk":2,"run":7},
               "d":600000,
               "ts":"2012-02-07 18:07:44",
               "tz":"PT",
               "ls":"valid",
               "l":{
                   "la":41.891,
                   "lo":-87.628,
                   "pr":"GPS",
                   "t":1328666862,
                   "tz":"PT",
                   "ac":30
               },
           },..
       ]
   } 

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>


***
# <a name="mobilityDatesRead">Mobility Dates Read</a>
***

## What does it do?
Allows users to read the dates on which they uploaded Mobility data.

## URI
    mobility/dates/read

## Access Rules
A user may read information about another user if the requesting user is an admin or if the server is configured to allow privileged users in a class to read other users' Mobility information (this flag can be obtained from config/read) and the requesting user is an admin in at least one class to which the user whose information is desired belongs.

## Input Parameters

### Supports Token-Based Authentication ...

* (r) auth_token = A valid authentication token from user/auth_token. May also be set using the Set-Cookie header.

### ... or User-Password Authentication

* (r) user = A username of the user attempting to login
* (r) password = A password for the above user. 

### Additional Parameters

* (r) client = A short description of the software client performing the upload.
* (o) start_date = An ISO8601-formatted date which limits the results to only those dates on or after this one.
* (o) end_date = An ISO8601-formatted date which limits the results to only those dates on or before this one.
* (o) username = The username of the user whose data is desired. This is only applicable if the requesting user is an admin or if the server allows it and the requesting user is privileged in any class to which the desired user belongs.

## Example POST
    POST /app/mobility/dates/read HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
     Set-Cookie: abcfcd36-ab25-4494-8434-7798cb1d718e
  
      user=username
      &client=curl
      &start_date=2012-02-29

## cURL Example
    curl -v -d "client=curl&start_date=2012-03-15&auth_token=abcfcd36-ab25-4494-8434-7798cb1d718e" https://dev.andwellness.org/app/mobility/dates/read

## Output Format
The output is a JSON object with two keys. One will always be "result", and its value will always be one of "success" or "failure". For success, the second key will be "data", and its value will be a JSON array of ISO8601-formatted dates.

### Success
    {
       "result" : "success"
       "data" : [
           "2012-02-29",
           "2012-03-03",
           ...
       ]
   } 


### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>