<a name="top" />

* <a href="#mobilityUpload">Mobility Upload</a>
* <a href="#mobilityRead">Mobility Read</a>
* <a href="#mobilityReadCsv">Mobility Read CSV</a>
* <a href="#mobilityReadChunked">Mobility Read - Chunked</a>
* <a href="#mobilityReadAggregate">Mobility Read - Aggregate</a>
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
<tr><td>id</td><td>A UUID for this record</td></tr>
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
            "id":"eba1e960-8b0a-11e1-88a7-0050563cd332",
            "time":1328659200,
            "timezone":"PT",
            "subtype":"mode_only",
            "location_status":"valid"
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
<tr><td>mode</td><td>A string defining a mobility mode. Must be one of: still, walk, run, bike, drive.</td></tr>
<tr><td>subtype</td><td>Must be <tt>sensor_data</tt>.</td></tr>
<tr><td>data</td><td>This is the sensor data:
<table>
<tr><td>mode</td><td>The mode that was calculated based on this information.</td></tr>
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
</table></td></tr>
</table>

### JSON Example

    "data":[
        {
            "time":1328659200,
            "timezone":"PT",
            "subtype":"sensor_data",
            "location_status":"valid"
            "location": {
                "latitude":41.891,
                "longitude":-87.628,
                "accuracy":10,
                "provider":"GPS",
                "time":1328659369,
                "timezone":"PT"
            },
            "mode":"still",
            "data":{
                "mode":"still",
                "speed":0.0,
                "accel_data":[{"x":0.0,"y":0.0,"z":0.0},...],
                "wifi_data":{
                     "time":1328660189,
                     "timezone":"PT",
                     "scan":[{"ssid":"ssid_name", "strength":0.0},...]
                }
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
* (o) with_sensor_data = true/false Indicates whether or not to return the sensor data with the regular data. The default is false. Deprecated in favor of 'column_list'.
* (o) column_list = A comma-separated list of <a href="#mobilityReadColumns">columns</a>. If any column header is given, for example <tt>sensor:accel_data</tt>, and any of its sub-columns are given, for example <tt>accel:x</tt>, the result will be the greater of the columns. In this example, all accelerometer data columns would be returned because <tt>sensor:accel_data</tt> exists, and <tt>accel:x</tt> would be effectively ignored.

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
    curl -v -d "client=curl&date=2012-02-29&auth_token=abcfcd36-ab25-4494-8434-7798cb1d718e" https://dev.andwellness.org/app/mobility/read

## Output Format
### Success
The output is "minified" JSON due to the possible high frequency of mobility data collection. The typical number of points is 1440 per day (once per minute).

The output contains the standard <tt>result</tt> element along with a JSON Array of JSON Objects.

The following is an example output where the following keys were given, "mobility:id, mobility:mode, mobility:timestamp, mobility:time, mobility:timezone, location, mobility:sub_type, sensor_data, sensor_data:speed, classification:mode". Note that "sensor_data:speed" is overridden by "sensor_data".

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
               },
             "cd":{
               "m":"walking"
             }
           },
           ...
       ]
    } 

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>

***
# <a name="mobilityReadCsv">Mobility Read - CSV</a>
***

## What does it do?
Allows users to read mobility data and has it returned as a CSV file.

## URI
    mobility/read/csv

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
* (r) start_date = An ISO8601-formatted date from which to begin retrieving mobility data points.
* (r) end_date = An ISO8601-formatted date from which to stop retrieving mobility data points.
* (o) username = The username of the user whose data is desired. This is only applicable if the requesting user is an admin or if the server allows it (the "mobility_enabled" flag from config/read) and the requesting user is privileged in any class to which the desired user belongs.
* (o) column_list = A comma-separated list of <a href="#mobilityReadColumns">columns</a>. If any column header is given, for example <tt>sensor:accel_data</tt>, and any of its sub-columns are given, for example <tt>accel:x</tt>, this will return an error. Because the columns are returned in the same order that they are requested and because <tt>sensor:accel_data</tt> would be exploded into its concrete sub-columns, this would result in a duplicate <tt>accel:x</tt> column. Duplicate columns in this API are an error.

## Example POST
    POST /app/mobility/read/csv HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
  
      user=username
      &password=hashed_password
      &client=curl
      &start_date=2012-02-29
      &end_date=2012-03-02

