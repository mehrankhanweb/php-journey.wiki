<br><br>
# 🏁 Database Connection in PHP with PDO and Class-Based Structure 

## **Background** 

- As I explored PHP database interactions, I learned about connecting to MySQL databases using PHP Data Objects (PDO). PDO offers various methods for connection handling and prepared statements. <br><br>
- The goal was to create a custom class to encapsulate the database connection logic, allowing for clean and maintainable code. 

## 🚩 **Understanding PDO** 

- PDO or PHP Data Objects lets you to connect to various databases. Some common PDO features include: 

- **Connection Handling:** Using the PDO class to connect to a database. 

- **Prepared Statements:** Preparing SQL statements with PDOStatement for execution and safely binding parameters to avoid SQL injection. 

- **Fetch Modes:** Retrieving results as associative arrays, objects, or indexed arrays. 

## 🔹 Custom Database Class 

- I refactored my code to create a Database class that encapsulates database connection and query execution logic. This approach improves code reusability and encapsulation. 

## 🔹 Old Approach 

> Initially, I had a code snippet that created a PDO instance and executed a query to fetch all rows from the "notes" table: 

```php 
$dsn = "mysql:host=localhost;port=3306;dbname=myapp;user=root;password=;charset=utf8mb4"; 
$pdo = new PDO($dsn); 
$statement = $pdo->prepare("SELECT * FROM notes"); 
$statement->execute(); 
$posts = $statement->fetchAll(PDO::FETCH_ASSOC); 
foreach ($posts as $post) { 
    echo "<li>" . $post['body'] . "</li>"; 
} 
```

> While functional, this approach lacks structure and is prone to repetition. It does not promote clean code practices. 

## 🔸 New Approach 

- To address this, I encapsulated the database connection in a Database class with the following improvements: 

- Used the __construct method to initialize the connection. 

- Stored the PDO instance as a class property, allowing consistent access to the database connection. 

- Created a query method to execute SQL statements. 

- Here is the refactored code with the Database class: 

```php

class Database { 
    public $connection; 
 
    public function __construct($config) { 
        $dsn = "mysql:" . http_build_query($config, '', ';'); 
        $this->connection = new PDO($dsn, 'root', '', [ 
            PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC 
        ]); 
    } 
 
    public function query($query) { 
        $statement = $this->connection->prepare($query); 
        $statement->execute(); 
        return $statement; 
    } 
} 
```

## 🔸 Configuring the Database Connection 

- I extracted the database configuration into a separate file **(config.php)**. This allows for flexibility and easier changes when moving between environments (e.g., development and production). 

```php 
return [ 
    'host' => 'localhost', 
    'port' => 3306, 
    'dbname' => 'myapp', 
    'charset' => 'utf8mb4' 
]; 
```

- **Using $this in Classes** 

- The **$this** keyword is a special variable in PHP classes. It refers to the current instance of the class and allows you to access its properties and methods. In the Database class, **$this->connection** retrieves the PDO connection stored in the class property instead of assigning it to a variable <br><br>

🔸 Example: 

```php

class Person { 
    public $name; 
 
    function __construct($name) { 
        $this->name = $name; 
    } 
} 
 
$jack = new Person("Jack"); 
echo $jack->name; 
```

## 🔹 Further Improvements 

- To make the Database class more flexible, I: 

- Used class properties to store the PDO instance for consistent access. 

- Made the database connection dynamic, allowing configuration changes through the config file. 

- I returned $statement instead $statement->fetchAll(); So I can be in charge of choosing fetch or fetchAll, that allowed me flexibility in code usage.

## 💎 Next Steps 

In my ongoing learning journey, I plan to learn about: 

- SQL Injection Vulnerabilities

These notes summarize the refactoring process, understanding PDO features, and encapsulating the database connection within a custom class.

 