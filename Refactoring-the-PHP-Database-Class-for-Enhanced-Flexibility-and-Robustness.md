<br><br><br><br>

# Planning Code Cleanup in note.php with Proposed fetchOrAbort() Method
## Current Code Challenges
The existing code in note.php involves manual checks to handle cases where no database records are found:

```php
$currentUserId = 1;

$note = $db->query("select * from notes where id=:id", ['id' => $_GET['id']])->fetch();

if (!$note) {
    abort(Response::NOT_FOUND);
}
```
This approach is repetitive and clutters the business logic with error handling, which could be streamlined. <br><br>
## Conceptualizing fetchOrAbort()
`fetchOrAbort()`, would encapsulate **both** fetching the data and handling the absence of data elegantly:<br><br>
## Limitations with PDO
However, implementing this functionality directly within the PHP standard library is not feasible as we don't control the internal implementation of the PDO class. PHP's PDO only provides basic methods such as fetch(), without built-in support for conditional aborting based on the fetch results.<br><br>
## Potential Custom Implementation
To overcome this limitation, a custom method can be added to our Database class that mimics this behavior:<br><br>

```php
public function fetchOrAbort() {
    $result = $this->statement->fetch();
    if (!$result) {
        abort(Response::NOT_FOUND);  // Custom error handling function
    }
    return $result;
}
```

## Implementation Details of Refactoring the Database Class
### Overview
The refactoring of the Database class was aimed at improving its architecture by **enabling method chaining** and enhancing its responsibility handling through encapsulation.<br><br> A significant part of this refactor was the introduction of the public **$statement** property.

## Introduction of Public $statement Property
The `$statement` property was introduced as a `public` property to hold the **PDOStatement object**.<br><br> This change was crucial for allowing more flexible interaction with the database through the Database class.<br><br>

```php

class Database {

public $connection;
public $statement;

public function query($query, $params=[]){

return $this;

}
```
## Why Make $statement Public?
**Direct Access:** <br><br>By making `$statement public`, other parts of the application can directly manipulate the PDOStatement. This allows for advanced database operations that are not encapsulated by the Database class methods.<br><br>
**Flexibility and Extensibility:** <br><br>Public access to $statement enables the class to extend its functionality without modifying its internal structure. Users of the class can implement custom fetch strategies, set fetch modes, or even perform more complex PDO operations directly.<br><br>
## Changes Required by Public $statement
Making `$statement public` required several adjustments to ensure that the Database class remains robust and easy to use:<br><br>

**Method Chaining:** <br><br>The query method was modified to return `$this` (the Database instance) instead of the `PDOStatement`. This alteration supports method chaining by allowing other methods like fetch or get to be called immediately after query.<br><br>
```php
public function query($query, $params=[]) {
    $this->statement = $this->connection->prepare($query);
    $this->statement->execute($params);
    return $this;
}
```
**Encapsulation of Fetch Operations:** <br><br>To maintain the usability of the Database class and to ensure that it handles not only the query execution but also the data fetching seamlessly, new methods such as fetch and fetchOrFail were introduced.<br><br>
**fetch:** <br><br>Executes a basic fetch operation.<br><br>
**fetchOrFail:**<br><br> Adds error handling directly after fetching, throwing an error if no data is returned.<br><br>
```php
public function fetch() {
    return $this->statement->fetch();
}

public function fetchOrFail() {
    $result = $this->fetch();
    if (!$result) {
        abort(Response::NOT_FOUND);  // Custom error handling function
    }
    return $result;
}
```
**Custom Error Handling:**<br><br> The fetchOrFail method enhances the error handling mechanism by integrating custom responses directly within the data retrieval process. This method ensures that if no data is fetched, the application will automatically handle the error by invoking a predefined abort function.<br><br>

## Understanding the Separation of query and fetch Methods in the Database Class
In the architecture of the Database class, it's crucial to understand the distinct roles of the **query** and **fetch** methods. This separation ensures that each method handles a specific part of database interaction, which not only simplifies the implementation but also enhances code maintainability and readability. <br><br>

## The query Method
The query method is responsible for preparing and executing a SQL statement. This involves taking a SQL query and parameters, preparing the SQL statement to safeguard against SQL injection, and executing the statement with the **provided parameters**.<br><br>

```php
public function query($query, $params=[]) {
    $this->statement = $this->connection->prepare($query);
    $this->statement->execute($params);
    return $this;
}
```
**Key Points:**<br><br>

**Preparation:**<br><br> The SQL statement is prepared from the query string, which helps in preventing SQL injection attacks.
Execution: The method executes the SQL statement with bound parameters, ensuring that values are appropriately handled for the database operation.<br><br>
**Return Value:**<br><br> Returns the instance of the Database class to allow for method chaining.<br><br>

## Returning `$this` from methods within a class (Method Chaining)

