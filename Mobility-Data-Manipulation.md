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

### mode_only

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

#### JSON Example

    "data":[
        {
            "time":1328659200,
            "timezone":PT,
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

### sensor_data

    "data":[
        {
            "time" : <integer milliseconds since the UNIX epoch representing the time when this data point was created>,
            "timezone" : <a string timezone ID>,
            "subtype" : "mode_only",
            "location_status": <a string that must be one of: inaccurate, valid, accurate, stale>
            "location": {
                "latitude" : <a double representing the latitude at which this point was created>,
                "longitude" : <a double representing the longitude at which this point was created>,
                "accuracy" : <a double representing the accuracy of the latitude-longtiude in meters>,
                "provider" : <a string representing a location provider e.g., network or GPS>,
                "time" : <integer milliseconds since the UNIX epoch representing when this location was retrieved>,
                "timezone" : <a string timezone ID>
            },
            "mode":"still",
            "speed": <a double representing device speed>,
               "accel_data": <a JSON array of JSON objects containing triaxial points of the form: {"x":0.0,"y":0.0,"z":0.0}>,
               "wifi_data":{
                   "timestamp":"2009-11-03 10:18:13",
                   "scan":[{"ssid":"ssid_name", "strength":0.0},...]
               }
        },
        ...
    ]



## Example POST
    POST /app/document/create HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
  
      auth_token=133f5476-5122-11e1-82ed-e4ce8f075a7e
      &client=curl
      &document_name=Todo.rtf
      &privacy_state=shared
      &description=Some description
      &document_class_urn_list=urn:sys:andwellness;reader
      &document=This is the contents of the document

## Output Format

### Success
    {
       "result" : "success",
       "document_id" : <The document's identifier>
    }

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>

