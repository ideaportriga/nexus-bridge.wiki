### [Home](Home)

This class does not have a name now and currently is injected into `SiebelAppFacade` as `SiebelAppFacade.N19Helper`. It extends the base class and intended to instantiate the regular form and list Siebel applets.

## Attributes
`n19popupController` - this attribute contains the reference to the singleton instance of N19popupController class. 

## Methods

### Public Methods
* `closePopupApplet()` - calls the method of the popup controller class.
* `showMvgApplet(name, hide, cb)` and `showPickApplet(name, hide, cb)` - both methods do the same, call the `_showPopupApplet` private method.
* `drilldown(controlName)` - makes sense only for list applet (in Siebel drilldown could also be on the form applets, but current helper version does not support that).
* `gotoView(targetViewName, targetAppletName, id)` - takes the user to another Siebel view with setting the context by the id.

### Private Methods
* `_showPopupApplet(name, hide, cb)` - does some validations and preparations, and calls the method of the popup controller class.

### [Home](Home)