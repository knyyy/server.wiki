<a name="top" />

# <font color="red">Experimental</font>
This feature is still experimental. Its definition may change at any time, without notice, and the data collected by it may be deleted on the development machines at any time.

***

# Table of Contents
* <a href="#observerDefinition">Observer Definition</a>
* <a href="#observerCreation">Observer Creation</a>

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
  </tr>
</table>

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