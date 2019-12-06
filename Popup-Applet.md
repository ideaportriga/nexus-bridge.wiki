### Popup Applet Class (n19popupApplet)

This section describes only the popup specific methods, in addition to the methods mentioned here, all other methods of the class work for the popup applet, e.g. methods for searching, navigation, and data manipulations. 

#### Public Methods
* `addRecords(cb)` returns Boolean. Adds a record positioned (or several selected records) in the association applet into the MVG applet. 
* `addAllRecords(cb)` returns Boolean. Adds all record displayed in the association applet into the MVG applet. 
* `deleteRecords(cb)` returns Boolean. Deletes a record positioned in the MVG applet. *Note: the method is not able to delete the primary in visibility MVG, and displays the error message.*
* `deleteAllRecords(cb)` returns Boolean. Deletes all records in the MVG applet. *Note: the method is not able to delete the primary in visibility MVG, and still returns the `true` value.*
* `pickRecord()` return Boolean. Picks the record positioned in the pick applet and closes the pick applet. 

### Simple Example with Pick Applet

It instantiates the pick applet, checks the length of the record set, queries in the recordset, and picks the record.

```js
var obj = await nexus.showPickApplet('Audit Employee Last Name', true, null);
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

The example above and more examples with the shuttle applet could be found in the `HLSCaseFormAppletPR.js`:
* changing the primary in MVG field
* adding the values into MVG field, and also deleting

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

This is just an example, it does not check if the record is found in the association applet or if the record is already associated. If the record is associated, the `The selected record has already been added to the list. Please add another record or close the pop-up list and continue. (SBL-DAT-00357)` error message is displayed. The same method could be used to associate several records at once.

### Closing the Popup Applet
Please take into the account that when the popup applet is instantiated, the external application becomes responsible for closing the popup applet. With the Nexus Bridge it is possible to update other controls when the popup applet is "open", however it could bring us to data corruption as the Siebel Presentation Model for the originating applet is not updated (e.g. when IsPostChanges control is updated). Therefore the best practice is always explicitly close the popup applet, and don't update the controls on other applets when the popup applet is "open". Maybe it needs to be checked internally in the Nexus Bridge code.

The popup could be implicitly or explicitly closed:
* When the external application explicitly "closes" the instantiated popup applet. It is safer to do before any server involved actions, e.g. the committing the parent record; otherwise, the server could be confused and return the error. 
* When the external application explicitly "opens" another popup applet.
* When the external application calls some action that causes the implicit closing the applet, e.g. navigating to another record. However, in such scenario, the external application could assume that the popup applet still instantiated that does not make any sense when a record is changed. But the external application still has references to the instantiated Nexus Bridge class, and this instance still has the references to the instances of the corresponding Siebel Presentation Model and Siebel Applet. However it doesn't work as expected if the applet was already closed, e.g. `GetControls` returns `null`. It is not clear now if it is going to be an issue and if we need to handle it. Therefore no changes at this moment, but the following could be done:
  * pm.AttachNotificationHandler for generic notifications (consts.get('SWE_PROP_BC_NOTI_GENERIC')) of the ClosePopup type (consts.get('SWE_PROP_NOTI_TYPE')). Not a good option, as we need to reattach this notification handler when the instance of the Siebel Presentation Model is destroyed. The same applies if we add the method for the InvokeMethod to handle the CloseApplet.
  * Override SiebelApp.S_App.BusComp.prototype.HandleServerNotifications (called from the `Ct` function) or SiebelApp.S_App.constructor.prototype.DelegateResponse to check if there is a JSSPropertySet in childArray: where propArray has type is equal to ClosePopup.


