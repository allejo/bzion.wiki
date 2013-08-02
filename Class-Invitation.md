===============

### Properties
----------



### Methods
----------

#### __construct

<code>
 __construct($id)
</code>

Construct a new invite

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$id</td><td>int</td><td>The invite's id</td></tr></table>

#### sendInvite

<code>
[Invitation](Invitation) sendInvite($to, $from, $teamid, $message)
</code>

Send an invitation to join a team

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$to</td><td>int</td><td>The BZID of the player who will receive the invitation</td></tr><tr><td>$from</td><td>int</td><td>The BZID of the player who sent it</td></tr><tr><td>$teamid</td><td>int</td><td>The team ID to which a player has been invited to</td></tr><tr><td>$message</td><td>string</td><td>(Optional) The message that will be displayed to the person receiving the invitation</td></tr></table>

