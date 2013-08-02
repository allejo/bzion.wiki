===============

### Properties
----------



### Methods
----------

#### __construct

<code>
 __construct($id)
</code>

Construct a new Visit

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$id</td><td>int</td><td>The visit's id</td></tr></table>

#### enterVisit

<code>
[Visit](Visit) enterVisit($bzid, $ip, $host, $referer, $timestamp)
</code>

Enter a new visit into the database

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$bzid</td><td>int</td><td>The visitor's bzid</td></tr><tr><td>$ip</td><td>string</td><td>The visitor's ip address</td></tr><tr><td>$host</td><td>string</td><td>The visitor's host</td></tr><tr><td>$referer</td><td>string</td><td>The HTTP_REFERER of the visit</td></tr><tr><td>$timestamp</td><td>string</td><td>The timestamp of the visit</td></tr></table>

