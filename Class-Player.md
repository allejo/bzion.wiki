===============

### Properties
----------



### Methods
----------

#### __construct

<code>
 __construct($bzid)
</code>

Construct a new Player

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$bzid</td><td>int</td><td>The player's bzid</td></tr></table>

#### updateLastLogin

<code>
 updateLastLogin($when)
</code>

Updates this player's last login

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$when</td><td>string</td><td>The date of the last login</td></tr></table>

#### getUsername

<code>
string getUsername()
</code>

Get the player's username

#### getTeam

<code>
[Team](Team) getTeam()
</code>

Get the player's team

#### getJoinedDate

<code>
string getJoinedDate()
</code>

Get the joined date of the player

#### newPlayer

<code>
[Player](Player) newPlayer($bzid, $username, $team, $status, $access, $avatar, $description, $country, $timezone, $joined, $last_login)
</code>

Enter a new player to the database

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$bzid</td><td>int</td><td>The player's bzid</td></tr><tr><td>$username</td><td>string</td><td>The player's username</td></tr><tr><td>$team</td><td>int</td><td>The player's team</td></tr><tr><td>$status</td><td>int</td><td>The player's status</td></tr><tr><td>$access</td><td>int</td><td>The player's access level</td></tr><tr><td>$avatar</td><td>string</td><td>The player's profile avatar</td></tr><tr><td>$description</td><td>string</td><td>The player's profile description</td></tr><tr><td>$country</td><td>int</td><td>The player's country</td></tr><tr><td>$timezone</td><td>int</td><td>The player's timezone</td></tr><tr><td>$joined</td><td>[DateTime](http://php.net/manual/en/class.datetime.php)</td><td>The date the player joined</td></tr><tr><td>$last_login</td><td>[DateTime](http://php.net/manual/en/class.datetime.php)</td><td>The timestamp of the player's last login</td></tr></table>

#### playerExists

<code>
bool playerExists($bzid)
</code>

Determine if a player exists in the database

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$bzid</td><td>int</td><td>The player's bzid</td></tr></table>

#### getPlayers

<code>
array getPlayers()
</code>

Get all the players in the database that have an active status

#### getURL

<code>
string getURL()
</code>

Get a URL that points to the player's page

#### generateAlias

<code>
 generateAlias()
</code>



#### getFromAlias

<code>
[Player](Player) getFromAlias($alias)
</code>

Gets a player object from the supplied alias

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$alias</td><td>string</td><td>The player's alias</td></tr></table>

