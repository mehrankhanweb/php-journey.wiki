
# 🏁 **Summary**
**Folder Structure:**<br><br> Created directories for controllers, views, and views/partials using the following command:<br><br>
`mkdir controllers views views/partials` <br><br>
**File Creation:**<br><br> Generated multiple PHP files in the newly created directories with these commands:<br><br>
![CleanShot 2024-04-27 at 02 35 53](https://github.com/mehrankhanweb/php-journey/assets/159005277/46d4cb8c-3697-4c1f-826f-62ad73331836)
<br><br>
`touch controllers/{index,contact,about,notes,note}.php` <br><br>
`touch views/{index,contact,about,notes,note}.view.php` <br><br>
`touch views/partials/{head,nav,footer,heading}.php` <br><br>
**Tailwind UI:**<br><br> Used HTML boilerplate and organized it into folders to maintain a clean structure. This helps maintain a clean structure by breaking down the UI into smaller, reusable pieces.<br><br>
**MVC Architecture:**<br><br> Implemented the MVC pattern with **controllers** handling PHP logic, **views** containing display templates, and **partials** storing _reusable_ html components.<br><br>
**Code Reuse:**<br><br> To keep the code DRY, used the following commands to copy reusable content from index to other relevant files:<br>
`cat views/index.view.php | tee views/{about,contact,notes}.view.php > /dev/null`<br><br>
`cat controllers/index.php | tee controllers/{about,contact,notes}.php > /dev/null`<br><br>

**Superglobal Understanding:** Learned about `$_SERVER`, particularly what `$_SERVER['REQUEST_URI']` returns, and used `**parse_url**` to extract the **path**. Refactored the router to use an associative array and applied `**array_key_exists**` to validate routes.<br><br>
## 🏳 Reflection<br>
**Error Handling:**<br> <br>Managed errors and created a 404 response when a route doesn't exist. Built an abort() function to handle HTTP response codes.<br><br>
**Learning Points:**<br> Realized the importance of a clean structure and refactoring to maintain flexibility and avoid errors.<br><br>
## 🚩 Code Snippets

**Routing Refactoring and Error Handling** <br><br>
- Conditional Statements for Routing<br><br>
- Initially, I used conditional statements to set up the routing in my PHP project. Here's an example of what that looked like:<br><br>

```php
$uri = parse_url($_SERVER['REQUEST_URI'])['path'];

if ($uri === '/') {
    require 'controllers/index.php';
} elseif ($uri === '/about') {
    require 'controllers/about.php';
} elseif ($uri === '/contact') {
    require 'controllers/contact.php';
} elseif ($uri === '/notes') {
    require 'controllers/notes.php';
} else {
    abort();
}
```
**Refactoring with Associative Arrays**<br><br>

- To simplify the routing logic, I refactored the code to use an associative array to map URIs to their corresponding controllers. This approach makes it easier to manage and scale the routing system. Here's the updated code:<br><br>

```php
$routes = [
    '/' => 'controllers/index.php',
    '/about' => 'controllers/about.php',
    '/contact' => 'controllers/contact.php',
    '/notes' => 'controllers/notes.php',
];
```
- Abort Function for Error Handling<br><br>
I also created an abort() function to handle errors, such as when a route does not exist. This function sets the HTTP response code and loads the corresponding error view. Here's the code:<br><br>

```php
function abort($code = 404) {
    http_response_code($code);
    require "views/{$code}.php";
    die();
}
```
- Using array_key_exists() to Validate Routes<br><br>
To make routing more flexible, I created a routeToController() function that uses array_key_exists() to check if the given URI exists in the $routes array. If it does, it requires the corresponding controller; if not, it calls the abort() function. Here's the complete function:

```php
function routeToController($uri, $routes) {
    if (array_key_exists($uri, $routes)) {
        require $routes[$uri];
    } else {
        abort();
    }
}
```
## 💎 Next Steps
<br>**Dynamic Navigation:**<br><br> Plan to make the navigation bar dynamic, highlighting the current active tab based on the URL. At the moment It only shows "Home" tab active.
<br>**Further Refactoring:**<br><br> Continue improving the codebase, focusing on maintainability and reducing redundancy.
<br>**Additional Features:**<br><br> Implement additional functionality as you progress through the tutorial, applying best practices and clean coding techniques.