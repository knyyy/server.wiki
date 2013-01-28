# Ohmage REST spec

This document is an early attempt to propose a spec for transitioning to a [REST](http://en.wikipedia.org/wiki/Representational_state_transfer) api in Ohmage 3.0.

## REST principles

Lots has been written about REST. Some principles that are relevant to our project.

### HTTP Methods

* **HTTP GET** is a _safe_ method, which means it should be used for calls not alter server state, typically _reading_ operations. 

The server should set an appropriate value for responses to GET request for the  `cache-control` response header, that specifies if this call can be cached, by who (proxy/browser), and for how long. Note that requests done by authenticated users should be cached in the browser, but not by any proxies or caching servers.

**HTTP POST**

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