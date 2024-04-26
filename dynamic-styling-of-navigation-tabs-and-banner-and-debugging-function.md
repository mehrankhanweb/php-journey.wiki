<br><br>
## 🏁 Summary
<br><br>
![CleanShot 2024-04-27 at 01 14 23](https://github.com/mehrankhanweb/php-journey/assets/159005277/d9f8564c-b57b-4299-bc2e-15fb8a39a487)
<br><br>

In order to do **current page styling** dynamically instead of hardcoding, I used the **ternary operator** to conditionally apply CSS classes. The ternary operator in PHP has the following syntax:
<br><br>

```php
(Condition) ? (Statement1) : (Statement2);
```
<br>

```php
<a href="/" class="<?= $_SERVER['REQUEST_URI'] === "/" ? "bg-gray-900 text-white " : "text-gray-300 hover:bg-gray-700 hover:text-white " ?> rounded-md px-3 py-2 text-sm font-medium">Home</a>
```
<br><br>

- **Added dynamic banner text** <br><br> 
![CleanShot 2024-04-27 at 03 31 10](https://github.com/mehrankhanweb/php-journey/assets/159005277/47b39e8f-5411-4d39-aedc-0bfe55793042)


- I also refactored code to eliminate duplication. Here's an example of how I used a function to avoid repetitive checks:

```php
function urlIs($uri) {
    return $_SERVER['REQUEST_URI'] === $uri;
}
```
<br><br>
```php
<a href="/" class="<?= urlIs("/") ? "bg-gray-900 text-white " : "text-gray-300 hover:bg-gray-700 hover:text-white " ?> rounded-md px-3 py-2 text-sm font-medium">Home</a>
```
<br><br>

## 🟪 Reflection

One of the common issues when dynamically assigning classes in PHP is forgetting to add proper spacing between classes. This can lead to unexpected styling behavior. <br><br>
By inspecting the elements using browser developer tools, I identified the problem and corrected it.<br><br>
By refactoring the code and creating a dedicated function for URL checks, I was able to streamline the logic and improve maintainability.<br><br>

Additionally, proper order of **require** statements in PHP is crucial. The correct order ensures that all necessary functions and configurations are loaded before they are used. In my example, requiring functions.php before router.php resolved the problem.<br><br>

 ## 🟩 Code Snippets

Here are some code snippets from my recent work:<br><br>


- Creating a **Debugging** Function
  <br><br>

```php
function dd($value) {
    echo "<pre>";
    var_dump($value);
    echo "</pre>";
    die();
}
```
<br><br>
- How to use `variable` in `partials` directory files which has reusable HTML components. First we defined `heading` variable in `controller` file which every controller file has unique value and then I used in `header.php` like below.

```php
<header class="bg-white shadow">
    <div class="mx-auto max-w-7xl px-4 py-6 sm:px-6 lg:px-8">
      <h1 class="text-3xl font-bold tracking-tight text-gray-900"><?php $heading ?></h1>
    </div>
  </header>
```
<br><br>

## 🔷 Next Steps
In my upcoming work, I plan to focus on integrating MySQL with PHP using PDO. My objectives are:<br><br>

- Create a MySQL database to store application data.
Implement a PHP class that handles database connections and operations using PDO.
Establish best practices for database interactions to ensure security and efficiency.<br><br>
These steps will pave the way for further development, allowing me to manage database operations in a structured manner.<br><br>

> [!IMPORTANT]
> `$_SERVER['REQUEST_URI']` `var_dump()`
