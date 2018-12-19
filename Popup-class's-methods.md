# Popup
The popup applets are supported by the separate class n19popup that intended to be instantiated only once (singleton). The ProcessNewPopup Siebel function is reimplemented in order to not create the applet in the DOM, but keep creating the PM/PR instances. Even if we skip displaying the modal window, the Siebel limitation that currently could be accessible only one popup is still in place. When the external application asks the Nexus19 to instantiate the popup applet, the Nexus19 will check if the instance of another applet exists; and if the instance is found, it will be forced to close.

When the instance of the helper class is created for the not popup applet, this instance checks if an instance of the n19popup class already exists and creates this instance if it does not exist yet. Therefore, several instances of the main helper class (n19helper) could exist, but they all operate only with one instance of the helper popup class (n19popup). 

## Overview
The current solution was tested with pick applets and shuttle applets. The tested functionality:
* Shuttle Applets (as it contains from two applets, the two instances of the helper class are created on instantiating the applet)
  * Navigating and searching in the association and MVG applets.
  * Adding a record into the multi-value group, and deleting a record from the group.
  * Setting the value of the SSA Primary Field (using the regular SetControlValue method)
  * Another Data Manipulation Methods in both applets are not tested but expected to work if the Siebel Tools customization allows them. 
* Pick Applets
  * Navigating and searching in the pick applet.
  * Picking a record.
  * Data Manipulation Methods are not tested but expected to work if the Siebel Tools customization allows them.

Currently, the pure association applet is not tested with the current solution (v.1.0.0). Also, the quite rare situation when the popup applet is opened on the top of another applet (e.g. when a new record is created in the opened pick applet). This functionality is planned to be implemented in the next versions. 

## Definitions
Currently, the Nexus distinguishes the two types of the Siebel applets:
* Standard or regular applet - the applets displayed on the Siebel view, currently supported form and list applets. From the Nexus's point of view, the difference between them is minimal, and they could be managed by the same class. 
* Popup applets - currently supported pick and shuttle applets. 

## Future Refactoring
A new class is going to be created to distinguish the instances of the regular applets (form and list applets placed on the Siebel view) and the popup applets. 

So n19helper class in the next version could be split into two different classes:
* Base Applet class that contains the methods for the standard applet.
* Popup Applet class that extends the Base Applet class and have the popup specific methods that intended to be invoked on the instance of the popup applet, for now, addRecords, deleteRecords, and PickRecord only.

Also the ability to support the opening a popup applet on the top of another already popup applet could bring us to some changes in the signature of the methods.

## Methods

### Main Helper Class (n19helper)

This section describes only the popup specific methods, in addition to the method mentioned here, all other methods of the class work for the popup applet, e.g. methods for searching, navigation, and data manipulations. 

#### Public Methods
* `addRecords(cb)` returns Boolean. Adds a record positioned in the association applet into the MVG applet. Should be called for the instance of the popup applet. The name is confusing as for now only one record could be added per one call, however, it is used because of the same name used in the Siebel Tools.
* `deleteRecords(cb)` returns Boolean. Deletes a record position in the MVG applet. Should be called for the instance of popup applet. The name is confusing as for now only one record could be deleted per one call, however, it is used because of the same name used in the Siebel Tools.
* `pickRecord()` return Boolean. Picks the record positioned in the pick applet and closes the pick applet. Should be called for the instance of the popup applet.
* `showMvgApplet(name, hide, cb)` returns Promise. Instantiates the shuttle applet. Should be called for the instance of the standard applet. The input parameters:
  * `name` - the name of the control that has the associated popup applet. The name as in the Siebel Tools on the applet definition.
  * `hide` - optional boolean parameter. If the value is true, the popup applet will not be created into DOM. 
  * `cb` - optional parameter, the function to be executed when a popup applet is instantiated. 

* `showPickApplet(name, hide, cb)` returns Promise. Instantiates the pick applet. The input/output parameters the same as for the showMvgApplet method. Should be called for the instance of the standard applet

* When the promise is resolved, it returns an object with the following properties:
  * `appletName` - the Siebel Tools name of the instantiated applet.
  * `popupAppletN19` - the instance of the helper class (n19helper) for the instantiated applet.
  * `assocAppletN19` - this property is optional, and exist only for the shuttle applet - the instance of the helper class for the instantiated association applet.

#### Private Methods
* `_showPopupApplet(name, hide, cb)` returns Promise. This method is not intended to be called externally, as it is called by the `showMvgApplet` and `showPickApplet` methods.

### Popup Class (n19popup)

This class is a singleton, and the instance is responsible for:
* overriding the Siebel code that creates the applet UI
* resolving the promise and if instantiating the helper classes for the popup applet. 
* "closing" the previously opened popup applet first if another popup applet is opening. Actually, it is not closing, but destroying the instance of the applet. 

None of the methods are supposed to be called from the external application. The public methods of these class are expected to be called only from the instance of the helper class.

#### Public Methods
* `canOpenPopup()` returns Boolean. Checks if the instantiation of the popup applet is in progress. 
* `showPopupApplet(hide, cb, pm)` return Promise. This method instantiates the popup applet. Depending on the value of the hide parameter takes the Siebel flow when the popup applet is created in DOM or the modified flow when the popup applet is not created in DOM. The optional parameter cb is the function to be executed when a Promise is resolved. 

#### Private Methods
* `closePopupApplet(applet)`. The input parameter is the instance of the applet. It is used internally to close the previously instantiated popup applet if another popup applet needs to be instantiated.
* `getPopupApplet(appletName)`. The input parameter is the Siebel Tools applet name. Returns the instance of the applet PM.
* `getPopupAppletPM(appletName)`. The input parameter is the Siebel Tools applet name. Returns the instance of the applet. 
* `isPopupOpen()`. It checks if there is already instantiated popup applet, it seems we will not need this method after coming refactoring.
* `processNewPopup()`. The function that overrides the Siebel function to skip the popup applet creation in DOM.
* `reInitPopup()`. This method restores the calling the original ProcessNewPopup function.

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

Disclaimer: please take into the account that the [sample PR](https://cbox.ideaportriga.lv/oleg.koleskin/n19helper/blob/master/PUBLIC/HLSCaseFormAppletPR.js) is just an example, and it doesn't implements the best approach for the implementation. Many things are skipped to keep the example simplier.