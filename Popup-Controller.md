# Popup
Two classes support the popup applets:
* The N19popupApplet class that extends the base class.
* The N19popupController class that intended to be instantiated only once (singleton). The ProcessNewPopup Siebel function is reimplemented in this class to skip displaying the modal popup applet, but keep creating the PM/PR instances. 

Please take into account that even if we skip displaying the modal dialog, the Siebel limitation that only one popup could be accessed at the same time is still in place. When the external application asks the Nexus Bridge to instantiate the popup applet, the Nexus Bridge will check if the instance of another applet exists; and if the instance is found, it will be forced to close.

## Overview
The current solution was tested with pick applets and shuttle applets. The tested functionality:
* Shuttle Applets (as it contains from two applets, the two instances of the Nexus Bridge are created on instantiating the applet)
  * Navigating and searching in the association and MVG applets.
  * Adding the record(s) into the multi-value group, and deleting the record(s) from the group.
  * Setting the value of the SSA Primary Field (using the regular SetControlValue method).
  * Another Data Manipulation Methods in both applets are not tested good enough but expected to work if the Siebel Tools customization allows them. 
* Pick Applets
  * Navigating and searching in the pick applet.
  * Picking a record.
  * Data Manipulation Methods are not tested good enough but expected to work if the Siebel Tools customization allows them.
* Association Applet
  * Navigating and searching in the association applet.
  * Associating the record(s).
  * Data Manipulation Methods are not tested good enough but expected to work if the Siebel Tools customization allows them.


### Popup Controller Class (n19popupController)

This class is a singleton, and the instance is responsible for:
* overriding the Siebel code that displays the applet UI.
* resolving the promise with the popup applet information when a popup applet is instantiated. Please take into account that the external application becomes responsible for ["closing" the popup applet](#closing-the-popup-applet)
* "closing" the previously opened popup applet first if another popup applet is opening. Actually, it is not closing, but destroying the instance of the applet. 

None of the methods are supposed to be called from the external application. The public methods of these class are expected to be called only from the instance of the main class.

#### Public Methods
* `canOpenPopup()` returns Boolean. Checks if the instantiation of the popup applet is in progress. 
* `closePopupApplet(applet)`. The input parameter is the instance of the applet. It is used internally to close the previously instantiated popup applet if another popup applet needs to be instantiated. Also could be called externally from the instance of the main class.
* `showPopupApplet(hide, cb, pm)` returns Promise when the `hide` input parameter is true. This method instantiates the popup applet. This method should not be called by the external application directly; the external application calls the `showPickApplet` or `showMvgApplet` methods of the main class. Depending on the value of the `hide` parameter takes the Siebel flow to the path when the popup applet is displayed (Siebel original) or when the popup applet is not displayed (custom). The input parameters:
  * `hide` - optional boolean parameter. If the value is true, the popup applet will not be displayed and the procedure returns the promise (see below).
  * `cb` - optional parameter, the function to be executed when a popup applet is instantiated and the promise is resolved. The function will be executed only when the `hide` input parameter is true.
  * `pm` - the presentation model of the underlying applet (form or list) 

* When the promise is resolved, it returns an object with the following properties:
  * `appletName` - the Siebel Tools name of the instantiated applet.
  * `popupAppletN19` - the instance of the Nexus Bridge (n19popupApplet) for the instantiated MVG or pick applet.
  * `assocAppletN19` - this property is optional, and exist only for the shuttle applet - the instance of the Nexus Bridge (n19popupApplet) for the instantiated association applet.
  * `applet`
  * `assocApplet` 

* `_openAssocApplet(newRecordFunc, cb)` returns the same Promise as above `{appletName, applet, popupAppletN19}`.

#### Private Methods
* `IsPopupOpen()`. Static method. It checks if there is already instantiated popup applet.
* `processNewPopup()`. The function that overrides the Siebel function to skip the popup applet displaying.
* `ReInitPopup()` and `reInitPopup()`. Static and class's methods. These methods restore the calling the original ProcessNewPopup function. One of these methods should be called if the user navigates to the standard Siebel view from a custom view. Otherwise, there is a chance that the popup applets will not be displayed. Probably in the next version the static method will be removed.

