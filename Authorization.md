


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
The code above does not verify whether the authenticated user owns the note they are attempting to access. This could lead to unauthorized information disclosure. <br><br>
---
## Proposed Solution
### Implementing Authorization:
To address this issue, we need to introduce authorization checks when fetching notes.<br><br>
One approach is to include the user ID in the query to ensure that only notes belonging to the authenticated user are fetched.<br><br>
While we're hardcoding the user ID for now, we'll implement proper authentication mechanisms later.<br><br>

## Revised Code
```php
// Assuming the authenticated user's ID is 1
$userId = 1; // This will later be replaced with a dynamic value after implementing authentication.

$note = $db->query("select * from notes where id = :id and user_id = :user", ['id' => $_GET['id'], 'user' => $userId])->fetch();

if (!$note) {
    // If no note is found, either the note doesn't exist, or it's not owned by the user
    abort(404);
}

// Optionally, check if the fetched note's user_id matches our assumed authenticated user's ID
if ($note['user_id'] != $userId) {
    abort(403); // Forbidden access
}
```
## Error Handling
![CleanShot 2024-04-30 at 21 22 56](https://github.com/mehrankhanweb/php-journey/assets/159005277/1b614412-bcdd-4687-883f-31991ceb7035)
<br><br>
When the $note variable is **false**, this indicates that the requested note either does not exist or the user does not have permission to access it. We handle this by calling the **abort()** function:

```php
function abort($code = 404) {
    http_response_code($code);
    require "views/{$code}.php";
    die();
}
```

## Improving Error Handling:
Consider differentiating between a **404** error (Note not found) and a **403** error (Access forbidden).<br><br>
Update the **abort()** function to handle different HTTP status codes and display corresponding error pages.<br><br>
## Finalizing the Implementation:
Apply these changes consistently across the application to ensure secure access to notes.<br><br>
Test the application thoroughly to verify that unauthorized access attempts are properly handled.<br><br>
By implementing these steps, we enhance the security of our application by enforcing proper authorization checks and preventing unauthorized access to sensitive resources.<br><br>