* `invokeMethod(method)` - returns true if an asked method was successfully executed. Before the actual invocation, it also calls the `canInvokeMethod`, and if the method could not be called, it returns false.  
* `savePref(name, value)` - saves the value into the user spf-file as the `name` property. The stored value could be retrieved by `readPref(name)`. The stored value is bounded to the current view and the current applet.
* `sort(controlName, isAscending)` - makes sense only for list applet, otherwise the `false` returned. The control (list columns) name should be valid and should not display the calculated field.

##### Potentially Useful Siebel Presentation Model Methods and Properties

* `ExecuteMethod("GetWSStartRowNum")` - returns the index in the recordset of the first record displayed in the list applet. If there is a typical list view (the list and form applets are on the same business component), the returned value could be different when called for the list and the form applet (depending on the amount of the rows displayed in the list applet). 
* `Get("GetWSEndRowNum")` - returns the index in the recordset of the first record displayed in the list applet. If there is a typical list view (the list and form applets are on the same business component), the returned value could be different when called for the list and the form applet (depending on the amount of the rows displayed in the list applet). 
* `Get("IsNumRowsKnown")` - returns Boolean; true if all records were fetched from the server. 

So basically the structure of Siebel Row Counter: **41 - 50 of 50+**
```js
  `${pm.ExecuteMethod("GetWSStartRowNum")} - ${pm.Get("GetWSEndRowNum")} of ${getNumRows()}${pm.Get("IsNumRowsKnown") ? '' : '+'} `
```

### Getting the State

### [Navigation](Navigation)

#### Search Methods
Read [here](query)

#### Data Manipulations Methods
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

### Private Methods
* `_getControl(name)` - returns the instance of the control by the control name as specified in the Siebel Tools.
* `_returnControls()` - returns the object with the instances of the controls (a key is the Control Name as in the Siebel Tools). The Nexus Bridge calls the different applet's methods depending on the applet type (form/list):
  * **Form**. The Nexus Bridge calls the `GetControls` method.
  * **List**. The Nexus Bridge calls the `GetListOfColumns` method. It returns only the list columns. The `GetControls` works also for the list applets, and it returns the list columns returned by the `GetListOfColumns` method **+** the controls specified on the list applet.  
* `_isSkipControl(type)` - used internally when a list of controls is beautified for returning to the external application and allows to skip the controls that are not interesting to the external application, e.g., the buttons or plain text.
* `_isRequired(inputName)` - checks the array created in the constructor and returns the true if the specified input name is found in the array, for the list applet the returned value is always false.
* `_setActiveControl(name)` - sets the active control on the applet (used in the function that instantiates the popup applet).
* `_navigate(method)` - this is just a wrapper for the InvokeMethod method of the Siebel Presentation Model. Internally checks if the method could be invoked, and returns false if the method is not allowed to invoke. This function is invoked by the public navigation methods (nextRecord, prevRecord, etc.)
* `_getSiebelValue(value, uiType, displayFormat)` - handles the differences in the formats between JS and Siebel; for now, it converts the checkboxes values true/false > Y/N and optionally the date/datetimes values (if an instance of the class was created with the `convertDates` option). Not clear if Nexus needs to support setting the null for the checkboxes (right now, we are following the same approach as in Siebel Open UI, when checkbox cannot be nullified). In the next version, nexus optionally handles numbers and phone formats. Called by the `setControlValue(name, value)` and `query(obj, cb)`  methods; date and datetime values are not converted for the `query` method. 
* `_getJSValue()` - does opposite conversion to the `_getSiebelValue` function. Called in `getCurrentRecordModel`.
* `_getFieldToControlsMap(controls)` - the private method that is intended to support the demo in which coexist the Siebel applet and the custom rendered applet. 
* `_retrieveData(amount)`. Fetched the asked amount of records and returns the object with two values - boolean if there are more records, and the combined *raw* recordset with the asked amount of the records (the actually returned amount could be different depending on the amount of the available records, and fetch size. It doesn't care about the initial positioning of the cursor, so the calling procedure should set the cursor explicitly. When the amount is 0, it fetches all records. It is not clear if this method is going to be kept in the next version. It is preferable and easier to increase the value of the `HTML Number Of Rows` applet property.
* `getFieldToControlMap` - returns the object where the keys are the fields names, and the values are controls names; the created object is cached into the `fieldToControlMap` property of the class.

