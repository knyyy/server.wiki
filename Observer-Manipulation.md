<a name="top" />

* <a href="#observerCreation">Observer Creation</a>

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

* (r) user = The user's username.
* (r) password = The user's password.
OR
* (r) auth_token = The user's authentication token.

AND 

* (r) observer_definition = The observer's definition as defined below.

## Observer Definition
Definitions are written in XML. The root of the XML should be a single "observer" tag, which should follow this schema:
<table>
  <tr><th>Key</th><th>Description of Value</th></tr>
  <tr><td>id</td><td></td></tr>
</table>

## Example POST
    
## cURL Examples

## Output Format

### Success
    {
       "result" : "success"
    }

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a>
