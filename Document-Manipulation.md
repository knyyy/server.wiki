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
Allows users to upload documents (files) to the system.

## URI
    document/create

## Access Rules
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

***
# <a name="documentInformationRead">Document Information Read</a>
***

## What does it do?
Allows users to view information (metadata) about documents stored in the system. It may be that a user is both directly associated with a document and associated with the same document through a class or campaign. If so and personal_documents is set to false, this API will still return the document and your personal role with the document as well as the campaign's and/or class' role with the document.

## URI
    document/read

## Access Rules
TODO

## Input Parameters

* (r) auth_token = A valid authentication token retrieved from user/auth_token.
* (r) client = A short description of the client making the request.
* (r) personal_documents = One of "true" or "false". Whether or not the documents that are explicitly associated with the logged-in user should be returned.
* (o) campaign_urn_list = A comma-separated list of campaign identifiers to which the requesting user belongs. The documents associated with these campaigns will be returned.
* (o) class_urn_list = A comma-separated list of class identifiers to which the requesting user belongs. The documents associated with these classes will be returned.

## Example POST
    POST /app/document/read HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
  
      auth_token=abcfcd36-ab25-4494-8434-7798cb1d718e
      &personal_documents=false
      &class_urn_list=urn:class:ptsd:beta

## Output Format

### Success
    {
        "result" : "success",
        "data" : { 
            "<document ID>" : {
                "name" : "<document name>",
                "description" : "<document description or an empty string if there isn't one>",
                "privacy_state" : "<document privacy state>",
                "size" : <the document's size>,
                "last_modified" : "<YYYY-DD-MM hh:mm:ss format for the last time the document was modified>",
                "user_role" : "<the direct document role for the requesting user should one exist or an empty string if not>",
                "campaign_role" : {
                    "<campaign identiifer>" : "<the document role for this campaign>",
                    ...
                }
                "class_role" : {
                    "<class identifier>" : "<the document role for this class>",
                     ...
                }
            }
        }
    }

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>

***
# <a name="documentContentsRead">Document Contents Read</a>
***

## What does it do?
Allows users to retrieve the contents of documents stored in the system.

## URI
    document/contents/read

## Access Rules
TODO

## Input Parameters

* (r) auth_token = A valid authentication token retrieved from user/auth_token.
* (r) client = A short description of the client making the request.
* (r) document_id = An id of a document in the system.

## Example POST
    POST /app/document/contents/read HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
  
      auth_token=abcfcd36-ab25-4494-8434-7798cb1d718e
      &client=ptsdexplorer
      &document_id=the-document's-unique-identifier

## Output Format
   
### Success
The requested document is returned in the HTTP stream

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>
