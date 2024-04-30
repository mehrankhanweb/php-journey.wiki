<br><br>
# Using Class Constants for HTTP Status Codes
In our code, we've used **magic numbers** to represent HTTP status codes such as **403** (_Forbidden_). While these numbers have specific meanings, they lack clarity and may become confusing over time. Let's improve our code by introducing constants for these status codes:
<br><br>
## Problem with Magic Numbers
Directly using magic numbers, like specific **user IDs** or **HTTP** status codes, in code can make the code less readable and harder to maintain. <br><br>For example, consider the code snippet below: <br><br>

```php
if ($note['user_id'] != 1) {
    abort(403);
}
```
Here, **1** and **403** are magic numbers. After some time, developers might forget what these numbers represent, making the code hard to understand and maintain. <br><br>

## **Solution**: Using Class Constants
A robust solution to manage magic numbers is through the use of **class constants**. Constants are immutable values defined in a class, which means once set, they cannot be changed. Using constants can make your code more readable and maintainable.
<br><br>
## Step 1: Define Constants in a Class
Create a class named Response and define constants for common HTTP status codes:<br><br>

```php
// Response.php
class Response {
    const NOT_FOUND = 404;
    const FORBIDDEN = 403;
}
```

## Step 2: Require Class in Your Application
Ensure the Response class is included in your application before its constants are needed:
<br><br>
```php
require 'Response.php';
// Ensure other dependencies are loaded after this
```

## Step 3: Use Constants in Your Code
Replace magic numbers with the corresponding constants:
<br><br>

```php
if (!$note) {
    abort(Response::NOT_FOUND);
}
if ($note['user_id'] != $currentUserId) {
    abort(Response::FORBIDDEN);
}
```

## Advantages of Using Class Constants
**Clarity**: Constants make the code more readable. Names like FORBIDDEN and NOT_FOUND clearly indicate the purpose of the value.<br><br>
**Maintainability**: Changes to constants need to be made in only one place. This is particularly useful if the same value is used across multiple files or parts of the application.<br><br>
**Immutability**: Once defined, the value of a constant cannot be changed inadvertently, preventing bugs related to value reassignment.<br><br>
## Conclusion
Using class constants in PHP is a best practice for managing magic numbers such as user IDs and HTTP status codes. This approach enhances the readability, maintainability, and reliability of your application by replacing obscure numbers with clearly named constants.