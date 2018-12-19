### [Home](Home)

## Nexus19 Classes

The version 1.1.0 consists of four classes:
* N19baseApplet - a quasi-abstract class that contains the methods for the form and the list applets that make sense for the regular and the popup applets. For now, Nexus19 doesn't have the separate classes for the form and list applets.
* Main Nexus Class - extends the base class, intended to instantiate the regular Siebel list and form applets, it has no name now, and temporary directly injected into `SiebelAppFacade` as `SiebelAppFacade.N19Helper`.
* N19popupApplet - extends the base class, intended to instantiate the popup applets.
* N19popupController - a singleton class to operate with popup applets. Each instance of the main class has the n19popupController property that contains the reference to this class.

The quasi UML Class Diagram of the Nexus19 is depicted on the picture below.

![N19 Class Diagram](https://cbox.ideaportriga.lv/oleg.koleskin/n19helper/raw/master/img/N19Classes.png)

### [Home](Home)
