### Example Code
    $database = new Database(); //create a new database object
    
    $query = "SELECT * FROM players WHERE id = ? && status = ?"; //write the prepared statement where ? are placeholders
    $params = array("1", "active"); //all the parameters to be binded, in order
    $results = $database->query($query, "is", $params); //execute the prepared query