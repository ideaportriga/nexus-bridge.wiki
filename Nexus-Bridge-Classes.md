* [Base Applet Class](Base-Applet-Class) - a quasi-abstract class that contains common methods for the view and popup applets. 
* [Main Class](view-applet-class) - extends the NexusBaseApplet class and is intended to instantiate a view applet (list and form applets). 
* [Popup Applet Class](Popup-Applet-Class) - extends the NexusBaseApplet class and is intended to instantiate a popup applet.
* [Popup Controller Class](Popup-Controller-Class) - a singleton class that the Nexus Bridge uses to work with Siebel popup applets. Each instance of main class has the NexusPopupController property that contains the reference to the instance of this class.
* NexusLocaleData - a singleton class that contains the properties that are useful in multilingual Siebel deployments. Each instance of main and NexusPopupApplet class has the [`localeObject` property](Multilingual-Deployments) that contains the reference to the instance of this class.
* NexusNotifications - [pubSub](Listening-to-PM-changes) implementation.

![Nexus Bridge Class Diagram](img/NBClasses.png)

*The Nexus Bridge uses ES6 classes, and all methods and properties are public. Please pay attention that the names of some methods are prefixed with an underscore, meaning that in the next version, such methods could become private or their signatures could be changed.*
