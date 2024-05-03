<br><br>

# Implementing and Understanding Forms and Routing in PHP
## Introduction
I created a button for **new note**, It will guide users to a dedicated page via a form to input text, so that required a `controller`, registered that `controller` and created its html file. <br><br>
When user submits data, the text is persisted in a database. I learnt about RESTful conventions, emphasizing the clear organization by extracting route definitions into a separate file. <br><br>
I explored crucial form handling techniques, including the importance of the name, method, and action attributes in form tags, and detailed how to effectively retrieve and process form data upon submission. The distinctions between GET and POST requests were clarified, highlighting when and why each method should be used.

## Routing Conventions
I Explored RESTful routing principles and will be implementing these conventions by organising files later, I've structured URLs to map cleanly to controller files, ensuring each action (like creating a new note) is predictable and logically placed.<br><br>

### Notice these three routes here and notice naming convention

```php
'/notes'=>'controllers/notes.php',
'/note'=>'controllers/note.php',
"/notes/create" => "controllers/note-create.php"
```
`/notes would be a page to **view all of the notes** → Show me list of notes`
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
And Finally we have `/notes/create` which ofcourse would display a form to **create a note**.

## Updated Routing:


```php
// routes.php
return [
    '/notes/create' => 'controllers/note-create.php'
];
```
## Extracting routes in its own file `routes.php`
We extracted the routing logic into its own file to simplify the main router file (`router.php`), improving maintainability.<br><br>

## router.php Snippet:

```php
$routes = require('routes.php');
routetocontroller($uri, $routes);
```
## Form Handling and HTTP Methods
### The Role of the name Attribute
The name attribute in form elements is critical as it **determines** the key in the data array `($_POST or $_GET)` that PHP uses to access the submitted data.<br><br>

## Using **GET** vs. **POST** for Forms
### GET 
GET requests are idempotent, which means you can make the same GET request over and over again, and it will always have the same result without any additional effects. <br><br> This quality makes GET requests perfect for actions like viewing a webpage where you're just looking at information and not changing anything on the server. For example, when you refresh a webpage, you're making the same **GET** request again, but nothing changes on the website itself; you just see the page again as it was. 
<br><br>
**GET** is **not** suitable for any form that handles sensitive or personal information. Since the data appears in the **URL**, It could easily be exposed in browser history, server logs, or HTTP referrer headers.<br><br> For example, if you fill out a search form with the word `flowers`, the URL might look like this: `www.example.com/search?query=flowers` <br><br>**By default** form will submit a `get` request <br><br>

### POST
When you use a POST method, the form data is sent through the body of the request, not the URL. This keeps it **hidden** from the URL line.<br><br>
The data you submit isn't visible in the URL, so it's more secure. This is why POST is better for submitting sensitive information like passwords. when we submit the form with some data, browser refreshes and notice this time It does not include form data as part of query string. <br><br>

Code Example:

```html
<form method="post">
    <textarea name="message"></textarea>
    <button type="submit">Submit</button>
</form>
```
## How to Detect POST Form Submission
### Check the `Request Method`:
When a form is set to submit data using method="post", upon submission, the browser sends an HTTP POST request to the server. This POST request contains the form data within the body, hidden from the URL.
In your PHP script, you can verify if the incoming request is a POST request by checking $_SERVER['REQUEST_METHOD'].<br><br>
**Code Snippet:**<br><br>


```php
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    echo 'Form submitted';
}
```
## How $_POST Works
**Automatic Collection:** <br><br> When a form with `method="post"` is submitted, 
> PHP automatically collects all the data from the form fields that have a `name attribute` and stores them in the $_POST array.<br><br>
**Key-Value Pairs:** <br><br> The $_POST array is an associative array where each key corresponds to the `name attribute of a form field`, and each **value** is the data entered by the user in that field.<br><br>
## Example of a Simple Form
Here’s a basic HTML form example:<br><br>

```html
<form method="post" action="submit.php">
    <label for="username">Username:</label>
    <input type="text" id="username" name="username">
    <button type="submit">Submit</button>
</form>
```
<br>In the example above, when the user fills out the form and hits the `submit` button, the data is sent to **submit.php via POST**.

## Accessing Data in PHP
On the server-side, in submit.php, you can access the submitted username like this:
<br><br>

```php
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $username = $_POST['username'];
    echo "Hello, " . htmlspecialchars($username);
}
```
### Example:

```php
$message = $_POST['message'];
```
## Form Action Attribute
The action attribute of a form determines where the form **data is sent**. Omitting it sends the data to the **same URL**, simplifying the routing but requiring careful handling to distinguish between different types of requests.
<br>

## Understanding Form Submission vs. Page Refresh on note-create.view.php

On the note-create.view.php page, there is a form designed for users to enter and `submit` note text. The form's behavior and how the server handles requests depend on whether the form is being submitted or the page is being refreshed or accessed directly.<br><br>
When a user fills out the form and submits it, the browser sends a **POST** request to the server. This occurs because the form’s `method` attribute is set to post.

When you navigate directly to note-create.view.php—either by entering the **URL** in the address bar or clicking a link, the browser also issues a **GET** request.

## Using dd($_SERVER) to Inspect HTTP Requests
When you include dd($_SERVER); at the beginning of your controller file (e.g., note-create.php), it outputs the contents of the $_SERVER array when the page is accessed. <br><br>This array includes a wealth of information such as headers, paths, script locations, and importantly, the **REQUEST_METHOD**.


```php
// note-create.php
// at this stage, we know we are responding to
// the submission of form
if($_SERVER['REQUEST_METHOD']==='POST'){
    dd('you submitted the form');
}
```

- Now we know when visiting page, It is a `get` request. How Can we inspect that?
Think about that ? <br><br>

**What happens when we visit a page?**

<br><br>a relevant **controller** is called and it means we can dd at the start of controller to check if it is get request. 

```php
// note-create.php
dd($_SERVER['REQUEST_METHOD']);
```
<br>

output will be `GET`

### Conclusion
Through this exercise, we've learned how to handle forms in a web application securely and effectively, using proper HTTP methods and following RESTful principles for route naming. This knowledge not only aids in building functional features but also ensures that the application adheres to best practices for web development.

## Next Steps
**[Continue to Next Topic: Preventing-XSS-and-SQL-Injection](https://github.com/mehrankhanweb/php-journey/wiki/Preventing-XSS-and-SQL-Injection-(Data-Validation))**