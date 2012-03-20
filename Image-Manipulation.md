<a name="top" />

* <a href="#imageRead">Image Read</a>

***
# <a name="imageRead">Image Read</a>
***

## What does it do?
Allows users to read image data.

## URI
    image/read

## Access Rules
<table>
<tr>
<th>Operation</th>
<th>Participant</th>
<th>Author</th>
<th>Analyst</th>
<th>Supervisor</th>
</tr>

<tr>
<td>Read Their Own Private or Shared Images</td>
<td>anytime</td>
<td>N/A</td>
<td>N/A</td>
<td>N/A</td>
</tr>

<tr>
<td>Read Someone Else's Shared Images</td>
<td>never</td>
<td>anytime</td>
<td>if the campaign is shared</td>
<td>anytime</td>
</tr>

<tr>
<td>Read Someone Else's Private Images</td>
<td>never</td>
<td>never</td>
<td>never</td>
<td>anytime</td>
</tr>

</table>

## Input Parameters

### Supports Token-Based Authentication ...

* (r) auth_token = A valid authentication token from user/auth_token. May also be set using the Set-Cookie header.

### ... or User-Password Authentication

* (r) user = A username of the user attempting to login
* (r) password = A password for the above user. 

### Additional Parameters

* (r) client = A short description of the software client performing the upload.
* (r) campaign_urn = The campaign URN of the campaign the image belongs to.
* (r) owner = A logged-in user may query the system for images that they are not the owner of.
* (r) id = The id of the image being requested.
* (o) size = Used for retrieving thumbnail versions of images. If present, the only allowed value for this parameter is <tt> small</tt>.

## Example POST
    POST /app/image/read HTTP/1.1
     Host: dev.ohmage.org
     Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/535.7 (KHTML, like Gecko) Chrome/16.0.912.77 Safari/535.7
     Content-Length: byte-length-of-content
     Content-Type: application/x-www-form-urlencoded
  
      auth_token=0ec4dac0-5293-11e1-a8e1-c82a142568c4
      &password=hashed_password
      &client=curl
      &owner=ohmage.josh
      &id=1c99b4cc-5293-11e1-a501-c82a142568c4
      &campaign_urn=urn:campaign:va:ptsd:beta

## cURL Example
    curl -v "http://localhost:8080/app/image/read?campaign_urn=urn:campaign:ucla:test&client=curl&user=josh.test&id=bea5a419-8a23-4f8a-a501-07b5dc863a69&auth_token=22283b32-f2af-442b-808e-17a830cca00c" > kitty.jpg

## Output Format

### Success 

The requested image is returned in the HTTP stream.

### Failure

See the [error page](https://github.com/cens/ohmageServer/wiki/Error-Codes) for a description of error codes and their associated descriptions.

<a href="#top">Back to Top</a> 