## Which MVC is it ? ##

Quickxo is **one** implementation of the MVC design pattern. But MVC has evolved a lot since 
**1979** when it was developed by Trygve Reenskaug for SmallTalk applications. Hence which 
variation of the MVC design pattern is implemented by Quickxo ?

***

## A little bit of computer science history ##

Classic MVC pattern was designed when Web didn’t exist and it was primarily designed for desktop 
applications (We are talking about the 70’s :-)). It was developed to build the complete applications,
 not only the presentation layer. Those days there were no UI controls and everything had to be drawn 
 from scratch and handle interaction between the program and user input devices such as keyboard. 
 
 Today’s MVC pattern definition doesn’t exactly match the original definition. A number of variations 
 of this pattern have been adapted.
 
All variations of the MVC pattern are grouped under the term **Presentation Patterns**.

Most known Presentation Patterns are the classic MVC pattern, its
 Web variant known as **Model2**, **MVP** and its two variations 
 known as **Passive view** and **Supervising Controller**, **Presentation Model**
 (PM) and its variant **MVVM**, and the **Presentation-Abstraction-Control**.
 
The below diagram from “Architecting Applications for the Enterprise” 
by Dino Esposito and Andrea Saltarello’s book depicts the main 
presentation patterns and their variations 

![Presentation Patterns](https://github.com/Quickxo/Quickxo-Demo/blob/master/public/images/PresentationPatterns.png)

***

## The classic MVC pattern ##

**The Classic MVC pattern is no longer in use today**. 

In MVC pattern, model, view, controller triad exists for each object 
that can be manipulated by the user. 

* Model: represents data required to be displayed in the view.
 Model encapsulates business tier.
 
* View: displays data to user. In MVC pattern, view should be free 
of business logic implementation. View invokes methods on Controller 
depending on user actions. In MVC pattern View observes the model 
for any state change and displays updated model. 
 
 **Model and View interact with each other using the Observer pattern.**
 
* Controller: invoked by view, it interacts with the model and 
performs actions that updates the model. Often misunderstood in MVC 
pattern is the role of Controller. It doesn’t mediate between the 
view and model, and is not responsible for updating the view. 
It simply process the user action and updates model. The view has
to query and get the status of the changed model and render it. The only time Controller takes parts if a new view has to be rendered. 

![MVC base](https://github.com/Quickxo/Quickxo-Demo/blob/master/public/images/mvcbase.png)

***

## Model2: MVC Pattern for Web Applications ##

This pattern was originally created for Java Server Pages (JSP) 
and owes a lot of its popularity to Struts framework.  
It’s the same pattern implemented by the recent ASP.NET MVC framework 
in .NET technology stack. 

In Model2 pattern, all Webpages post requests to a front controller, which in turn figures 
out the appropriate controller depending on the structure of the incoming request URL and 
services the request. The controller updates the model.

The main difference between classic MVC and Model2 is that there is no **direct** contact between 
view and model. The Model in this pattern is not a typical business entities or Business layer, 
it’s more of a ViewModel that captures the state of the view. The interaction between the view 
and model is an indirect relationship. 

***

## Model View Presenter (MVP) ##

MVP was originally developed at Taligent, in 90’s. 

**The original MVP is also no longer in use today.**

MVP is replaced by **Passive View** or **Supervising Controller**. 

The MVP pattern neatly separates the Model from the View and breaks 
the direct relationship between them. The core of MVP is the interaction 
between View and Presenter. The View exposes a contract (interface in .NET) 
through which the Presenter interacts with the View. When users 
interact with the view, the view invokes a method on the presenter 
and the presenter performs the required task on the Model and then 
updates the View using the contract.

* Passive View: The view is really passive, light weight. View doesn’t 
know the model

![MVC base](https://github.com/Quickxo/Quickxo-Demo/blob/master/public/images/mvp-passiveview.png)

* Supervising Controller: The view is active, binds the model using data binding or 
simple code in view.

![MVC base](https://github.com/Quickxo/Quickxo-Demo/blob/master/public/images/mvp-supervisingcontroller.png)

With MVP, the controller is replaced by a presenter which presents user actions to the backend system; after 
getting the response it presents the response to the users, whereas the Controller in the MVC pattern doesn’t 
mediate between Model and the View, it doesn’t update the view, it just mediates between user actions and model. 

***

## Presentation Model ##

Presenter talks to the View using a contract (interface in .NET), 
but in PM the view doesn’t implement any interface. 
The view elements are directly bound to properties on the model. 
In PM, the view is passive. The Presenter goes by the name Presentation Model. 
This particular pattern is well suited for rich UI applications and 
it really suits specific UI technologies like WPF and Silverlight 
applications. 

![MVC base](https://github.com/Quickxo/Quickxo-Demo/blob/master/public/images/presentationmodel.png)

***

## Model View View Model (MVVM) ##

It is a standardized way to leverage core features of WPF and Silverlight to simplify the creation 
of user interfaces. MVVM is a specialization of the more general PM pattern, tailor-made for the WPF 
and Silverlight platforms to leverage core features of WPF 
such as data binding, commands, templates. 

***

## Presentation-Abstraction-Control (PAC) ##

The abstraction component retrieves and processes the data, the presentation component formats the 
presentation of data, and the control component handles the flow of control and 
communication between the other two components.

In contrast to MVC, PAC is used as a hierarchical structure of agents, each consisting of a triad of presentation, abstraction and control parts. 
The agents (or triads) communicate with each other only through the control part of each triad. 
It also differs from MVC in that within each triad, it completely insulates the presentation (view in MVC) 
and the abstraction (model in MVC). This provides the option to separately multithread the model and view which 
can give the user experience of very short program start times, 
as the user interface (presentation) can be shown before the 
abstraction has fully initialized.

A Web application doesn't map nicely to either MVC or PAC. 
There's no consistent event loop for the View component of MVC. 
For PAC the input is coming from the same source as the display, 
that is, via the Presentation layer.

***

## What about Quickxo ? ##

Quickxo uses the Front Controller design pattern and the same routing
mechanism from URL to Controller as **Model2**.

However, thanks to the Front Controller design pattern, and because it 
is a very simplified implementation, Quickxo views are purely passive, hence 
it is also a variation of the **MVP - passive view** design pattern.  

Quickxo doesn’t implement any interface, but considering abstract classes
and interfaces as both inheritance mechanisms, the notion of contract is present. 

***

## References ##

* https://www.amazon.fr/Microsoft%C2%AE-NET-Architecting-Applications-Enterprise/dp/073562609X
* https://manojjaggavarapu.wordpress.com/2012/05/02/presentation-patterns-mvc-mvp-pm-mvvm/
* https://www.garfieldtech.com/blog/mvc-vs-pac
* https://lostechies.com/derekgreer/2007/08/25/interactive-application-architecture/
* http://www.wildcrest.com/Potel/Portfolio/mvp.pdf
* https://martinfowler.com/eaaDev/PassiveScreen.html
