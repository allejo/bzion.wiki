===============

### Properties
----------



### Methods
----------

#### __construct

<code>
 __construct($id, $column)
</code>

Construct a new Controller

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$id</td><td>int</td><td>The ID of the object to look for</td></tr><tr><td>$column</td><td>string</td><td>The column to use to identify separate database entries</td></tr></table>

#### update

<code>
 update($name, $value, $type)
</code>

Update a database field

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$name</td><td>string</td><td>The name of the column</td></tr><tr><td>$value</td><td>mixed</td><td>The value to set the column to</td></tr><tr><td>$type</td><td>string</td><td>The type of the value, can be 's' (string), 'i' (integer), 'd' (double), 'b' (blob) or nothing to let the function guess it</td></tr></table>

#### delete

<code>
 delete()
</code>

Delete the object

#### wipe

<code>
 wipe()
</code>

Permanently delete the object from the database

#### getId

<code>
int getId()
</code>

Get an object's database ID

#### isValid

<code>
bool isValid()
</code>

See if an object is valid

#### invalid

<code>
[Controller](Controller) invalid()
</code>

Generate an invalid object

#### generateAlias

<code>
string|[Null](http://php.net/manual/en/class.null.php) generateAlias($name)
</code>

Generate a URL-friendly unique alias for an object name

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$name</td><td>string</td><td>The original object name</td></tr></table>

