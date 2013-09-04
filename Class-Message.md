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

#### getContent

<code>
string getContent()
</code>

Get the content of the message

#### getAuthor

<code>
[Player](Player) getAuthor()
</code>

Gets the creator of the message

#### getCreationDate

<code>
string getCreationDate()
</code>

Gets a human-readable representation of the time when the message was sent

#### sendMessage

<code>
[Message](Message) sendMessage($to, $from, $message, $status)
</code>

Create a new message

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$to</td><td>int</td><td>The id of the group the message is sent to</td></tr><tr><td>$from</td><td>int</td><td>The BZID of the sender</td></tr><tr><td>$message</td><td>string</td><td>The body of the message</td></tr><tr><td>$status</td><td>string</td><td>The status of the message - can be 'sent', 'hidden', 'deleted' or 'reported'</td></tr></table>

#### getMessages

<code>
array getMessages($id)
</code>

Get all the messages in the database that are not disabled or deleted

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$id</td><td>int</td><td>The id of the group whose messages are being retrieved</td></tr></table>

