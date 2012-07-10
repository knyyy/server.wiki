<a name="top" />

# <font color="red">Experimental</font>
This feature is still experimental. Its definition may change at any time, without notice, and the data collected by it may be deleted on the development machines at any time.

***

# Table of Contents
* <a href="#observerDefinition">Observer Definition</a>
* <a href="#observerCreation">Observer Creation API</a>
* <a href="#observerUpdate">Observer Update API</a>
* <a href="#streamUpload">Stream Upload API</a>
* <a href="#streamRead">Stream Read API</a>

***
# <a name="observerDefinition">Observer Definition</a>
***

## Observers
An observer is a set of streams that define sets of data collected. This is analogous to our campaigns, where a campaign defines an overall set of surveys for a user.

## Stream
A stream is a definition of a set of data to be collected. This is analogous to our surveys, where a survey defines a specific set of questions to ask a user.

## <a name="observerDefinitionXml">Definition</a>
Presently, all of our observers are defined in XML and the schema of each component is an <a href="http://avro.apache.org">Avro</a> <a href="http://avro.apache.org/docs/current/spec.html">definition</a>. The XML should have a root tag that is "observer" and is defined as follows:

<table>
  <tr><th>Key</th><th>Description</th></tr>
  <tr><td>id</td><td>A unique ID for the observer. This should follow the Java naming conventions with periods as dividers between parts of the name, e.g. "org.ohmage.my.probe". It must begin with an alphanumeric character and may contain any combination of alphanumeric characters including periods to use as a separator; however, two periods may not appear together. The maximum length is 255 characters.</td></tr>
  <tr><td>version</td><td>A number describing this observer's version. This value must be increased any time any part of the observer's definition is changed.</td></tr>
  <tr><td>name</td><td>A user-friendly name for this probe.</td></tr>
  <tr><td>description</td><td>A user-friendly description describing the overall purpose of this probe. Each stream will have its own description, which is the more applicable place to describe exactly what type of data is being collected.</td></tr>
  <tr><td>versionString</td><td>A user-friendly string representing the version of the probe.</td></tr>
  <tr><td>stream</td><td>Any number of these tags may exist as long as there is at least one. These are the individual streams of data being collected. They are defined as follows:
    <table>
      <tr><th>Key</th><th>Description</th></tr>
      <tr><td>id</td><td>An identifier for this stream that is unique to all other stream identifiers in this observer. This may be any alphanumeric characters and the underscore with a maximum length of 255 characters.</td></tr>
      <tr><td>version</td><td>A number describing the stream's version. This value must be increased any time any part of the stream's definition is changed.</td></tr>
      <tr><td>name</td><td>A user-friendly name for this stream.</td></tr>
      <tr><td>description</td><td>A user-friendly description describing the type of data collected by this stream.</td></tr>
      <tr><td>metadata</td><td>The types of meta-data to save. This tag, including all of its sub-components, is optional. If it is missing, meta-data will never be saved for any records, even when it is given. All of its sub-components need to only be present and not have any value associated with them. If they do have a value, it must be a boolean value indicating whether or not to save them. For example, if "<timestamp /> was present, then the timestamp would always be saved when given. If the tag were missing or was "<timestamp>false</timestamp>", then it would never be saved, even if it was given. The available tags are <tt>timestamp</tt> and <tt>location</tt>.</td></tr>
      <tr><td>schema</td><td>An Avro schema defining the data that is being collected. Every data point uploaded to this stream must conform to this schema. However, the schema is not strict; it is acceptable to add additional fields. For example, a schema may require an object that is some unique identifier for the record and some integer value. It is perfectly acceptable to upload records that also contain an additional double value as long as the identifier value and integer value are present.</td></tr>
    </table>
    </td>
  </tr>
</table>

