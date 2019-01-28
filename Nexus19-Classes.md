### [Home](Home)

## Nexus19 Classes

The version 1.1.0 consists of four classes:
* N19baseApplet - is a quasi-abstract class that contains methods for the Form, List and Popup applets. There are no separate classes for the Form and List applets. This class is more as a wrapper class for the Siebel Presentation Model that allows external applications to easily manipulate Siebel Data thru the Presentation Model.
* main - extends the N19baseApplet class and is intended to instantiate the regular Siebel List and Form applets. It has no name now, and temporary directly injected into `SiebelAppFacade` as `SiebelAppFacade.N19Helper`.
* N19popupApplet - extends the N19baseApplet class and is intended to instantiate the Popup applets.
* N19popupController - a singleton class to operate with Popup applets. Each instance of the main class has the n19popupController property that contains the reference to this class.

Currently, the helper class implemented as ES6 class with all methods visible publicly. However, the names of some methods are prefixed with an underscore, meaning that these methods could become private or their signatures could be changed in the future.

![N19 Class Diagram](/img/N19Classes.png)

### [Home](Home)
