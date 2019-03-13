### [Home](Home)

# Popup
Two classes support the popup applets:
* The N19popupApplet class that extends the base class.
* The N19popupController class that intended to be instantiated only once (singleton). The ProcessNewPopup Siebel function is reimplemented in this class to skip displaying the modal popup applet, but keep creating the PM/PR instances. 

Please take into account that even if we skip displaying the modal window, the Siebel limitation that only one popup could be accessed at the same time is still in place. When the external application asks the Nexus19 to instantiate the popup applet, the Nexus19 will check if the instance of another applet exists; and if the instance is found, it will be forced to close.

## Overview
The current solution was tested with pick applets and shuttle applets. The tested functionality:
* Shuttle Applets (as it contains from two applets, the two instances of the helper class are created on instantiating the applet)
  * Navigating and searching in the association and MVG applets.
  * Adding a record into the multi-value group, and deleting a record from the group.
  * Setting the value of the SSA Primary Field (using the regular SetControlValue method).
  * Another Data Manipulation Methods in both applets are not tested but expected to work if the Siebel Tools customization allows them. 
* Pick Applets
  * Navigating and searching in the pick applet.
  * Picking a record.
  * Data Manipulation Methods are not tested but expected to work if the Siebel Tools customization allows them.

Currently, the pure association applet is not tested with the current solution (v.1.1.0). Also, the quite rare situation when the popup applet is opened on the top of another applet (e.g., when a new record is created in the opened pick applet). This functionality is planned to be implemented in the next versions. 

## Methods

### Popup Applet Class (n19popupApplet)

This section describes only the popup specific methods, in addition to the method mentioned here, all other methods of the class work for the popup applet, e.g. methods for searching, navigation, and data manipulations. 

#### Public Methods
* `addRecords(cb)` returns Boolean. Adds a record positioned in the association applet into the MVG applet. The name is confusing as for now only one record could be added per one call; however, it is used because of the same name used in the Siebel Tools.
* `addAllRecords(cb)` returns Boolean. Adds all record displayed in the association applet into the MVG applet. 
* `deleteRecords(cb)` returns Boolean. Deletes a record positioned in the MVG applet. The name is confusing as for now only one record could be deleted per one call; however, it is used because of the same name used in the Siebel Tools. *Note: the method is not able to delete the primary in visibility MVG, and displays the error message.*
* `deleteAllRecords(cb)` returns Boolean. Deletes all records in the MVG applet. *Note: the method is not able to delete the primary in visibility MVG, and still returns the `true` value.*
* `pickRecord()` return Boolean. Picks the record positioned in the pick applet and closes the pick applet. 

### Popup Controller Class (n19popupController)