When a method in a PHP class returns $this, it is returning the current instance of the class itself. This allows for subsequent method calls on the same instance, which is a key concept in creating a fluent interface, commonly used in method chaining.<br><br>

**How It Works**<br><br>
When $this is returned from a method:<br><br>

The Object Instance: <br><br>The instance of the object (i.e., the object itself) is returned. This object carries all the properties and methods that have been defined in the class, maintaining its current state.<br><br>
State Preservation:<br><br> Any changes made to the object's properties within the method (from which $this is returned) are preserved. <br><br>This means that the object retains the state altered by the method.
### Example and Explanation

Consider a class designed to manipulate a value:

```php
class ValueManipulator {
    private $value;

    public function __construct($initialValue) {
        $this->value = $initialValue;
    }

    public function add($number) {
        $this->value += $number;
        return $this;  // Return the current instance with updated state
    }

    public function subtract($number) {
        $this->value -= $number;
        return $this;  // Return the current instance with updated state
    }

    public function getResult() {
        return $this->value;
    }
}

$manipulator = new ValueManipulator(10);
$result = $manipulator->add(5)->subtract(3)->getResult();
echo $result; // Outputs: 12
```

Here's what happens in this example:

**Instance Creation:** <br><br> An instance of ValueManipulator is created with an initial value of 10.<br><br>
Method Chaining with **$this**:
The add(5) method is called first. <br><br>It adds 5 to the initial value, updating $this->value to 15. <br><br>The method then returns $this, which is the same instance of ValueManipulator with the updated value.<br><br>
Immediately after, subtract(3) is called on the returned instance (still holding the value 15). <br><br>It subtracts 3, updating $this->value to 12, and returns $this again.<br><br>
Finally, getResult() is called on the last returned instance, which simply returns the current value, 12.<br><br>
**Final Output:** <br><br>The operations have sequentially updated the instance's state, and the final state is output as 12.


**The fetch Method**<br><br>
After a query has been executed, the fetch method is used to retrieve the results from the database. This method **does not need** the SQL query or parameters because it operates on the result set already prepared and stored in the $statement property.<br><br>

```php
public function fetch() {
    return $this->statement->fetch();
}
```
<br><br>**Key Points:**<br><br>

Simplicity: <br><br>fetch operates on the already executed statement, which means it only needs to handle the retrieval of data.
No Parameters Required: Since the SQL statement has already been executed, fetch does not require the query or parameters again. Its sole focus is on fetching the next row or set of rows from the result set.<br><br>
## Warning: Do Not Add Query Parameters to fetch
**Important:** <br><br>It is crucial not to add $query and $params parameters to the fetch method. This method should only retrieve results from an already executed statement and is not designed to handle query preparation or execution.<br><br> Adding such parameters could lead to confusion and errors in implementation, such as attempting to re-execute or improperly execute queries.<br><br>
## New Utility Functions
**Utility Functions:** <br><br>This term is often used to describe functions that provide generalized services and are not necessarily tied to a specific object or class in the system. They often perform utility tasks that are broadly applicable across different parts of an application.
<br><br>
To further abstract the authorization logic and make it reusable across the application, a new authorize function was introduced:

```php
function authorize($condition, $status = Response::FORBIDDEN) {
    if (!$condition) {
        abort($status);
    }
}
```
## Usage in Application
With the refactored Database class and new utility functions, the application code becomes cleaner and more intuitive. For example, in note.php:<br><br>

```php
$note = $db->query("select * from notes where id=:id", ['id' => $_GET['id']])->fetchOrFail();
authorize($note['user_id'] === $currentUserId);
```
<br><br>
## Benefits of Refactoring
**Reduced Code Duplication:** <br><br> Common functionalities like error handling and user checks are centralized.<br><br>
**Enhanced Readability and Maintainability:** <br><br> The code is easier to understand and maintain due to the descriptive method names and encapsulated behaviors.<br><br>
**Improved Error Handling:** <br><br> Custom error responses and checks are managed consistently across the application.<br><br>
## Conclusion
This refactor not only simplifies the application code but also enhances its robustness by introducing more structured error handling and authorization checks. Such practices are crucial for maintaining large-scale applications and ensuring that code remains clean and manageable.
<br><br>


# FAQs on Refactoring PHP Database Interaction and Authorization Handling

**Q1: What was the primary goal of `refactoring` the Database class in PHP?**<br><br>
A1: The primary goal was to enhance the flexibility and readability of database interactions by encapsulating common functionalities, such as fetching data and handling errors, within custom methods of the Database class.<br><br>
**Q1.2: Why was the $statement property declared as public in the Database class?**<br><br>
A: The $statement property was made public to allow direct access and manipulation of the PDOStatement object by other parts of the application. This design enhances flexibility, enabling advanced database operations and custom fetch strategies not provided directly by the Database class. It facilitates method chaining and simplifies debugging by providing immediate access to query execution details. However, this approach requires careful handling to maintain security and proper encapsulation.<br><br>
**Q2: How does the new Database class handle `query executions` differently from standard PDO usage?**<br><br>
A2: The refactored Database class now returns the instance of itself ($this) instead of a PDOStatement object when executing a query. This change allows for method chaining and better integration of custom methods like fetchOrFail().<br><br>

