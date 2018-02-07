## Overview ##

Quickxo is based on the **front controller** design pattern 
which provides a centralized entry point that controls and 
manages Web request handling.  

The front controller is intended to be called from **index.php** file.

Using HTTP GET request method, every URL for a website named for example 
**Quickxo-Demo** has the following pattern:

- By default, for index.php:

`http://localhost/Quickxo-Demo/`

- For a Web page named "**hello**" for example:

`http://localhost/Quickxo-Demo/?command=hello`

- For a Web page named "**hello**" with parameter "**param1**" as "**world**" for example:

`http://localhost/Quickxo-Demo/?command=hello&param1=world`

That's it !   

Using HTTP POST request method, it works as for HTTP GET but the user
will not bookmark the considered page.

***

## Dispatcher and Action Factory ##

Of course, it remains possible to request specific Web pages 
outside of this general pattern (for Ajax calls for example). 
However, the Front Controller pattern suggests centralizing 
the handling of **all** requests, but it does not limit the number of 
handlers in the system. Quickxo can easily be modified to use 
multiple controllers, each mapping to a set of distinct services.
A simple dispatcher can be encapsulated within the main controller 
to provide either a static dispatching to the views or a more 
sophisticated dynamic dispatching mechanism (for Ajax calls or whatsoever).
This dispatcher should then be implemented in the servlet **Controller**.

At the same time, it could be an opportunity to implement an action factory. This  
"Factory Method" design pattern could replace most of the code of the **run** method in 
the Controller class used to instanciate the action class. It could be an abstract class
with a single static method "createAction" returning the instanciated action class related to 
the "command" parameter. 

***

## Delivering Web pages ##

The controller knows the command and its parameters (if any).
 
Suppose the request is `?command=hello&param1=world`, it will 
construct the Web page to deliver in 2 simple steps:
 
 1. command = **hello** plus the word **Command**, which corresponds to 
 the class **HelloCommand** (first letter uppercase) located in the file 
 **HelloCommand.php** stored in the dedicated folder **commandClasses**.
 
 2. The class **HelloCommand** computes its tasks and simply 
 include the file **HelloView.php** (first letter uppercase) stored in 
 the dedicated folder **views**.
 
That's all !   
 
 ***

## Additional information ##

Quickxo contains 2 default views and command classes: 

1. **HomeCommand** and its **HomeView** view which is delivered when 
the HTTP request contains no command. For example `http://localhost/Quickxo-Demo/`

2. **Error404Command** and its **Error404View** view for an HTTP request 
containing an unknown command, the equivalent of the HTTP 404 error.

The same Error404View view could be used for a real HTTP 404 error
by a simple condition added in the **.htaccess** or **web.config** (Apache, Nginx or IIS)