#### Navigation Methods

* `nextRecord()` - moves the selection to the next record in the recordset, if needed, a record is fetched from the server.

* `nextRecordSet()` - makes sense only for the list applet. Gets the next recordset. 

* `positionOnRow(index, keys, skipIfAlreadyPositioned)` - makes sense only for the list applet. The first input parameter is the zero-based index of the list applet row. Position the selection on the specified row in the list applet (it is not supposed to scroll the list applet, just to change the highlighted row in the list applet). Returns true if the positioning was successful. It is possible to position on the already selected record, and it triggers the server call and returns true.  Note that, for now, the `positionOnRow` method could return false if a picklist field is focused (in other words when `applet.GetActiveControl()` returns truthy value, it is safer to set it to null before calling this method; so maybe it should be handled inside the helper class?). `keys` is the optional object {ctrlKey, shiftKey} to allow several records selection. All records could be selected by `invokeMethod('SelectAll')`. The third parameter `skipIfAlreadyPositioned` allows to do not call the Siebel method if the cursor is already positioned on the same row (as it calls the server anyway).
* `prevRecord()` - moves the selection to the previous record in the recordset. It works only for the form applets; for the list applets, the `positionOnRow` should be used.
* `prevRecordSet()` - makes sense only for list applet. Gets the previous recordset. 

Note: The `HTML Number Of Rows` property of the list applet object in the Allow allows to change the default amount of the rows that list applet displays. To reduce the amount of scrolls, the value of this property could be set to the higher value (e.g. 50). However from other side