## Example Definition
    <?xml version="1.0" encoding="UTF-8"?>
    <observer>
        <id>edu.ucla.cens.Mobility</id>
        <version>2012050700</version>
        
        <name>Mobility</name>
        <description>The Mobility probe collects the user's current movement type (still, walking, running, etc.), which we call "mode", and may also collect the phone's movements.</description>
        <versionString>3.0</versionString>
        
        <stream>
            <id>regular</id>
            <version>2012050700</version>
            
            <name>Mobility - Regular</name>
            <description>This records only the user's mode.</description>
            
            <metadata>
                <timestamp />
                <location />
            </metadata>
            
            <schema>
                {
                    "type":"record",
                    "namespace":"edu.ucla.cens.MobilityRegular",
                    "name":"regular",
                    "doc":"Only contains the user's mode.",
                    "fields":[
                        {
                            "name":"mode",
                            "doc":"The user's mode.",
                            "type":"string"
                        }
                    ]
                }
            </schema>
        </stream>
        
        <stream>
            <id>extended</id>
            <version>2012050700</version>
            
            <name>Mobility - Extended</name>
            <description>This records the user's mode as well as accelerometer, WiFi, and GPS data.</description>
            
            <metadata>
                <timestamp />
                <location />
            </metadata>
            
            <schema>
                {
                    "type":"record",
                    "namespace":"edu.ucla.cens.MobilityExtended",
                    "name":"extended",
                    "doc":"Only contains the user's mode.",
                    "fields":[
                        {
                            "name":"mode",
                            "doc":"The user's mode.",
                            "type":"string"
                        },
                        {
                            "name":"speed",
                            "doc":"The user's speed in the last minute.",
                            "type":"double"
                        },
                        {
                            "name":"accel_data",
                            "doc":"An array of the accelerometer readings over the last minute.",
                            "type":{
                                "type":"array",
                                "items":{
                                    "type":"record",
                                    "name":"accel_point",
                                    "doc":"A single accelerometer reading.",
                                    "fields":[
                                        {
                                            "name":"x",
                                            "doc":"The x-component of the accelerometer reading.",
                                            "type":"double"
                                        },
                                        {
                                            "name":"y",
                                            "doc":"The y-component of the accelerometer reading.",
                                            "type":"double"
                                        },
                                        {
                                            "name":"z",
                                            "doc":"The z-component of the accelerometer reading.",
                                            "type":"double"
                                        }
                                    ]
                                }
                            }
                        },
                        {
                            "name":"wifi_data",
                            "doc":"A WiFi reading from the last minute.",
                            "type":{
                                "type":"record",
                                "name":"wifi_point",
                                "doc":"A WiFi reading from the last minute.",
                                "fields":[
                                    {
                                        "name":"time",
                                        "doc":"The time this data was recorded.",
                                        "type":"long"
                                    },
                                    {
                                        "name":"timezone",
                                        "doc":"The time zone of the device when this data was recorded.",
                                        "type":"string"
                                    },
                                    {
                                        "name":"scan",
                                        "doc":"The scan of WiFi information.",
                                        "type":{
                                            "type":"array",
                                            "items":{
                                                "type":"record",
                                                "name":"access_point",
                                                "doc":"A single access point's information.",
                                                "fields":[
                                                    {
                                                        "name":"ssid",
                                                        "doc":"The access point's SSID.",
                                                        "type":"string"
                                                    },
                                                    {
                                                        "name":"strength",
                                                        "doc":"The strength of the signal from the access point.",
                                                        "type":"double"
                                                    }
                                                ]
                                            }
                                        }
                                    }
                                ]
                            }
                        }
                    ]
                }
            </schema>
        </stream>
    </observer>

***
# <a name="observerCreation">Observer Creation</a>
***

## What does it do?
Allows a user to create a new observer.

## URI
    observer/create

## Access Rules
Anyone is allowed to create observers.

## Input Parameters
### Authentication
* (r) user = The user's username.
* (r) password = The user's password.

OR

* (r) auth_token = The user's authentication token.

### Additional Parameters

* (r) client = A description of the client making the call.
* (r) observer_definition = The observer's definition as defined <a href="#observerDefinitionXml">above</a>.

## Example POST
    POST /app/observer/create HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
     
      auth_token=abcfcd36-ab25-4494-8434-7798cb1d718e
      &observer_definition=<XML Content>
    
## cURL Examples
    curl -v -F "auth_token=abcfcd36-ab25-4494-8434-7798cb1d718e" -F "observer_definition=@/myObserver.xml;type=text/xml" http://localhost:8080/app/observer/create 

## Output Format

### Success
    {
       "result" : "success"
    }

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>

***
# <a name="observerUpdate">Observer Update</a>
***

## What does it do?
Allows a user to update an existing observer.

The observer's ID cannot change and its version number must increase. Any streams that existed before may be removed, remain unchanged, or be updated as long as their version number increases. There is no concept of "renaming" a stream, so a stream with the same definition as a previous stream but with a different name is considered a completely different stream. Readers with this knowledge may correlate the data as needed. All previous versions of observers, streams, and their data will remain. For example, an observer with three streams, S1v1, S2v1, and S3v1, may be upgraded by removing S1, increasing the version of S2 to version 2, leaving S3 alone, and creating a new stream S4. The original observer will still exist as will the new observer; likewise, 5 streams will exist, S1v1, S2v1, S2v2, S3v1, and S4v1. S3v1 will belong to both versions of the observer.

