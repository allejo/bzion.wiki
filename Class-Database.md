===============

### Properties
----------



### Methods
----------

#### __construct

<code>
[Database](Database) __construct()
</code>

Create a new connection to the database

#### __destruct

<code>
 __destruct()
</code>

Destroy this connection to the database

#### getInstance

<code>
[Database](Database) getInstance()
</code>

Get an instance of the Database object

#### closeConnection

<code>
 closeConnection()
</code>

Close the current connection to the MySQL database

#### isConnected

<code>
bool isConnected()
</code>

Tests whether or not the connection to the database is still active

#### getInsertId

<code>
int getInsertId()
</code>

Get the unique row ID of the last row that was inserted

#### getType

<code>
string getType($value)
</code>

Get the type a $value

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$value</td><td>mixed</td><td>The value to test or an array of values</td></tr></table>

#### query

<code>
mixed query($query, $typeDef, $params)
</code>

Prepares and executes a MySQL prepared statement. <em>Second two parameters are optional when using this function to execute a query with no placeholders.</em>

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$query</td><td>string</td><td>The prepared SQL statement that will be executed</td></tr><tr><td>$typeDef</td><td>string</td><td>(Optional) The types of values that will be passed through the prepared statement. One letter per parameter</td></tr><tr><td>$params</td><td>mixed|array</td><td>(Optional) The array of values that will be binded to the prepared statement</td></tr></table>

#### writeToDebug

<code>
 writeToDebug()
</code>

Writes the specified string to the log file if logging is enabled

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td></td><td>[The](http://php.net/manual/en/class.the.php)</td><td>string that will be written</td></tr></table>

#### printDebug

<code>
 printDebug()
</code>

Outputs the specified string if debugging is enabled

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td></td><td>[The](http://php.net/manual/en/class.the.php)</td><td>string that will be shown</td></tr></table>

#### debug

<code>
 debug($error, $id)
</code>

Calls the two debug functions (debug to file & screen), feeding them
with fancy messages

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$error</td><td></td><td>The error string</td></tr><tr><td>$id</td><td></td><td>The error ID</td></tr></table>

