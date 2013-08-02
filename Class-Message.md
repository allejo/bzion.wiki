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

#### sendMessage

<code>
[Message](Message) sendMessage($to, $from, $subject, $message, $status)
</code>

Create a new message

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$to</td><td>int</td><td>The BZID of the receiver</td></tr><tr><td>$from</td><td>int</td><td>The BZID of the sender</td></tr><tr><td>$subject</td><td>string</td><td>The subject of the message</td></tr><tr><td>$message</td><td>string</td><td>The body of the message</td></tr><tr><td>$status</td><td>string</td><td>The status of the message - can be 'sent', 'hidden', 'deleted' or 'reported'</td></tr></table>

