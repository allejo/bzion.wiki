===============

### Properties
----------



### Methods
----------

#### __construct

<code>
 __construct($id)
</code>

Construct a new message

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$id</td><td>int</td><td>The message's id</td></tr></table>

#### getSubject

<code>
 getSubject()
</code>



#### getLastActivity

<code>
 getLastActivity()
</code>



#### getURL

<code>
string getURL()
</code>

Get the URL that points to the group's page

#### getMembers

<code>
array getMembers($hideSelf)
</code>

Get a list containing the BZIDs of each member of the group

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$hideSelf</td><td>bool</td><td>Whether to hide the currently logged in player</td></tr></table>

#### createGroup

<code>
[Group](Group) createGroup($subject, $members)
</code>

Create a new message group

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$subject</td><td>string</td><td>The subject of the group</td></tr><tr><td>$members</td><td>array</td><td>A list of BZIDs representing the group's members</td></tr></table>

#### getGroups

<code>
array getGroups($bzid)
</code>

Get all the groups in the database a player belongs to that are not disabled or deleted

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$bzid</td><td>int</td><td>The bzid of the player whose groups are being retrieved</td></tr></table>

#### isMember

<code>
bool isMember($bzid)
</code>

Checks if a player belongs in the group

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$bzid</td><td>int</td><td>The ID of the player</td></tr></table>