**Q3: What does the `fetch()` method in the new Database class do?**<br><br>
A3: The fetch() method in the refactored Database class calls fetch() on the PDOStatement object stored in the class's $statement property. This method is used to retrieve the next row from the result set.<br><br>

**Q4: What is the purpose of the `fetchOrFail()` method, and how does it work?**<br><br>
A4: The **fetchOrFail()** method is designed to fetch a single record and automatically handle the case where no record is found. It fetches data using the fetch() method; if no data is found (i.e., fetch() returns false), it calls an abort() function with Response::NOT_FOUND to handle the error gracefully.<br><br>

**Q5: Describe the authorize function introduced in the refactor. What parameters does it take, and how is it used?**<br><br>
A5: The **authorize function** is a utility function used to handle user authorization checks. It takes two parameters: a condition (usually a boolean expression) and an optional HTTP status code, which defaults to `Response::FORBIDDEN`. If the condition evaluates to `false`, the function calls abort() with the provided status code, effectively halting the script execution and providing an appropriate response.<br><br>

**Q6: How does the refactored code improve error handling and authorization checks in the application?**<br><br>
A6: The refactored code centralizes error handling and authorization checks, reducing code duplication and improving maintainability. By using methods like `fetchOrFail()` and utility functions like `authorize`, the application ensures that errors and access control are managed consistently and clearly across different parts of the codebase.<br><br>

**Q7: What are the benefits of returning $this from the `query()` method in the `Database class`?**<br><br>
A7: Returning $this from the query() method allows for method chaining, where multiple methods can be called in sequence directly. This leads to cleaner, more readable code and makes it easier to integrate custom database handling methods without breaking the flow of database interaction commands.<br><br>

**Q8: How can the introduction of the `get()` method in the Database class be beneficial?**<br><br>
A8: The get() method simplifies fetching all rows from the executed statement. It abstracts the `fetchAll()` method of the PDOStatement, making the code cleaner and aligning with the encapsulation goal of the class refactor.<br><br>

**Q9: Why might you choose to override the default `HTTP` status code in the authorize function?**<br><br>
A9: Overriding the default HTTP status code allows the application to provide more specific feedback under different circumstances. For example, in cases where revealing the existence of a resource could lead to security concerns, a different status code might be used to obscure that information.<br><br>

**Q10: What are the key considerations when implementing the `abort()` function in this context?**<br><br>
A10: The abort() function should handle different types of HTTP responses appropriately. It needs to set the correct HTTP status code, optionally render an error page or message, and ensure that no further processing occurs by terminating the script execution cleanly.<br><br>

---



# Key Code Snippets from Database Refactor Session

1. Refactored Database Class - Basic Structure

```php
class Database {
    public $connection;
    public $statement;

    public function __construct($config, $username='root', $password="") {
        $dsn = "mysql:" . http_build_query($config, "", ';');
        $this->connection = new PDO($dsn, $username, $password, [PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC]);
    }

    public function query($query, $params=[]) {
        $this->statement = $this->connection->prepare($query);
        $this->statement->execute($params);
        return $this;
    }

    public function fetch() {
        return $this->statement->fetch();
    }

    public function fetchOrFail() {
        $result = $this->fetch();
        if (!$result) {
            abort(Response::NOT_FOUND);
        }
        return $result;
    }

    public function get() {
        return $this->statement->fetchAll();
    }
}
```
2. Utility Function - authorize

```php
function authorize($condition, $status = Response::FORBIDDEN) {
    if (!$condition) {
        abort($status);
    }
}
```

3. Usage of authorize in note.php

```php
// Fetching a note and handling errors or unauthorized access
$note = $db->query("select * from notes where id=:id", ['id' => $_GET['id']])->fetchOrFail();
authorize($note['user_id'] === $currentUserId);
```

4. Integration of fetchOrFail

```php
// Inside the Database class
public function fetchOrFail() {
    $result = $this->fetch();
    if (!$result) {
        abort(Response::NOT_FOUND);  // Handle the case where no data is returned
    }
    return $result;
}
```
5. Calling authorize with Custom Status Code

```php
// In an application context where different handling is needed
authorize($user->isActive, Response::UNAUTHORIZED);  // Example of using a different status code
```

## Next Steps
**[Create new note & naming convention & form data handling](https://github.com/mehrankhanweb/php-journey/wiki/Create-new-note-&-restful-routing-convention-&-form-data-handling)**
