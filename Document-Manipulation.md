<a name="top" />

* <a href="#documentCreate">Document Create</a>
* <a href="#documentInformationRead">Document Information Read</a>
* <a href="#documentContentsRead">Document Contents Read</a>
* <a href="#documentUpdate">Document Update</a>
* <a href="#documentDelete">Document Delete</a>

***
# <a name="documentCreate">Document Create</a>
***

## What does it do?
Allows users with the appropriate permissions to upload documents (files) to the system.

## URI
    document/create

## Accessibility
TODO

## Input Parameters

* (r) auth_token = A valid authentication token retrieved from user/auth_token.
* (r) client = A short description of the client making the request.
* (r) document_name = The name of the document including the extension, e.g. Todo.rtf.
* (r) privacy_state = The initial privacy state of this document.
* (r) document = The contents of the document.
* (o) description = A description for the document.

Also, one or both of the following must be present. They are each a list of URN-"document role" combination where the URN and role are separated by a semicolon and each pair is separated by a comma, e.g. 
`first:entity:urn;reader,second:entity:urn;writer`.

* document_campaign_role_list = A list of campaigns each associated with a document role.
* document_class_role_list = A list of classes each associated with a document role.

## Example POST
    POST /app/document/create HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
  
      auth_token=133f5476-5122-11e1-82ed-e4ce8f075a7e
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
