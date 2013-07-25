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

#### force_update

<code>
 force_update()
</code>

Update the server with current bzfquery information

#### is_online

<code>
bool is_online()
</code>

Checks if the server is online (listed on the public list server)

#### has_players

<code>
bool has_players()
</code>

Checks if the server has players

#### num_players

<code>
int num_players()
</code>

Gets the number of players on the server

#### get_players

<code>
array get_players()
</code>

Gets the players on the server

#### stale_info

<code>
bool stale_info()
</code>

Checks if the last update is older than the update interval

#### server_ip

<code>
string server_ip()
</code>

Gets the server's ip address

