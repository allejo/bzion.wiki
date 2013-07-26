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

#### __set

<code>
 __set($name, $value)
</code>

Overload __set to update instance variables and database

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$name</td><td>string</td><td>The variable's name</td></tr><tr><td>$value</td><td>mixed</td><td>The variable's new value</td></tr></table>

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

Checks if the last update is older than the update interval

#### serverIp

<code>
string serverIp()
</code>

Gets the server's ip address