## cURL Example
    curl -v -d "client=curl&start_date=2012-03-15&end_date=2012-03-20&auth_token=abcfcd36-ab25-4494-8434-7798cb1d718e" https://dev.andwellness.org/app/mobility/read/csv

## Output Format
### Success
The HTTP response will contain a CSV file where the first row is the column names separated by a comma and the subsequent rows, if any, are the actual data corresponding to their respective columns.

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>

## <a name="mobilityReadColumns">Columns</a>
<table>
  <tr>
    <td>Column Name</td>
    <td>JSON Key</td>
    <td>Data Returned</td>
  </tr>
  <tr>
    <td>mobility:id</td>
    <td>id</td>
    <td>A string representing this point's unique identifier.</td>
  </tr>
  <tr>
    <td>mobility:time</td>
    <td>t</td>
    <td>A long representing the number of milliseconds since the Unix epoch when this point was generated. This is in UTC.</td>
  </tr>
  <tr>
    <td>mobility:timestamp</td>
    <td>ts</td>
    <td>An ISO8601-formatted string representing when this point was generated based on the time zone. This is in the given timezone, see "mobility:timezone".</td>
  </tr>
  <tr>
    <td>mobility:timezone</td>
    <td>tz</td>
    <td>The time zone of the device when this point was generated.</td>
  </tr>
  <tr>
    <td>location</td>
    <td>l</td>
    <td>A JSON object representing the location information.
      <table>
        <tr>
          <td>location:status</td>
          <td>location_status</td>
          <td>The status of the location, one of "valid", "network", "inaccurate", "stale", "unavailable". This key-value pair will be placed in the parent's container rather than this JSON.</td>
        </tr>
        <tr>
          <td>location:time</td>
          <td>t</td>
          <td>A long representing the milliseconds since the Unix epoch when this location information was aggregated. This is in UTC.</td>
        </tr>
        <tr>
          <td>location:timezone</td>
          <td>tz</td>
          <td>A string representing the time zone of the device.</td>
        </tr>
        <tr>
          <td>location:latitude</td>
          <td>la</td>
          <td>A double representing the latitude of the device.</td>
        </tr>
        <tr>
          <td>location:longitude</td>
          <td>lo</td>
          <td>A double representing the longitude of the device.</td>
        </tr>
        <tr>
          <td>location:accuracy</td>
          <td>ac</td>
          <td>A double representing the accuracy of the reading.</td>
        </tr>
        <tr>
          <td>location:provider</td>
          <td>pr</td>
          <td>A string describing who generated this location reading.</td>
        </tr>
      </table></td>
  </tr>
  <tr>
    <td>mobility:mode</td>
    <td>m</td>
    <td>The mode of this point as generated by the user's device.</td>
  </tr>
  <tr>
    <td>mobility:subtype</td>
    <td>st</td>
    <td>The sub-type of this Mobility point. One of "mode_only" or "sensor_data".</td>
  </tr>
  <tr>
    <td>mobility:sensor_data</td>
    <td>data</td>
    <td>The sensor data representing this point if this point's sub-type is "sensor_data". If not, this will be omitted from the JSON.
      <table>
        <tr>
          <td>sensor:speed</td>
          <td>sp</td>
          <td>The speed of the device as reported by the GPS.</td>
        </tr>
        <tr>
          <td>sensor:accel_data</td>
          <td>ad</td>
          <td>The accelerometer data recorded just before this point was generated. The format is a JSON array of JSON objects, where each object contains a single (x, y, z) reading of the accelerometer, and the array represents all of the readings for this point.
            <table>
              <tr>
                <td>accel:x</td>
                <td>x</td>
                <td>A double representing the x component of the accelerometer reading.</td>
              </tr>
              <tr>
                <td>accel:y</td>
                <td>y</td>
                <td>A double representing the y component of the accelerometer reading.</td>
              </tr>
              <tr>
                <td>accel:z</td>
                <td>z</td>
                <td>A double representing the z component of the accelerometer reading.</td></tr></table></td></tr>
        <tr>
          <td>sensor:wifi_data</td>
          <td>wd</td>
          <td>The WiFi data recorded just before this point was generated. The format is a JSON object.
            <table>
              <tr>
                <td>wifi:time</td>
                <td>t</td>
                <td>A long representing the number of milliseconds since the Unix epoch when this information was aggregated. This is in UTC.</td>
              </tr>
              <tr>
                <td>wifi:timestamp</td>
                <td>ts</td>
                <td>An ISO8601-formatted string representing when this information was aggregated based on the "wifi:timezone".</td>
              </tr>
              <tr>
                <td>wifi:timezone</td>
                <td>tz</td>
                <td>The time zone of the device when this information was aggregated.</td>
              </tr>
              <tr>
                <td>wifi:scan</td>
                <td>sc</td>
                <td>The information aggregated from this scan. The format is a JSON array of JSON objects where each object is the SSID and strength of a WiFi access point and the array is the collection of all access points heard in this scan.
                  <table>
                    <tr>
                      <td>wifi:ssid</td>
                      <td>ss</td>
                      <td>The SSID of the access point.</td>
                    </tr>
                    <tr>
                      <td>wifi:strength</td>
                      <td>st</td>
                      <td>The strength of the signal from this access point.</td>
                    </tr>
                  </table></td>
              </tr>
            </table></td>
        </tr>
      </table></td>
  </tr>
  <tr>
    <td>mobility:classifier_data</td>
    <td>cd</td>
    <td>The classifier data generated for this point by the server if this point's sub-type is "sensor_data" and its more is not "error". If this mode is not a "sensor_data" sub-type or its mode is "error", it will be omitted from the JSON.
      <table>
        <tr>
          <td>classification:fft</td>
          <td>fft</td>
          <td>A JSON array of doubles representing the fast Fourier transform of this sensor data.</td>
        </tr>
        <tr>
          <td>classification:variance</td>
          <td>v</td>
          <td>The variance of the sensor data.</td>
        </tr>
        <tr>
          <td>classification:average</td>
          <td>a</td>
          <td>The average value of the sensor data.</td>
        </tr>
        <tr>
          <td>classification:mode</td>
          <td>m</td>
          <td>The mode calculated by server-side classifier.</td>
        </tr>
      </table></td>
  </tr>
