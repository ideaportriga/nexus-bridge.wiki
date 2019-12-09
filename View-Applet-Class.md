Class `main` extends [the base applet class](Base-Applet-Class) and intended to instantiate a view applet:

* `closePopupApplet()`.

* `showMvgApplet(name, hide, cb)` and `showPickApplet(name, hide, cb)` open shuttle or pick applet, the input parameters are:
  * name - the name of the control that has the associated popup applet.
  * hide - optional Boolean parameter. If the value is true, the popup applet will not be displayed. When a value is `true`, the promise is returned.
  * cb - optional parameter, the function to be executed when a popup applet is instantiated and the promise is resolved.

* `drilldown(controlName)` and `drilldownPromised(controlName)` work also for form applet if the drilldown is configured as described in MOS article 539183.1. The `drilldown` method returns immediately, 

* `gotoView(targetViewName, targetAppletName, id)` and `gotoViewPromised(targetViewName, appletName, id)` take the user to another Siebel view.

* `openAssocApplet(cb)` calls the `_openAssocApplet` method of the popup controller class that calls the `NewRecord` method. This method makes sense only for child applet in M:M relationships. The method doesn't check if the applet is displaying the association applet on the NewRecord method (should it be validated before calling), so the external application at this moment should know about kind of the relationship, and call the correct method when needed.

* `pickRecordById(controlName, rowId)` instantiates the pick applet, finds the record in the pick applet by the `rowId`, and picks the found record.

* `assocRecordsById(controlName, arr, closeApplet)` instantiates the shuttle applet, finds the records in the assoc applet by ids given in the `arr` input parameter, and associates the found records using the `AddAllRecords` method. The method returns promise. Take into account that amount of the found records could be different than actual added (as some records could be already added before).
