
# **Summary**
**Folder Structure:**<br><br> Created directories for controllers, views, and views/partials using the following command:<br><br>
`mkdir controllers views views/partials` <br><br>
**File Creation:**<br><br> Generated multiple PHP files in the newly created directories with these commands:<br><br>
`touch controllers/{index,contact,about,notes,note}.php` <br><br>
`touch views/{index,contact,about,notes,note}.view.php` <br><br>
`touch views/partials/{head,nav,footer,heading}.php` <br><br>
**Tailwind UI:**<br><br> Used HTML boilerplate and organized it into folders to maintain a clean structure.<br><br>
**MVC Architecture:**<br><br> Implemented the MVC pattern with **controllers** handling PHP logic, **views** containing display templates, and **partials** storing _reusable_ html components.<br><br>
**Code Reuse:**<br><br> To keep the code DRY, used the following commands to copy reusable content from index to other relevant files:<br>
`cat views/index.view.php | tee views/{about,contact,notes}.view.php > /dev/null`<br><br>
`cat controllers/index.php | tee controllers/{about,contact,notes}.php > /dev/null`<br><br>

**Superglobal Understanding:** Learned about `$_SERVER`, particularly what `$_SERVER['REQUEST_URI']` returns, and used `**parse_url**` to extract the **path**. Refactored the router to use an associative array and applied `**array_key_exists**` to validate routes.<br><br>
## Reflection<br>
**Error Handling:**<br> <br>Managed errors and created a 404 response when a route doesn't exist. Built an abort() function to handle HTTP response codes.<br><br>
**Learning Points:**<br> Realized the importance of a clean structure and refactoring to maintain flexibility and avoid errors.
## Next Steps
<br>**Dynamic Navigation:**<br><br> Plan to make the navigation bar dynamic, highlighting the current active tab based on the URL.
<br>**Further Refactoring:**<br><br> Continue improving the codebase, focusing on maintainability and reducing redundancy.
<br>**Additional Features:**<br><br> Implement additional functionality as you progress through the tutorial, applying best practices and clean coding techniques.