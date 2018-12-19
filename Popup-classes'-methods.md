# Popup
The popup applets are supported by two classes:
* N19popupApplet that extends the base class.
* N19popupController that intended to be instantiated only once (singleton). The ProcessNewPopup Siebel function is reimplemented in this class to skip displaying the modal popup applet, but keep creating the PM/PR instances. 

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

Currently, the pure association applet is not tested with the current solution (v.1.1.0). Also, the quite rare situation when the popup applet is opened on the top of another applet (e.g. when a new record is created in the opened pick applet). This functionality is planned to be implemented in the next versions. 

Also the ability to support the opening a popup applet on the top of another already popup applet could bring us to some changes in the signature of the methods.

## Methods

### Main Helper Class (n19helper)

This section describes only the popup specific methods, in addition to the method mentioned here, all other methods of the class work for the popup applet, e.g. methods for searching, navigation, and data manipulations. 

#### Public Methods
* `addRecords(cb)` returns Boolean. Adds a record positioned in the association applet into the MVG applet. Should be called for the instance of the popup applet. The name is confusing as for now only one record could be added per one call, however, it is used because of the same name used in the Siebel Tools.
* `deleteRecords(cb)` returns Boolean. Deletes a record position in the MVG applet. Should be called for the instance of popup applet. The name is confusing as for now only one record could be deleted per one call, however, it is used because of the same name used in the Siebel Tools.
* `pickRecord()` return Boolean. Picks the record positioned in the pick applet and closes the pick applet. Should be called for the instance of the popup applet.
* `showPopupApplet(name, hide, cb)` returns Promise. Instantiates the shuttle applet. Should be called for the instance of the standard applet. The input parameters:
  * `name` - the name of the control that has the associated popup applet. The name as in the Siebel Tools on the applet definition.
  * `hide` - optional boolean parameter. If the value is true, the popup applet will not be created into DOM. 
  * `cb` - optional parameter, the function to be executed when a popup applet is instantiated. 

* When the promise is resolved, it returns an object with the following properties:
  * `appletName` - the Siebel Tools name of the instantiated applet.
  * `popupAppletN19` - the instance of the popup applet class (n19popupApplet) for the instantiated MVG or pick applet.
  * `assocAppletN19` - this property is optional, and exist only for the shuttle applet - the instance of popup applet class (n19popupApplet) for the instantiated association applet.

#### Private Methods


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

Disclaimer: please take into the account that the [sample PR](https://cbox.ideaportriga.lv/oleg.koleskin/n19helper/blob/master/PUBLIC/HLSCaseFormAppletPR.js) is just an example, and it doesn't implement the best approach for the implementation. Many things are skipped to keep the example simpler.