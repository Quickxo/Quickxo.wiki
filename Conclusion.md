## Conclusion and remarks ##

Quickxo is a convenient and serviceable tool which allows to get a fast MVC website up 
and running in few minutes with a total knowledge of each of its 
lines of code.

***

## PHP version ##

Quickxo is Object Oriented and uses PHP Data Objects (PDO) extension 
by default. It also uses spl_autoload_register and therefore needs at 
least **PHP version 5.1.2** to run. Its minimum PHP version check has been 
elevated to **PHP version 5.2.0** in index.php for JSON support (Ajax).

***

## Template engine ##

The speed of plain PHP used by Quickxo cannot be matched by any template engine 
built atop it. The drawback is that the full power of PHP is available 
to the output, which is a benefit like it can be sometime problematic,
 for a CMS for example. Anyway, there is no constraint to consider
  before choosing a template engine atop of Quickxo.
  
***

## Testing ##
  
Testing static methods is generally considered as a 
bit hard. There are 3 statics methods to test and fortunately 2 
are both in the same class (Controller) which must be refactored to 
make it unit-testable.

***

## External components ##
  
Quickxo can easilly be enhanced by any external PHP library to manage cache, 
translation, workflow, ldap, etc...

***

## PDO ##

There is no special difficulty to use MySQLi instead of PDO, neither 
is there any difficulty to use an ORM like Doctrine or Propel, you 
 just have to adapt the **Db** class accordingly.

***

## Ajax ##

JQuery or any Ajax framework will run correctly, their calls are processed by the controller 
with or without a dispatcher added especially to handle
 Ajax calls. Without dispatcher, Ajax calls are adressed like 
 standard pages.

***

## License ##
  
Quickxo is licensed under [**The MIT License**](https://opensource.org/licenses/MIT) with no conditions 
whatsoever.    
  
*** 

## Quickxo-Demo  ##

A small website is available to get a working example of Quickxo
on Github, it uses a fully operational Sqlite database and just needs the 
**pdo_sqlite** PHP extension to be activated to run right after download.
Some parts of this demo website also use **curl** and **soap** PHP extensions
which are loaded by default on almost all standard installations.

[Test the demo !](https://github.com/Quickxo/Quickxo-Demo)

A live version of the demo website is also available but without Webservices 
because of Web hosting service limitations not allowing cURL and SOAP PHP extensions
to be loaded. 

[Check the demo !](http://quickxo.free.fr/)

This light version is also powered by MySQL (SQLite not allowed).