</table>

* The mode may be "ERROR" meaning that any of the data in the sensor data fields may not be available and that the classification information will definitely be missing. Whenever any data is missing, its corresponding key will be omitted.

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
# <a name="mobilityReadAggregate">Mobility Read Aggregate</a>
***

## What does it do?
Allows users to read the Mobility data and have it aggregate the number of milliseconds per mode for a given duration over a date range. The user specifies a date range of Mobility data. Then, they specify a "chunk duration" in terms of days. Then, the data is "chunked" by starting at the start date, creating a chunk of the number of days, and then creating new chunks where the last chunk left off until it reaches the end date. This is in contrast to mobility/read/chunked, where a new chunk is based on the date and time of the first point in the chunk. For each chunk, it counts the number of milliseconds for each mode. If two points are separated by less than 6 minutes, the time between the points is all considered to be the same made as the latter of the two points. If a point doesn't have another point within 6 minutes before it, then the duration for that point is exactly one minute.

## URI
    mobility/aggregate/read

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
* (r) duration = The number of days per chunk.
* (o) username = A user's username on whom the data should be aggregated.

## Example POST
    POST /app/mobility/aggregate/read HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
  
      user=username
      &password=hashed_password
      &client=curl
      &start_date=2012-02-29
      &end_date=2012-03-15
      &duration=1

## cURL Example
    curl -v -d "start_date=2012-03-15&end_date=2012-03-16&duration=1&auth_token=abcfcd36-ab25-4494-8434-7798cb1d718e&client=curl" https://dev.andwellness.org/app/mobility/aggregate/read

## Output Format

The output contains the standard <tt>result</tt> element along with a JSON Array of JSON Objects with the following schema.

<table border="1" cellpadding="10" cellspacing="0">
<tr bgcolor="#99CCFF"><th>JSON Key</th><th>Description</th></tr>
<tr><td>timestamp</td><td>The timestamp of this chunk.</td></tr>
<tr><td>data</td><td>A JSON array of JSON objects where each object represents a mode and a duration.
<table bgcolor="#99CCFF">
<tr><th>JSON Key</th><th>Description</th></tr>
<tr><td>mode</td><td>This chunk's mode.</td></tr>
<tr><td>duration</td><td>The number of milliseconds the user was in this mode for this chunk.</td></tr>
</table>
</td></tr>
</table>

### Success
    {
       "result" : "success"
       "data" : [
           {
               "timestamp":"2012-02-07",
               "data":[
                   {
                       "mode":"walk",
                       "duration":2378946
                   },
                   ...
               ]
           },
           ...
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