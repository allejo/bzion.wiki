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

#### getMembers

<code>
array getMembers($select)
</code>

Get the members on the team

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$select</td><td>string</td><td>A comma separated list of fields to get</td></tr></table>

#### getNumMembers

<code>
int getNumMembers()
</code>

Get the number of members on the team

#### getNumTotalMatches

<code>
int getNumTotalMatches()
</code>

Get the total number of matches this team has played

#### getElo

<code>
int getElo()
</code>

Get the current elo of the team

#### changeElo

<code>
 changeElo($adjust)
</code>

Increase or decrease the ELO of the team

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$adjust</td><td>int</td><td>The value to be added to the current ELO (negative to substract)</td></tr></table>

#### getName

<code>
string getName()
</code>

Get the name of the team

#### getActivity

<code>
[double](http://php.net/manual/en/class.double.php) getActivity()
</code>

Get the activity of the team

#### getURL

<code>
string getURL()
</code>

Get the URL that points to the team's page

#### getMatchesURL

<code>
string getMatchesURL()
</code>

Get the URL that points to the team's list of matches

#### getLeader

<code>
[Player](Player) getLeader()
</code>

Get the leader of the team

#### getCreationDate

<code>
string getCreationDate()
</code>

Get the creation date of the team

#### addMember

<code>
 addMember($bzid)
</code>

Adds a new member to the team

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$bzid</td><td>int</td><td>The bzid of the player to add to the team</td></tr></table>

#### removeMember

<code>
 removeMember($bzid)
</code>

Removes a member from the team

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$bzid</td><td>int</td><td>The bzid of the player to remove</td></tr></table>

#### getMatches

<code>
array getMatches()
</code>

Get the matches this team has participated in

#### getTeams

<code>
array getTeams()
</code>

Get all the teams in the database that are not disabled or deleted

#### getFromAlias

<code>
[Team](Team) getFromAlias($alias)
</code>

Gets a team object from the supplied alias

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$alias</td><td>string</td><td>The team's alias</td></tr></table>

