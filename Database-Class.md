### Usage
This class is used in order to interact with the database and should only use prepared statements for security measures.

### Functions
#####closeConnection()
> **Description**
>
> Will close the current connection to the database. _Note, this function is automatically called after the page has loaded._

#####getInsertId()
> **Description**
>
> Gets the last inserted ID
>
> **Returns**
>
> `Integer` Returns the unique row ID of the last row inserted.

#####isConnected()
> **Description**
>
> Checks if the connection to the database is still available
>
> **Returns**
>
> `Boolean` Returns true if the connection is still active

#####query($statement)
> **Description**
>
> Executes a SQL query
>
> **Parameters**
>
> `$statement` - The SQL statement that will be executed; only to be used when no parameters are passed. _While this function does allow you to concat a string, it is highly discouraged due to SQL injection attempts and it is advised to use a prepared statement_
>
> **Returns**
>
> `Array or False` - Returns the array of elements retrieved from the query, the column names will be the keys to this array. _Note, if the query was an insert, update, or delete, this will return false._

#####query($statement, $typedef, $params)
> **Description**
>
> Executes a SQL query
>
> **Parameters**
>
> `$statement` - The SQL statement that will be executed; only to be used when no parameters are passed. _While this function does allow you to concat a string, it is highly discouraged due to SQL injection attempts and it is advised to use a prepared statement_
>
> `$typedef` - The types of variables that will be passed through as parameters to the SQL server
>
> `$params` - The parameters that will be binded to the SQL query specified in `$query`
>
> **Returns**
>
> `Array or False` - Returns the array of elements retrieved from the query, the column names will be the keys to this array. _Note, if the query was an insert, update, or delete, this will return false._

### Example Code
```php
<?php
    $database = new Database(); //create a new database object

    $query = "SELECT * FROM players WHERE id = ? && status = ?"; //write the prepared statement where ? are placeholders
    $params = array("1", "active"); //all the parameters to be binded, in order
    $results = $database->query($query, "is", $params); //execute the prepared query
```