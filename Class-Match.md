===============

### Properties
----------



### Methods
----------

#### __construct

<code>
 __construct($id)
</code>

Construct a new Match

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$id</td><td>int</td><td>The match's ID</td></tr></table>

#### enterMatch

<code>
[Match](Match) enterMatch($a, $b, $a_points, $b_points, $duration, $timestamp)
</code>

Enter a new match to the database

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$a</td><td>int</td><td>Team A's ID</td></tr><tr><td>$b</td><td>int</td><td>Team B's ID</td></tr><tr><td>$a_points</td><td>int</td><td>Team A's match points</td></tr><tr><td>$b_points</td><td>int</td><td>Team B's match points</td></tr><tr><td>$duration</td><td>int</td><td>The match duration in minutes</td></tr><tr><td>$timestamp</td><td>string</td><td>When the match was played</td></tr></table>

#### calculateEloDiff

<code>
int calculateEloDiff($a_elo, $b_elo, $a_points, $b_points, $duration)
</code>

Calculate the ELO score difference

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$a_elo</td><td>int</td><td>Team A's current ELO score</td></tr><tr><td>$b_elo</td><td>int</td><td>Team B's current ELO score</td></tr><tr><td>$a_points</td><td>int</td><td>Team A's match points</td></tr><tr><td>$b_points</td><td>int</td><td>Team B's match points</td></tr><tr><td>$duration</td><td>int</td><td>The match duration in minutes</td></tr></table>

