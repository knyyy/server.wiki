<a name="top" />

* <a href="#mobilityUpload">Mobility Upload</a>
* <a href="#mobilityRead">Mobility Read</a>
* <a href="#mobilityReadChunked">Mobility Read - Chunked</a>

***
# <a name="mobilityUpload">Mobility Upload</a>
***

## What does it do?
Allows users to upload mobility (actigraphy) data to the system.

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

