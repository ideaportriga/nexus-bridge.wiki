### [Home](Home)

This class does not have a name now and currently is injected into `SiebelAppFacade` as `SiebelAppFacade.N19Helper`. It extends the base class and intended to instantiate the regular form and list Siebel applets.

## Attributes
`n19popupController` - this attribute contains the reference to the singleton instance of N19popupController class. 

## Methods

### Public Methods
* `closePopupApplet()` - calls the method of the popup controller class.
* `showMvgApplet(name, hide, cb)` and `showPickApplet(name, hide, cb)` - both methods do the same, call the `_showPopupApplet` private method:
  * name - the name of the control that has the associated popup applet. The name as in the Siebel Tools on the applet definition.
  * hide - optional boolean parameter. If the value is true, the popup applet will not be displayed. When a value is `true`, the promise is returned, see description `showPopupApplet` method of the popup controller class.
  * cb - optional parameter, the function to be executed when a popup applet is instantiated and the promise is resolved.
* `drilldown(controlName)` - makes sense only for list applet (in Siebel drilldown could also be on the form applets, but current helper version does not support that).
* `gotoView(targetViewName, targetAppletName, id)` - takes the user to another Siebel view with setting the context by the id.
* `openAssocApplet(cb)` calls the `_openAssocApplet` method of the popup controller class that calls the `NewRecord` method. This method makes sense only for child applet in M:M relationships. The method doesn't check if the applet is displaying the association applet on the NewRecord method (should it be validated before calling), so the external application at this moment should know about kind of the relationship, and call the correct method when needed.
* `pickRecordById(controlName, rowId)` instantiates the pick applet, finds the record in the pick applet by the `rowId`, and picks the found record.
* `assocRecordsById(controlName, arr, closeApplet)` instantiates the shuttle applet, finds the records in the assoc applet by ids given in the `arr` input parameter, and associates the found records using the `AddAllRecords` method. The method returns the amount of the found records in the assoc applet, take into account that this number could be different than actual added (as some records could be already added before).

### Private Methods
* `_showPopupApplet(name, hide, cb)` - does some validations and preparations, and calls the `showPopupApplet` method of the popup controller class.

### [Home](Home)