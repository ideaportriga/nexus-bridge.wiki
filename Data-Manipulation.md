All data manipulation methods could change the state of the presentation model.
* `newRecord(cb)` returns the Promise. The optional input parameter is a callback function. Calls the `CreateRecord` method.
* `newRecordSync()`. Calls the `CreateRecord` method.
* `writeRecord(cb, cberr)` returns the Promise. There are two optional input parameters:
  * cb - function to be executed if the writing the record was successful.
  * cberr - function to be executed if the writing the record was not successful.
* `writeRecordSync()`
* `undoRecordSync()`
* `deleteRecordSync(skipConfirmDialog)`. Optional input parameter skips the Siebel confirmation dialog.
* `setControlValue(name, value)` method that updates the "shadowed" control to trigger the update the instance of the business component. If the field has the Immediate Post Change property set in the Siebel Tools, the message is sent to the server, and the presentation model could be changed. 


    * `invokeMethod(method)` - returns true if an asked method was successfully executed. Before the actual invocation, it also calls the `canInvokeMethod`, and if the method could not be called, it returns false.  
    * `savePref(name, value)` - saves the value into the user spf-file as the `name` property. The stored value could be retrieved by `readPref(name)`. The stored value is bounded to the current view and the current applet.
    * `sort(controlName, isAscending)` - makes sense only for list applet, otherwise the `false` returned. The control (list columns) name should be valid and should not display the calculated field.


