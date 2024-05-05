

<br><br>

- So we have list of notes and underneath a "new note" button, clicking on that button takes us to a new page `/notes/create` handled by `note-create.php`

- Its view (html) page contains a textarea for user input.

```html
<!-- Form in note-create.view.php -->
<form method="POST">
    <textarea name="body"></textarea>
    <button type="submit">Create Note</button>
</form>
```
## Handling Form Submission:
The form submission is checked using `$_SERVER['REQUEST_METHOD']`.
We use `$_POST` to access submitted data.

```php
// In note-create.php
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    // Handle the form submission
}
```

## Objective: Insert the new note into the database securely using prepared statements.

### Implementation:

```php
// Instantiate the Database class
$config = require('config.php');
$db = new Database($config['database']);

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $db->query('INSERT INTO notes(body, user_id) VALUES (:body, :user_id)', [
        'body' => $_POST['body'],
        'user_id' => 1  // Assuming user_id is 1 for simplicity
    ]);
}
```

## Handling User Content Safely
### Objective: Ensure that user-generated content does not lead to XSS attacks.

### Concerns:

> Users could submit `HTML` or `JavaScript` code that needs to be rendered as text, not `HTML`.

### Solutions:

- Sanitize output when displaying it using **htmlspecialchars**.

```php
// In notes.view.php, safely displaying user content
foreach ($notes as $note) {
    echo '<li><a href="/note?id=' . $note['id'] . '" class="text-blue-500 hover:underline">' .
         htmlspecialchars($note['body']) . '</a></li>';
}
```

## Data Validation
### Objective: Validate user input to prevent 

> empty submissions

&

> limit input size.

### Code Implementation:

> Check if the body is empty or too long before inserting it into the database.

```php
$errors = [];
if (empty($_POST['body'])) {
    $errors['body'] = 'A body is required.';
} elseif (strlen($_POST['body']) > 1000) {
    $errors['body'] = 'The body cannot be more than 1,000 characters.';
}

if (empty($errors)) {
    $db->query('INSERT INTO notes(body, user_id) VALUES (:body, :user_id)', [
        'body' => $_POST['body'],
        'user_id' => 1
    ]);
}
```
## Providing feedback to the user (Validation Message)

- Next Issue is we are not providing feedback to the user so user has no clue what the problem is..

```php
// note-create.view.php underneath textarea
<?php if(isset($errors['body'])): ?>
  <p class="text-red-500 text-xs mt-2"><?= $errors['body'] ?></p>
  <?php endif; ?>
```

## Retaining User Input

> Keep user input in the textarea after form submission to improve user experience.

### Code Snippet:

```php
<textarea>
<?= isset($_POST['body']) ? $_POST['body'] : '' ?>
</textarea>
```
> above can be rewritten using **coalescing operator**

- Without the null coalescing operator, we need to use `isset()` to check if the input exists to avoid undefined index notices.

```php
<textarea><?= $_POST['body'] ?? '' ?></textarea>
```
### Summary
This document outlined how to handle forms securely in PHP, interact with a database using prepared statements, validate user input, and ensure the safe rendering of user-generated content. These practices are critical for building secure and user-friendly web applications.
<br><br>
## Next Steps
**[Continue to Next Topic: Validator class](https://github.com/mehrankhanweb/php-journey/wiki/Validator-Class)**

