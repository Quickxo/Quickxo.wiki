## Quickxo folder structure ##

Quickxo contains 6 folders: 

![Folders](https://github.com/Quickxo/Quickxo-Demo/blob/master/public/images/folders.png)

- **config**: This folder contains the configuration file **Config.php**.
There is no need to modify this file except if the structure of Quickxo 
has to be modified for local constraints. 

- **controllers**: This folder contains the front controller: **Controller.php**
There is no need to modify this file except to add a dispatcher as explained earlier. It
also contains the sub-folder **commands**: This sub-folder contains all the action classes which
are instantiated by the front controller. Each action class
is related to a Web page and contains its logic, separated from its design.
This is one criteria of the MVC design pattern. Above all, this folder contains
the file **Command.php** which defines the main abstract action class **Command** 
from which all action classes inherit:

```
abstract class Command {
	final function __construct() { 
	}
	
	final function execute($request) {		
		$this->doExecute($request);
	}
	
	abstract function doExecute($request);
}
```

All action classes are inheriting from this class, hence they 
all override the **doExecute** method which contains the logic of the
related Web page. Commands also contains a sub-folder: **classes**: This
sub-folder is supposed to contain helper classes that could be used by
more than one controller, allowing code reuse.

- **models**: Contains another criteria of the MVC design pattern: 
separation of the database logic. Quickxo rely on PDO 
(PHP Data Objects) to manage database logic. This folder contains 
the file **Db.php** which has to be adapted to comply with 
the local database constraints and parameters. By default, Quickxo
uses **Sqlite** database **dbName**. These parameters have obviously 
to be adapted. **Db.php** implements the singleton design 
pattern to guarantee that only one instance of the connection 
is opened. This file can be customized also to add CRUD database
operation.

- **views**: The **views** folder contains all
the files describing the design of each page. As seen earlier, these
files are included at the end of the process by Quickxo. That way, all
the logic has already been computed by the controllers and is ready to be
displayed in the pages. These PHP files should contain only a very limited subset 
of PHP commands for writing (echo) and looping (for, while, do) operation. 
PHP has then a function of templating language. All the other content 
is HTML, CSS and Javascript code. This is the "V" (View) of the MVC design 
pattern. It should be unnecessary to look for a bug in a view file, otherwise this 
would indicate a bad implementation of MVC design pattern as all logic must 
be located in controller files.

- **public**: This special folder contains a different .htaccess
file in order to allow its access to anybody and is dedicated to contain all resource needed
for the design of the views: typically images, CSS and Javascript files and
any other resources published on the Internet and that can be freely downloaded. The
.htaccess file can be deleted as no .htaccess file is equivalent to allow access to anybody

Unfolded, Quickxo has the following structure:

![Folders](https://github.com/Quickxo/Quickxo-Demo/blob/master/public/images/folders-unfolded.png)

