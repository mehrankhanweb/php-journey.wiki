
<br><br>

## Understanding Authentication vs Authorization:
**Authentication:** Verifying the identity of a user, typically through credentials like username and password. <br><br>
**Authorization:** Determining whether a user has the right permissions to access certain resources or perform specific actions.<br><br>
## Identifying the Problem:
![CleanShot 2024-04-30 at 19 35 07](https://github.com/mehrankhanweb/php-journey/assets/159005277/9fd1f7b3-0e05-445d-9ebb-6ec893befa48)
<br>Currently, our system allows any user to access notes by simply changing the note ID in the URL.<br><br>
This poses a significant security risk, as users may access notes that don't belong to them.<br><br>
## Existing Code
Here's the current implementation in our note.php controller:<br><br>

```php
$note = $db->query("select * from notes where id = :id", ['id' => $_GET['id']])->fetch();
```
## Issue Identification
The code above does not verify whether the authenticated user owns the note they are attempting to access. _This could lead to unauthorized information disclosure._ <br><br>
## Proposed Solution
### Implementing Authorization:
To address this issue, we need to introduce **authorization checks** when fetching notes.<br><br>
One approach is to include the **user_id** in the query to ensure that only notes belonging to the authenticated user are fetched.<br><br>
While we're _hardcoding_ the user_id for now, we'll implement proper authentication mechanisms later.<br><br>

## Revised Code
### We can simply update the query.
```php
// Assuming the authenticated user's ID is 1

$note = $db->query("select * from notes where id = :id and user_id = :user", ['id' => $_GET['id'], 'user' => 1])->fetch();
```

## Error Handling
If you attempt to access id which you are not authorized will lead to **warnings**. This often occurs in scenarios where a database query _fails_ to find any matching records and returns **false**
<br><br>

![CleanShot 2024-04-30 at 21 22 56](https://github.com/mehrankhanweb/php-journey/assets/159005277/1b614412-bcdd-4687-883f-31991ceb7035)

<br><br>

## Error Handling Function:
Define an abort() function to manage different error states, such as 404 (Not Found) or 403 (Forbidden), effectively centralizing error management.<br><br>
```php
function abort($code = 404) {
    http_response_code($code);
    require "views/{$code}.php";
    exit;
}
```
<br><br>
- Use this function to handle different types of errors appropriately:
- **404** for not found errors when a query returns false.
- **403** for access violations when a user is unauthorized. <br><br>

<br><br>

```php
$note = $db->query("select * from notes where id = :id ", ['id' => $_GET['id'])->fetch();

// If no note is found, either the note doesn't exist, or it's not owned by the user, so there would be two conditions.

if (!$note) {
    abort(404);
}

//check if the fetched note's user_id matches our assumed authenticated user's ID
if ($note['user_id'] != 1) {
    abort(403); // Forbidden access
}
```
<br>
<br>

![CleanShot 2024-04-30 at 23 43 25](https://github.com/mehrankhanweb/php-journey/assets/159005277/05f68524-3943-422a-87d6-6ab773a90a1d)

## Finalizing the Implementation:
Apply these changes consistently across the application to ensure secure access to notes.<br><br>
Test the application thoroughly to verify that unauthorized access attempts are properly handled.<br><br>
By implementing these steps, we enhance the security of our application by enforcing proper authorization checks and preventing unauthorized access to sensitive resources.<br><br>