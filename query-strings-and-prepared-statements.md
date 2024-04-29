
![CleanShot 2024-04-29 at 23 45 03](https://github.com/mehrankhanweb/php-journey/assets/159005277/9e08b2be-6454-49f6-98df-96eab58ab853)


# 🏁 Handling Query Strings and Prepared Statements in PHP
## Overview
During this session, you learned to work with MySQL databases in PHP, handling query strings, prepared statements, and SQL injection prevention. Additionally, you built a basic system to fetch data from a database and display it on a webpage using dynamic query strings. Below are the key concepts and code snippets you worked with.<br><br>

## 🚩 Fetching Data Using Query Strings
Instead of hardcoding IDs, users can click on a specific note or post to view its details.
You learned that query strings allow you to send information as key-value pairs in the URL, typically following a ?. Example: http://localhost:3000/?id=2.<br><br>
You implemented a basic routing system with an associative array to manage different pages, using the $_GET superglobal to retrieve query string parameters.<br><br>
## 🚩 Displaying Data with Foreach Loop
Once data was fetched from the database, it was displayed on the webpage using a foreach loop. Here's an example of how you implemented it:<br><br>

```php
<?php foreach ($notes as $note): ?>
  <li><a href="/note?id=<?= $note['id'] ?>" class="text-blue-500 hover:underline"><?= $note['body'] ?></a></li>
<?php endforeach; ?>
```

## 🚩 Handling Foreign Keys and Constraints
You explored the importance of foreign keys for maintaining database integrity. When deleting a record with references in other tables, the ON DELETE hooks (like CASCADE or RESTRICT) ensure the proper handling of related data.<br><br>
Created a simple database structure with users and notes tables. notes has a foreign key constraint referencing users.
## 🚩 SQL Injection Risks and Prepared Statements
You discovered that inlining raw user inputs into SQL queries creates a risk of SQL injection. This is where prepared statements and bound parameters come in.<br><br>
Prepared statements separate SQL code from data, reducing the risk of SQL injection by treating user input as data, not executable code.
Here's how you refactored the query with prepared statements and bound parameters to avoid SQL injection:<br><br>

```php
$query = "SELECT * from notes WHERE id = :id";
$note = $db->query($query, ['id' => $_GET['id']])->fetch();
```
The use of :id as a parameter and passing it as an associative array is safer than inlining values into SQL queries.<br><br>

## 🏳 Database Connection Refactoring
You refactored the Database class to use a constructor for initializing the PDO connection and added a public property to hold the connection. This way, you don't need to create a new connection every time you run a query.<br><br>
Here's a snippet of the refactored Database class:<br><br>

```php
class Database {
  public $connection;
  public function __construct($config) {
    $dsn = "mysql:host={$config['host']};port={$config['port']};dbname={$config['dbname']};charset={$config['charset']}";
    $this->connection = new PDO($dsn, 'root', '', [
      PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC
    ]);
  }

  public function query($query, $params = []) {
    $statement = $this->connection->prepare($query);
    $statement->execute($params);
    return $statement;
  }
}
```
## 💎 Next Steps
- You can now use this approach to build a more robust application, considering SQL injection risks and implementing proper data fetching methods.
- Continue learning about authentication and authorization to secure user interactions.