The only parameter, other than authentication and the client, is the definition of the new observer. The observer ID will be used to find and compare it to the latest version of the observer.

## URI
    observer/update

## Access Rules
The creator of the observer is the only one that can update it.

## Input Parameters
### Authentication
* (r) user = The user's username.
* (r) password = The user's password.

OR

* (r) auth_token = The user's authentication token.

### Additional Parameters

* (r) client = A description of the client making the call.
* (r) observer_definition = The observer's definition as defined <a href="#observerDefinitionXml">above</a>.

## Example POST
    POST /app/observer/update HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
     
      auth_token=abcfcd36-ab25-4494-8434-7798cb1d718e
      &observer_definition=<XML Content>
    
## cURL Examples
    curl -v -F "auth_token=abcfcd36-ab25-4494-8434-7798cb1d718e" -F "observer_definition=@/myObserverV2.xml;type=text/xml" http://localhost:8080/app/observer/create 

## Output Format

### Success
    {
       "result" : "success"
    }

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>

***
# <a name="streamUpload">Stream Upload</a>
***

## What does it do?
Uploads a set of data points for a user. All of the points must belong to the same observer but may belong to any of the streams and any of those streams' versions associated with that observer. The idea is that a data point is first associated with an observer, to which all of the data points in a single upload must belong. Then, it is associated with a stream for any version of that observer. Then, it is associated with a specific version of that stream, which defines a specific schema.

## URI
    stream/upload

## Access Rules
Anyone is allowed to upload their own data to an existing observer.

## Input Parameters
### Authentication
* (r) user = The user's username.
* (r) password = The user's password.

OR

* (r) auth_token = The user's authentication token.

### Additional Parameters

* (r) client = A description of the client making the call.
* (r) observer_id = The unique identifier for this observer.
* (r) observer_version = The current version of this observer that is being used to generate this data. This is required as it is needed for the stream/read API. If a maintainer were to update an observer but not modify one of the existing streams, then, without this parameter, it would be impossible to facilitate stream/read's "observer_version" parameter which allows a caller to limit the data to only those points after the change.
* (r) data = The data to be uploaded. This have the format described <a href="#streamUploadDataFormat">below</a>.

## <a name="streamUploadDataFormat">Data Format</a>
The data must be a JSON array of JSON objects. Each object must follow this definition:
<table>
  <tr><th>Key</th><th>Description</th></tr>
  <tr><td>stream_id</td><td>The unique identifier for the stream to which this data applies.</td></tr>
  <tr><td>stream_version</td><td>The version of this stream to which this data applies.</td></tr>
  <tr><td>metadata</td><td>This should be a JSON object containing the metadata for this point. This field is optional, even if the definition states that records may contain metadata. The format of this object is:
    <table>
      <tr><th>Key</th><th>Description</th></tr>
      <tr><td>timestamp</td><td>The ISO8601-formatted date-time-timezone string. If this is not present, then the time and timezone fields will be used.</td></tr>
      <tr><td>time</td><td>The number of milliseconds since the Unix epoch at UTC. This will only be checked if "timestamp" was not present.</td></tr>
      <tr><td>timezone</td><td>The timezone of the device at the time of this recording as a string. This will only be checked if the "timestamp" was not present and the "time" was.</td></tr>
      <tr><td>location</td><td>This is the location definition as an object. Its definition is:
        <table>
          <tr><th>Key</th><th>Description</th></tr>
          <tr><td>time</td><td>The number of milliseconds since the Unix epoch at UTC.</td></tr>
          <tr><td>timezone</td><td>The timezone of the device at the time of this recording as a string.</td></tr>
          <tr><td>latitude</td><td>The latitude component.</td></tr>
          <tr><td>longitude</td><td>The longitude component.</td></tr>
          <tr><td>accuracy</td><td>The accuracy of the reading.</td></tr>
          <tr><td>provider</td><td>A string representing who provided this information.</td></tr>
        </table>
        </td>
      </tr>
    </table>
    </td>
  </tr>
  <tr><td>data</td><td>The data according which must match this stream's definition. Additional fields may be provided, but the defined fields must be present. The additional fields will be saved.</td></tr>
