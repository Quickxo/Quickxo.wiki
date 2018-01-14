## Getting started with Quickxo ##

light is fast !

Quickxo is light, the zip file downloaded from Github weights less 
than 10 Kb. Once decompressed, you can rename "Quickxo-master"
to the name of the website and place the resulting folder at 
the root server directory.

***

## htaccess files ##

.htaccess files are flexible, they work everywhere and the 
modifications are processed instantaneously.
But the drawback is that the rules written in them can't be cached 
by the server which has to scan the files for every single request.
If you move the .htaccess rules to your virtual host configuration file, 
the rules will be cached and the application server performance will improve.
Unfortunately, you can't access to the application server configuration 
files on shared hosts, that's why Quickxo uses .htaccess files by default.

Feel free to replace them by the desired alternative including 
a dispatcher for Ajax calls.

***

## Database configuration ##

Quickxo uses PDO and the PDO_SQLITE driver is enabled by default as of PHP 5.1.0.. 
By default, Quickxo is configured to connect to a Sqlite database named **dbName**. 
Thus, the minimum configuration action to perform is to activate **php_pdo_sqlite** 
extension if it has been desactivated and the website will be ready to run. When 
typing the URL `http://localhost/WebsiteName`, a blank "dbName" file will be created 
automatically (the sqlite database) in the **models** folder if a database is required 
and a full MVC website will be up and running !

To set your own database parameters, open the file **Db.php** in the 
in the **models** folder. The **getInstance** function needs to be edited
according to your database parameters.

```
public static function getInstance() {
	if (!self::$instance){
		try {
			self::$instance = new PDO('sqlite:dbName');
			self::$instance-> setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
		}
		catch (PDOException $e) { 
			die("PDO CONNECTION ERROR: " . $e->getMessage() . "<br/>");
		}
	}
	return self::$instance;
}
```

Edit the line `self::$instance = new PDO('sqlite:dbName');` according to the new
parameters. For example with a MySQL database, the new line is

`self::$instance = new PDO("mysql:host=$servername;dbname=myDB", $username, $password);`

***

## Adding a new Web page ##

to add a new page to the website, the procedure is straightforward 
and takes place in two easy steps. For example, to add the 
page "hello" to the site:

1. Create a copy of the default home page "HomeView.php" in the 
folder **views** and rename the file in "HelloView.php", with the
first letter uppercase. Then, adapt the content to match "HelloView" instead 
 of "HomeView". Its content becomes:

```
<?php 
/** @file HelloView.php
 * HTML Hello page of the website
 * 
 * @brief HTML view which displays the Hello page
 */
?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" lang="en">
	<head>
		<title>MVC Website - Hello</title>
		<meta http-equiv="content-type" content="text/html; charset=utf-8" />
	</head>
	<body>
		<h2>Hello page</h2>
	</body>
</html>

``` 

The DOCTYPE is XHTML 1.0 Strict by default for browser compatibility and
of course may be modified at will, i.e for HTML 5: `<!DOCTYPE html>`.

2. Create a copy of the default home controller "HomeCommand.php" in the 
folder **commands** and rename the file in "HelloCommand.php", with the
first letter uppercase. Then, adapt the content to match "Hello" instead 
 of "Home". Its content becomes:
 
 ```
<?php
/** @file HelloCommand.php
 * Hello page
 * 
 * @brief Hello action class of the Hello view
 */

/** @class HelloCommand
 *  @brief Action class of the Home view
 *
 * Overrid the doExecute($request) function to implement view specific logic \n
 */
class HelloCommand extends Command {

/** 
 * Include Hello view HTML code to be returned to the client's browser
 */
  public function doExecute($request) {
    include(views_path . 'HelloView.php');
  }
} 

``` 

You've created a new MVC design pattern compliant webpage.

You can check the newly created webpage typing the following URL:

`http://localhost/WebsiteName/?command=hello`

Thats all !

***

## Additional information ##

PDO is the default API for database connection. It bring robustness 
and safety to Quickxo. However, it is easy to switch to another API
 by modification of the static function getInstance of the class Db (file Db.php)
 
The first file included by the front contoller is **Config.php**. It is
a convenient place to store parameters changing from one website to 
another (folder location, certificate, ...)

The controller includes the view. This means that if session cookies
are used, they should be declared at the very beginning of each 
controller. For our example, HelloCommand should begin with:

```
<?php
session_name('nameOfTheSession');
session_start();
...
```

