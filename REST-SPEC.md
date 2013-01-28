# Ohmage REST spec

This document is an early attempt to propose a spec for transitioning to a [REST](http://en.wikipedia.org/wiki/Representational_state_transfer) api in Ohmage 3.0.

## REST principles

Lots has been written about REST. Some principles that are relevant to our project.

### HTTP Methods

* **HTTP GET** is a _safe_ method, which means it should be used for calls not alter server state, typically _reading_ operations. The server should set an appropriate value for responses to GET request for the  `cache-control` response header, that specifies if this call can be cached, by who (proxy/browser), and for how long. Note that requests done by authenticated users should be cached in the browser, but not by any proxies or caching servers.

* **HTTP PUT** is idempotent, meaning that multiple identical requests should have the same effect as a single request. It is used for write operations, in which the requests exactly defines the new state of the server. It is somewhat analogous to a `SQL INSERT`. 

* **HTTP DELETE** is idempotent as well. It is used to remove a resource. Note that the idempotence implies that when removal of a resource is implemented with HTTP DELETE, the server should not throw an error if the resource is already removed (I think)

* **HTTP POST** is used for server calls that change server state. 

### HTTP Endpoints

### HTTP Status codes

### Cookies


## Ohmage Server API Spec

<table>
<tr>
<th>Operation</th>
<th>2.xx API</th>
<th>3.xx API</th>
</tr>
<tr>
<td>Test</td>
<td>test</td>
<td>test</td>
</tr>