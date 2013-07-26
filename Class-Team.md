===============

### Properties
----------



### Methods
----------

#### __construct

<code>
 __construct($id)
</code>

Construct a new Team

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$id</td><td>int</td><td>The team's id</td></tr></table>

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

#### createTeam

<code>
[Team](Team) createTeam($name, $leader, $avatar, $description)
</code>

Create a new team

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$name</td><td>string</td><td>The name of the team</td></tr><tr><td>$leader</td><td>int</td><td>The BZID of the person creating the team, also the leader</td></tr><tr><td>$avatar</td><td>string</td><td>The URL to the team's avatar</td></tr><tr><td>$description</td><td>string</td><td>The team's description</td></tr></table>

#### members

<code>
array members()
</code>

Get the members on the team

#### generateAlias

<code>
string|[Null](http://php.net/manual/en/class.null.php) generateAlias($name)
</code>

Generate a URL-friendly unique alias for a team name

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$name</td><td>string</td><td>The original team name</td></tr></table>