</table>

## Example POST
    POST /app/stream/upload HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
     
      auth_token=abcfcd36-ab25-4494-8434-7798cb1d718e
      &observer_id=org.ohmage.myObserver
      &observer_version=123456789
      &data=<The data>
    
## cURL Examples
    curl -v -F "auth_token=abcfcd36-ab25-4494-8434-7798cb1d718e" -F "observer_id=org.ohmage.myObserver" -F "observer_version=123456789" -F "data=@/my.data;type=text/xml" http://localhost:8080/app/stream/upload 

## Output Format

### Success
    {
       "result" : "success"
    }

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>

***
# <a name="streamRead">Stream Read</a>
***

## What does it do?
Reads the contents of a stream. For now, we only allow a single stream's data to be read at a time. The reason for this is that all of the parameters are specific to each stream read, so allowing multiple streams to be read simultaneously would require that the stream ID, stream version, and column list would need to be duplicated for each stream.

## URI
    stream/read

## Access Rules
Anyone is allowed to read their own data. For now, we don't have a way to allow users to read data about other users.

## Input Parameters
### Authentication
* (r) user = The user's username.
* (r) password = The user's password.

OR

* (r) auth_token = The user's authentication token.

### Additional Parameters

* (r) client = A description of the client making the call.
* (r) observer_id = The unique identifier for this observer.
* (o) observer_version = The version of the observer. Because a stream may not change between observer version changes, then querying a stream with a specific version and not providing this parameter would allow you to read across observer versions where the stream version didn't change.
* (r) stream_id = The unique identifier for the steam.
* (r) stream_version = The version of the stream.
* (o) start_date = Limits the results to only those after or on this date. This must be an ISO8601 date-time of the form "yyyy-MM-dd'T'HH:mm:ss.SSSZZ".
* (o) end_date = Limits the results to only those before or on this date. This must be an ISO8601 date-time of the form "yyyy-MM-dd'T'HH:mm:ss.SSSZZ".
* (o) column_list = Limits the results to only those whose columns are in this list. The format of the list is a comma-separated set of strings. Each string denotes the column to return based on the following schema, <tt>&lt;column&gt;:&lt;sub-column&gt;:&lt;sub-sub-column&gt;:...</tt>. For a record of the form <tt>{"a":"b","one":{"sub1":"first", "sub2":"second", "sub3":[{"sub-sub1":1, "sub-sub2":2}, {"sub-sub1":10, "sub-sub3":30}]}}</tt>, the column_list <tt>a, one:sub1, one:sub3:sub-sub2</tt> would return <tt>{"a":"b", "one":{"sub1":"first", "sub3":[{"sub-sub2":2}, {}]}}</tt>. The columns do not need to be defined in the schema, so additional data that was added may be queried, but records without that data will be empty but present, i.e. {}.
* (o) num_to_skip = The number of records to skip. If this is negative, it will be set to 0. It is valid to skip more records than exist, but the number of records returned will be 0.
* (o) num_to_return = The number of records to return. If this is negative or greater than the maximum, it will be reset to the maximum. The current maximum is 2000.

## Example POST
    POST /app/stream/read HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
     
      auth_token=abcfcd36-ab25-4494-8434-7798cb1d718e
      &observer_id=org.ohmage.myObserver
      &stream_id=myStream
      &stream_version=123456789
      &column_list=some_int,some_record:sub_item,some_array:sub_item:sub_sub_item
    
## cURL Examples
    curl -v -F "auth_token=abcfcd36-ab25-4494-8434-7798cb1d718e" -F "observer_id=org.ohmage.myObserver" -F "stream_id=myStream" -F "stream_version=123456789" -F "column_list=some_int,some_record:sub_item,some_array:sub_item:sub_sub_item" http://localhost:8080/app/stream/read 

## Output Format

### Success
    {
      "result" : "success"
      "metadata":{
        "count":<A number representing the number of results.>,
        "prev":"<The URL for the previous set of results.>",
        "next":"<The URL for the next set of results.>"
      },
      "data":[
        {
          "metadata":{ // If no metadata exists, this key will not exist.
            "timestamp":"<The ISO8601 timestamp.>" // If no timestamp exists, this key will not exist.
            "location":{ // If no location exists, this key will not exist.
              "latitude":12.345
              "longitude":67.890
              "accuracy":15
              "provider":"Magic"
            }
          },
          "data":{} // The data based on the given columns and the data collected for this point.
        },
        ...
      ]
    }

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>