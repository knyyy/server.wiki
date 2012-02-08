<a name="top" />

* <a href="#mobilityUpload">Mobility Upload</a>
* <a href="#mobilityRead">Mobility Read</a>
* <a href="#mobilityReadChunked">Mobility Read - Chunked</a>

***
# <a name="mobilityUpload">Mobility Upload</a>
***

## What does it do?
Allows users to upload mobility data to the system.

## URI
    mobility/upload

## Access Rules
TODO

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
TODO

## Input Parameters

### Supports Token-Based Authentication ...

* (r) auth_token = A valid authentication token from user/auth_token

### ... or User-Password Authentication

* (r) user = A username of the user attempting to login
* (r) password = A password for the above user. 

### Additional Parameters

* (r) client = A short description of the software client performing the upload.
* (r) date = An ISO8601-formatted date from which to retrieve mobility data points.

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

## Output Format
The output is "minified" JSON due to the possible high frequency of mobility data collection. The typical number of points is 1440 per day (once per minute).

The output contains the standard <tt>result</tt> element along with a JSON Array of JSON Objects with the following schema.

<table border="1" cellpadding="10" cellspacing="0">
<tr bgcolor="#99CCFF"><th>JSON Key</th><th>Usage/Description</th></tr>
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
<tr><td>data</td><td>A JSON object for housing sensor data. Will only be present if the data point contains sensor data.<br />
<table border="1">
<tr><td>mode</td><td>A string representing the mobility mode.</td></tr>
<tr><td>speed</td><td>A double representing the speed or a String with one of the values: NaN, +Infinity, -Infinity. Will not be present if no value for speed exists.</td></tr>
<tr><td>wifi_data</td><td>A JSON Object representing wi-fi scan data. See mobility/upload for a description of this object. Will not be present if no value for wifi_data exists.</td></tr>
<tr><td>accel_data</td><td>A JSON Array containing JSON Objects representing triaxial (x, y, z) data points. See mobility/upload for a description of this object. Will not be present if no accel_data exists for this data point.</td></tr>
</table>
</td></tr>
</table>

### Success
    {
       "result" : "success"
       "data" : [
           {
               "m":"still",
               "ts":"2012-02-07 18:07:44",
               "t":1328666862,
               "tz":"PT",
               "ls": "valid",
               "l":{
                   "la": 41.891,
                   "lo": -87.628,
                   "pr":"GPS",
                   "t":1328666862,
                   "tz":"PT"
                   "ac":30
               }
           },..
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
TODO

## Input Parameters

### Supports Token-Based Authentication ...

* (r) auth_token = A valid authentication token from user/auth_token

### ... or User-Password Authentication

* (r) user = A username of the user attempting to login
* (r) password = A password for the above user. 

### Additional Parameters

* (r) client = A short description of the software client performing the upload.
* (r) start_date = An ISO8601-formatted date indicating the start of a date range.
* (r) end_date = An ISO8601-formatted date indicating the end of a date range.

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

## Output Format
The output is "minified" JSON due to the possible high frequency of mobility data collection.

The output contains the standard <tt>result</tt> element along with a JSON Array of JSON Objects with the following schema.

<table border="1" cellpadding="10" cellspacing="0">
<tr bgcolor="#99CCFF"><th>JSON Key</th><th>Usage/Description</th></tr>
<tr><td>mc</td><td>A JSON Object defining mobility modes and their counts in the format <tt>{"still:1,"walk":2,"run":7}</tt>
TODO - need to verify the modes allowed in the object -- we used to have an INVALID mode indicating that for some portion of the chunk there was no data.
</td></tr>
<tr><td>d</td><td>An integer representing the chunk duration in milliseconds.</td></tr>
<tr><td>t</td><td>An integer representing the milliseconds since the UNIX epoch for the first point in the chunk.</td></tr>
<tr><td>tz</td><td>A string timezone ID for the timezone on the device when this data point was created.</td></tr>
<tr><td>ts</td><td>An ISO8601-formatted date-time string above the above time and timezone.</td></tr>
<tr><td>ls</td><td>A string describing location status of the first point in the chunk. Must be one of: unavailable, valid, inaccurate, stale. <u>If the status is unavailable, the location object below will not be present.</u></td></tr>
<tr><td>l</td><td>A JSON object for housing location data for the first point in the chunk.<br />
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
               "ts":"2012-02-07 18:07:44",
               "t":1328666862,
               "tz":"PT",
               "ls": "valid",
               "l":{
                   "la": 41.891,
                   "lo": -87.628,
                   "pr":"GPS",
                   "t":1328666862,
                   "tz":"PT"
                   "ac":30
               }
           },..
       ]
   } 

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>
