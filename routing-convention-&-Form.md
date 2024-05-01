<br><br>

# Implementing and Understanding Forms and Routing in PHP
## Introduction
This page documents the steps involved in creating a "Create New Note", which will take user to a different page and have `form` to enter some text and on submitting it will be persisted in database, creating relevant router and learnt about common naming conventions known as  restful approach, learnt about form handling ,  attriubtes like `name`, `method` and `action` attributes, How to access data from form when submitted, when to know form is submitted, I also learnt about extraction of data from router and put routes in its own file.


I created a button for **new note**, It will guide users to a dedicated page via a form to input text, so that required a `controller`, registered that `controller` and created its html file. <br><br>
When user submits data, the text is persisted in a database. I learnt about RESTful conventions, emphasizing the clear organization by extracting route definitions into a separate file. <br><br>
I explored crucial form handling techniques, including the importance of the name, method, and action attributes in form tags, and detailed how to effectively retrieve and process form data upon submission. The distinctions between GET and POST requests were clarified, highlighting when and why each method should be used.

<br><br>
## Routing Conventions
I Explored RESTful routing principles and will be implementing these conventions by organising files later, I've structured URLs to map cleanly to controller files, ensuring each action (like creating a new note) is predictable and logically placed.<br><br>

Notice these three routes here<br><br>

```php
'/notes'=>'controllers/notes.php',
'/note'=>'controllers/note.php',
"/notes/create" => "controllers/note-create.php"
```
`/notes would be a page to view all of the notes → Show me list of notes`
<br><br>
`/note would be a page to → View a single note`<br><br>
> Why are we having /note When It makes more sense to have /notes/noteNo
Eventually Once You Learn about routes parameters or wildcards, You might see something like this like we did with prepared statements
<br><br>
`/notes/:note => 'controllers/note.php'`

And that would mean listen for notes/ and then some kind of identifiers or slug, `notes/1`

would show me the note with the id of **1**. `notes/4` would show note with an id of **4**.

> For Now We Keep It Simple and use `query string` because We Don't have Complex router, and we named it `/note`
>>Now You Know Why are We naming `/note` temporarily.
<br><br>
And Finally we have `/notes/create` which ofcourse would display a form to create a note.

<br><br>
## Updated Routing:
<br><br>
php
Copy code
// routes.php
return [
    '/notes/create' => 'controllers/note-create.php'
];
Save to grepper
Router Configuration
We extracted the routing logic into its own file to simplify the main router file, improving maintainability.<br><br>
<br><br>
Router.php Snippet:

php
Copy code
$routes = require('routes.php');
routetocontroller($uri, $routes);
Save to grepper
Form Handling and HTTP Methods
The Role of the name Attribute
The name attribute in form elements is critical as it determines the key in the data array ($_POST or $_GET) that PHP uses to access the submitted data.<br><br>

Using GET vs. POST for Forms
GET requests are idempotent and suitable for retrieving data without side effects. POST requests, on the other hand, are used for actions that modify server state (like creating a note) because they do not append data to the URL and are not idempotent.
<br><br>
Code Example:

html
Copy code
<form method="post">
    <textarea name="message"></textarea>
    <button type="submit">Submit</button>
</form>
Save to grepper
Detecting Form Submission
To identify when a form is submitted, we check the request method. This distinction is crucial for processing form data correctly without unintended effects.
<br><br>
Code Snippet:
<br><br>
php
Copy code
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    echo 'Form submitted';
}
Save to grepper
Accessing Form Data
The data from forms is accessed using superglobals. For POST methods, $_POST is used.<br><br>
<br><br>
Example:

php
Copy code
$message = $_POST['message'];
Save to grepper
Discussion on Form Action and Data Security
Form Action Attribute
The action attribute of a form determines where the form data is sent. Omitting it sends the data to the same URL, simplifying the routing but requiring careful handling to distinguish between different types of requests.
<br><br>
Security Implications
Understanding the security implications of GET vs. POST is essential, especially in protecting data integrity and privacy.<br><br>
<br><br>
Conclusion
Through this exercise, we've learned how to handle forms in a web application securely and effectively, using proper HTTP methods and following RESTful principles for route naming. This knowledge not only aids in building functional features but also ensures that the application adheres to best practices for web development.