This class is a singleton, and the instance is responsible for:
* overriding the Siebel code that displays the applet UI.
* resolving the promise and creating the popup applet instances for the popup applet. Please take into account that the external application becomes responsible for ["closing" the popup applet](#closing-the-popup-applet)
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
  * `popupAppletN19` - the instance of the popup applet class (n19popupApplet) for the instantiated MVG or pick applet.
  * `assocAppletN19` - this property is optional, and exist only for the shuttle applet - the instance of popup applet class (n19popupApplet) for the instantiated association applet.
  * `selectedRecordSet` - the output of the `getControlsRecordSet` for the `mvg` applet.
  * `availableRecordSet` - the output of the `getControlsRecordSet` for the `assoc` or `mvg` applet. 

* `_openAssocApplet(newRecordFunc, cb)` returns the same Promise as above `{appeletName, popupAppletN19}`.

#### Private Methods
* `GetPopupApplet(appletName)`. Static method. The input parameter is the Siebel Tools applet name. The method returns the instance of the Siebel applet.
* `IsPopupOpen()`. Static method. It checks if there is already instantiated popup applet, it seems we will not need this method after coming refactoring.
* `processNewPopup()`. The function that overrides the Siebel function to skip the popup applet displaying.
* `ReInitPopup()` and `reInitPopup()`. Static and class's methods. These methods restores the calling the original ProcessNewPopup function. One of these methods should be called if the user navigates to the standard Siebel view from custom view. Otherwise there is a chance that the popup applets will not be displayed. Probably in the next version the static method will be removed.

### Simple Example with Pick Applet

It instantiates the pick applet, checks the length of the record set, queries in the recordset, and picks the record.

```js
var obj = await n19helper.showPickApplet('Audit Employee Last Name', true, null);
if (obj.appletName != 'Pharma Employee Pick Applet') {
  alert('Pharma Employee Pick Applet is not created');
}
if (Object.keys(obj).length !== 2) {
  alert('obj length has not expected value - ' + Object.keys(obj).length);
}
var length = obj.popupAppletN19.getRecordSet().length;
if (length !== 10) {
  alert('The recordset length is not 10 as expected - ' + length);
}
var found = await obj.popupAppletN19.query({ 'Last Name': 'Abel' })
if (found !== 1) {
  alert('Ary on Sample DB? The recordset length is not 1 as expected - ' + found);
} else {
  obj.popupAppletN19.pickRecord();
  alert('PASSED');
 }
```

The example above and more examples with the shuttle applet could be found in the [sample PR](https://cbox.ideaportriga.lv/oleg.koleskin/n19helper/blob/master/PUBLIC/HLSCaseFormAppletPR.js):
* changing the primary in MVG field
* adding the values into MVG field, and also deleting

Disclaimer: please take into the account that the [sample PR](https://cbox.ideaportriga.lv/oleg.koleskin/n19helper/blob/master/PUBLIC/HLSCaseFormAppletPR.js) is just an example, and it doesn't implement the best approach for the implementation. Many things are skipped to keep the example simpler.

### Simple Example with Association Applet
For child applet in M:M relationship context, the `NewMethod` displays the association applet, and the `CreateRecord` creates a new record that will be associated on commit. There is a simple example of association the record using the standalone association applet.

```js
nexus.openAssocApplet((obj)=>{
  console.log(`${obj.appletName} opened`);
  const assoc = obj.popupAppletN19;
  assoc.queryByIdSync('8SIA-78SPE');
  assoc.invokeMethod('AddRecord');
});
```

This is just an example, it does not check if the record in found in the association applet or if the record is already associated. If the record is associated, the `The selected record has already been added to the list. Please add another record or close the pop-up list and continue. (SBL-DAT-00357)` error message is displayed.

### Closing the Popup Applet
Please take into the account that when the popup applet is instantiated, the external application becomes responsible for closing the popup applet. With Nexus it is possible to update another controls when the popup applet is "open", however it could bring us to data corruption as the Siebel Presentation Model for the originating applet is not updated (e.g. when IsPostChanges control is updated). Therefore the best practice is always explicitly close the popup applet, and don't update the controls on another applets when the popup applet is "open". Maybe it needs to be checked internally in the Nexus code.

The popup could be implicitly or explicitly closed:
* When the external application explicitly "closes" the instantiated popup applet. It is safer to do before any server involved actions, e.g. the committing the parent record; otherwise, the server could be confused and return the error. 
* When the external application explicitly "opens" another popup applet.
* When the external application calls some action that causes the implicit closing the applet, e.g. navigating to another record. However, in such scenario, the external application could assume that the popup applet still instantiated that does not make any sense when a record is changed. But the external application still has references to the instantiated Nexus19 class, and this instance still has the references to the instances of the corresponding Siebel Presentation Model and Siebel Applet. However it doesn't work as expected if the applet was already closed, e.g. `GetControls` returns `null`. It is not clear now if it is going to be an issue and if we need to handle it. Therefore no changes at this moment, but the following could be done:
  * pm.AttachNotificationHandler for generic notifications (consts.get('SWE_PROP_BC_NOTI_GENERIC')) of the ClosePopup type (consts.get('SWE_PROP_NOTI_TYPE')). Not a good option, as we need to reattach this notification handler when the instance of the Siebel Presentation Model is destroyed. The same applies if we add method for the InvokeMethpd to handle the CloseApplet.
  * Override SiebelApp.S_App.BusComp.prototype.HandleServerNotifications (called from the `Ct` function) or SiebelApp.S_App.constructor.prototype.DelegateResponse to check if there is a JSSPropertySet in childArray: where propArray has type is equal to ClosePopup.

### [Home](Home)