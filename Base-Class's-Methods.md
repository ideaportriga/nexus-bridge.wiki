## Approach to get the state of Siebel Presentation Model
There are several ways to get the output of Siebel Presentation Model in the external application:
* Using the `getControls()`, `getRecordSet()` or `getRawRecordSet()`, `getSelection()`, and `getCurrentRecord(raw)`  . This is quite an awkward approach that required a lot of coding in the external application. It is currently not used, and probably some of these functions are going to be removed or converted to private methods in the next version.
* `getStaticLOV(name)` and `getCurrentRecordModel(controls)`. This approach requires less code in the external application, as getCurrentRecordModel returns the values and the attributes of the control in one object, and it also accepts the template object with the names of the controls to be returned. This approach is still not the best, therefore the future changes are possible.

Both approaches should call the `getDynamicLOV(name)` to get the available values for the dynamic picklists. 

We are still looking for the best approach to consume the Siebel Presentation Model by the external application; therefore, the exact output of the methods used in both approaches could be changed in the next version. There are also talks to consider the implementation of the publish/subscribe pattern to notify the subscribers about changes in Siebel Presentation Model.

## Methods
This section does not describe all methods that could be found in the source code.
Some methods existing in code were added for testing/investigation purposes and could be removed in the next version.  

### Public Methods

#### Generic Methods
The generic methods are mainly used to get the state of the Presentation Model and they are **highly likely** to be changed in the next version:
* `canInvokeMethod(method)` - returns true if an asked method could be executed, used privately and publicly.
* `getControls()` - returns the beautified object of the controls with their dynamic and static properties, the list should be regenerated when the Siebel Presentation Model is changed because of the possible change of the dynamic properties.
* `getRecordSet()` and `getRawRecordSet()` - return the current set of records fetched from the server, both returns the same record set, however the `getRawRecordSet` method returns not formatted values and also the row id value.
* `getSelection()` - returns the index of the currently selected record in the recordset. 
* `getCurrentRecord(raw)` - returns the currently selected record, if the raw input parameter is true, the raw record set is returned.
* `getDynamicLOV(controlName)` - returns the available displayed values for the dynamic picklist associated to the given control. 
* `getStaticLOV(controlName)` - returns the available displayed values for the static picklist associated to the given control.
* `getRowListRowCount()` and `getNumRows()` - makes sense only for the list applet, returns the amount of the records that the list applet could displayed (as specified in the Siebel Tools) and the amount of the record currently visible in the list applet.
* `getCurrentRecordModel(controls)` - returns the values and the attributes of the control in one object, and it also accepts the template object with the names of the controls to be returned. 

#### Navigation Methods
* `nextRecord()` - moves the selection to the next record in the record set, if needed a record is fetched from the server.
* `nextRecordSet()` - makes sense only for the list applet. Gets the next record set.
* `positionOnRow(index)` - makes sense only for the list applet. Position the selection on the specified row in the list applet. 
* `prevRecord()` - moves the selection to the previous record in the record set.
* `prevRecordSet()` - makes sense only for list applet.
* `drilldown(controlName)` - makes sense only for list applet (in Siebel drilldown could be also on the form applets, but current helper version does not support that)
* `gotoView(targetViewName, targetAppletName, id)` - takes the user to another Siebel view with setting the context by the id.

#### Searching
Read [here](query)

#### Data Manipulations Methods
* `newRecord(cb)` and `newRecordSync()`
* `writeRecord(cb)` and `writeRecordSync()`
* `deleteRecordSync()`
* `setControlValue(name, value)`

### Private Methods
* `_getControl(name)` - returns the instance of the control by the Control Name as specified in the Siebel Tools.
* `_returnControls()` - returns the object with the instances of the controls (a key is the Control Name).
* `_isSkipControl(type)` - used internally when a list of controls is beautified for returning to the external application and allows to skip the controls that are not interesting to the external application, e.g. the buttons or plain text.
* `_isRequired(inputName)` - checks the array created in the constructor and returns the true if the specified input name is found in the array, for the list applet the returned value is always false.
* `_getStaticLOV(arr)` - used internally when a list of controls is beautified for returning to the external application and converts the complicated Siebel output in more understandable.
* `_setActiveControl(name)` - sets the active control on the applet (used in the function that instantiates the popup applet).
* `_navigate(method)` - this is just a wrapper for the InvokeMethod method of the Siebel Presentation Model. Internally checks if the method could be invoked, and returns false if the method is not allowed to invoke. This function is invoked by the public navigation methods (nextRecord, prevRecord)
* `_getValueForControl(controlUiType, value)` - handles the differences in the formats between the external application and Siebel; for now, it changes only the checkboxes values true/false > Y/N. Not clear do we need to support setting the null for the checkboxes. In the next version, maybe we will need to handle dates, numbers, and phone formats. Called by the `setControlValue(name, value)` and `query(obj, cb)`  methods.
* `_getControlValue()` - does opposite conversion to the `_getValueForControl` function. Called in `getCurrentRecordModel`.
* `_getFieldToControlsMap(controls)` - the private method that is intended to support the demo in which coexist the Siebel applet and the custom rendered applet. 
