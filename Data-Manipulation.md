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
