===============

### Properties
----------



### Methods
----------

#### __construct

<code>
 __construct($id)
</code>

Construct a new Server

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$id</td><td>int</td><td>The server's id</td></tr></table>

#### addServer

<code>
[Mail](http://php.net/manual/en/class.mail.php) addServer($name, $address, $owner)
</code>

Add a new server

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$name</td><td>string</td><td>The name of the server</td></tr><tr><td>$address</td><td>string</td><td>The address of the server (e.g: server.com:5155)</td></tr><tr><td>$owner</td><td>int</td><td>The BZID of the server owner</td></tr></table>

#### forceUpdate

<code>
 forceUpdate()
</code>

Update the server with current bzfquery information

#### isOnline

<code>
bool isOnline()
</code>

Checks if the server is online (listed on the public list server)

#### hasPlayers

<code>
bool hasPlayers()
</code>

Checks if the server has players

#### numPlayers

<code>
int numPlayers()
</code>

Gets the number of players on the server

#### getPlayers

<code>
array getPlayers()
</code>

Gets the players on the server

#### staleInfo

<code>
bool staleInfo()
</code>

Checks if the last update is older than or equal to the update interval

#### getServerIp

<code>
string getServerIp()
</code>

Gets the server's ip address

#### getName

<code>
 getName()
</code>



#### getAddress

<code>
 getAddress()
</code>



#### getUpdated

<code>
 getUpdated()
</code>



#### lastUpdate

<code>
string lastUpdate()
</code>

Returns the amount of time passed since the server was
last updated in a human-readable form

#### getServers

<code>
array getServers()
</code>

Get all the servers in the database that have an active status

