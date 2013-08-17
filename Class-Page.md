===============

### Properties
----------



### Methods
----------

#### __construct

<code>
 __construct($id)
</code>

Construct a new Page

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$id</td><td>int</td><td>The page's id</td></tr></table>

#### getName

<code>
 getName()
</code>



#### getContent

<code>
 getContent()
</code>



#### getCreated

<code>
 getCreated()
</code>



#### getUpdated

<code>
 getUpdated()
</code>



#### getAuthor

<code>
 getAuthor()
</code>



#### getStatus

<code>
 getStatus()
</code>



#### getURL

<code>
string getURL()
</code>

Get the URL that points to the page

#### getPages

<code>
 getPages()
</code>



#### getFromAlias

<code>
[Page](Page) getFromAlias($alias)
</code>

Gets a page object from the supplied alias

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$alias</td><td>string</td><td>The page's alias</td></tr></table>

#### generateAlias

<code>
string|[Null](http://php.net/manual/en/class.null.php) generateAlias($name)
</code>

Generate a URL-friendly unique alias for a page name

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$name</td><td>string</td><td>The original page name</td></tr></table>

