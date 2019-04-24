### [Home](Home)

## Methods
This section does not describe all methods that could be found in the source code.
Some methods existing in code were added for testing/investigation purposes and could be removed in the next version.  

### Public Methods

#### Generic Methods
The generic methods are mainly used to get the state of the Presentation Model, and they are **highly likely** to be changed in the next version:
* `canInvokeMethod(method)` - returns true if an asked method could be executed, used privately and publicly. *Do not always rely only on the result of the `canInvokeMethod` method, for instance, the return value for the `ExecuteQuery` method always `true` even if the business component not in the query mode. The similar for the `NewQuery` and `DeleteRecord` methods.*
* `invokeMethod(method)` - returns true if an asked method was successfully executed. Before the actual invocation, it also calls the `canInvokeMethod`, and if the method could not be called, it returns false.  
* `getControls()` - returns the beautified object of the controls with their dynamic and static properties, the list should be regenerated when the Siebel Presentation Model is changed because of the possible change of the dynamic properties.
* `getRecordSet()` and `getRawRecordSet()` - return the current set of records displayed in the applet, both return the same record set, however the `getRawRecordSet` method returns not formatted values and also always returns the row id value; in the same time `getRecordSet` returns the Id value just for the form applets(?). When the list applet is displayed on the view, the methods return the records displayed in the list applet even if the methods are called for the form applet (if the form and the list applets are based on the same business component). Both methods accept the optional input Boolean parameter, when this parameter is true, the deep copy of the recordset is returned and each object has the `_indx` property (the index in the returned array). *Note: `getRecordSet` returns one empty record in the query mode.*
* `getControlsRecordSet()` - the same as `getRecordSet()`, but the objects' keys are controls names (not fields names). Convert the values and always returns the `Id` value.
* `getSelection()` - returns the zero-based index of the currently selected record; if no records, it returns -1. Please pay attention that the returned value doesn't correspond to the record index in the recordset fetched from the server:
  * If the current view is a typical list view (where the list and form applet are based on the same business component), the getSelection method for both applets returns the zero-based index of the record selected in the list applet, e.g. if the recordset fetched to 91st record, and this 91st record is displayed in the list applet on the first row and this first record is highlighted => the getSelection method returns **0** for both applets. If the second row is highlighted => the getSelection method returns **1** for both applets.
  * If the current view is a typical detail view (where the form applet is based on the parent business component, and the list applet is based on the child business component), the getSelection for the parent form applet always returns 0.   
* `getCurrentRecord(raw)` - returns the currently selected record, if the raw input parameter is true, the raw recordset is returned.
* `getDynamicLOV(controlName)` - returns the available displayed values for the dynamic picklist associated to the given control. Be careful, as for the first invocation it could return values also for the static control (the first extra value is the name of the picklist); the further calls return empty data. When you are using the not production build, the Nexus Bridge puts the warning in the console when the method is called for not correct control.
* `getStaticLOV(controlName)` - returns the available displayed values for the static picklist associated to the given control. If this method doesn't return values when there are no records displayed, for example, when called after query that did not return any values, set the value of the `HTML Type` control property to `Text` in the Siebel Tools. When you are using the not production build, the Nexus Bridge puts the warning in the console when the method is called for not correct control.
* `getLOV(controlName)` - the wrapper method that checks the type of the control and calls `getDynamicLOV` or `getStaticLOV`. In the case of misconfigurations, assumes the dynamic LOV path.
* `getRowListRowCount()` - returns the amount of the records that the list applet could display (as specified in the Siebel Tools - HTML Number of Rows or default value is taken when the property does not have a value). Could be changed by clicking the Show More/Show Less. For form applets, the returned value is always 1.
* `getNumRows()` - returns the total amount of the records currently fetched from the server. 
* `getCurrentRecordModel(controls, methods)` - returns the *converted* values and the attributes of the controls for the current record in one object, and it also accepts the template object with the names of the controls to be returned. The `methods` input parameter is optional, and contains the object where keys are the methods names; if this parameter is passed, the `getCurrentRecordModel` sets the boolean value for each key that indicates if the method could be invoked. If the falsy JS value is given (false, null, etc.), all available methods/controls will be returned. Send the empty literal object {} to avoid the calculations. The state returned in the `controls` object:
  * 0 - No records displayed
  * 1 - Record is being created
  * 2 - Record is being edited
  * 3 - Is in query mode. The `id` key in the `controls` object stores the `row id` of the record that was selected before entering the query mode (REMOVED).
  * 4 - Record is displayed
  * 5 - Record is read-only
The input parameters are modified by reference, it does not match the good practices, but it seems it is performance wise when the objects are directly bound to UI.
* `savePref(name, value)` - saves the value into the user spf-file as the `name` property. The stored value could be retrieved by `readPref(name)`. The stored value is bounded to the current view and the current applet.
* `sort(controlName, isAscending)` - makes sense only for list applet, otherwise the `false` returned. The control (list columns) name should be valid and should not display the calculated field.
* `getPaginationInfo()` returns `{ start, end, total, hasMore, current }`

##### Potentially Useful Siebel Presentation Model Methods and Properties

* `ExecuteMethod("GetWSStartRowNum")` - returns the index in the recordset of the first record displayed in the list applet. If there is a typical list view (the list and form applets are on the same business component), the returned value could be different when called for the list and the form applet (depending on the amount of the rows displayed in the list applet). 
* `Get("GetWSEndRowNum")` - returns the index in the recordset of the first record displayed in the list applet. If there is a typical list view (the list and form applets are on the same business component), the returned value could be different when called for the list and the form applet (depending on the amount of the rows displayed in the list applet). 
* `Get("IsNumRowsKnown")` - returns Boolean; true if all records were fetched from the server. 

So basically the structure of Siebel Row Counter: **41 - 50 of 50+**
```js
  `${pm.ExecuteMethod("GetWSStartRowNum")} - ${pm.Get("GetWSEndRowNum")} of ${getNumRows()}${pm.Get("IsNumRowsKnown") ? '' : '+'} `
```

#### Navigation Methods
* `nextRecord()` - moves the selection to the next record in the recordset, if needed, a record is fetched from the server.
* `nextRecordSet()` - makes sense only for the list applet. Gets the next recordset. It wraps the method `GotoNextSet` of the Siebel Presentation Model that returns undefined in 16.0, and true/false in 16.19.
* `positionOnRow(index, keys)` - makes sense only for the list applet. The input parameter is the zero-based index of the list applet row. Position the selection on the specified row in the list applet (it is not supposed to scroll the list applet, just to change the highlighted row in the list applet). Returns true if the positioning was successful. It is possible to position on the already selected record, and it triggers the server call and returns true.  Note that, for now, the `positionOnRow` method could return false if a picklist field is focused (in other words when `applet.GetActiveControl()` returns truthy value, it is safer to set it to null before calling this method; so maybe it should be handled inside the helper class?). `keys` is the optional object {ctrlKey, shiftKey} to allow several records selection. All records could be selected by `invokeMethod('SelectAll')` 
* `prevRecord()` - moves the selection to the previous record in the recordset. It works only for the form applets; for the list applets, the `positionOnRow` should be used.
* `prevRecordSet()` - makes sense only for list applet.

Note: The `HTML Number Of Rows` property of the list applet allows to change the default amount of the rows that list applet displays. So to minimize the need for the scrolling the value of this property could be set to the higher value (e.g. 50).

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
* `setControlValue(name, value)` method that updates the "shadowed" control to trigger the update the instance of the business component. If the field has the Immediate Post Change property set in the Siebel Tools, the message is sent to the server, and the presentation model could be changed. There is also the private method `_setFieldValue` that works a little bit different (see below). 

### Private Methods
* `_getControl(name)` - returns the instance of the control by the control name as specified in the Siebel Tools.
* `_returnControls()` - returns the object with the instances of the controls (a key is the Control Name as in the Siebel Tools). The Nexus Bridge calls the different applet's methods depending on the applet type (form/list):
  * **Form**. The Nexus Bridge calls the `GetControls` method.
  * **List**. The Nexus Bridge calls the `GetListOfColumns` method. It returns only the list columns. The `GetControls` works also for the list applets, and it returns the list columns returned by the `GetListOfColumns` method **+** the controls specified on the list applet.  
* `_isSkipControl(type)` - used internally when a list of controls is beautified for returning to the external application and allows to skip the controls that are not interesting to the external application, e.g., the buttons or plain text.
* `_isRequired(inputName)` - checks the array created in the constructor and returns the true if the specified input name is found in the array, for the list applet the returned value is always false.
* `_getStaticLOV(arr)` - used internally when a list of controls is beautified for returning to the external application and converts the complicated Siebel output in more understandable.
* `_setActiveControl(name)` - sets the active control on the applet (used in the function that instantiates the popup applet).
* `_navigate(method)` - this is just a wrapper for the InvokeMethod method of the Siebel Presentation Model. Internally checks if the method could be invoked, and returns false if the method is not allowed to invoke. This function is invoked by the public navigation methods (nextRecord, prevRecord, etc.)
* `_getSiebelValue(value, uiType, displayFormat)` - handles the differences in the formats between JS and Siebel; for now, it converts the checkboxes values true/false > Y/N and optionally the date/datetimes values (if an instance of the class was created with the `convertDates` option). Not clear if Nexus needs to support setting the null for the checkboxes (right now, we are following the same approach as in Siebel Open UI, when checkbox cannot be nullified). In the next version, nexus optionally handles numbers, and phone formats. Called by the `setControlValue(name, value)` and `query(obj, cb)`  methods; date and datetime values are not converted for the `query` method. 
* `_getJSValue()` - does opposite conversion to the `_getSiebelValue` function. Called in `getCurrentRecordModel`.
* `_getFieldToControlsMap(controls)` - the private method that is intended to support the demo in which coexist the Siebel applet and the custom rendered applet. 
* `_retrieveData(amount)`. Fetched the asked amount of records and returns the object with two values - boolean if there are more records, and the combined *raw* recordset with the asked amount of the records (the actually returned amount could be different depending on the amount of the available records, and fetch size. It doesn't care about the initial positioning of the cursor, so the calling procedure should set the cursor explicitly. It is not clear if this method is going to survive in the next version, at least its signature will be changed, for now, it is used to support the Kanban demo. It is preferable and easier to increase the value of the `HTML Number Of Rows` applet property.
* `_setFieldValue(name, value)`. It sets the control value by using the `SetControlValueByName` applet method and immediately calls the WriteRecord. The returned value is true/false. This method works a little bit different than `setControlValue`, e.g. trying to set the invalid value for the field based on the bounded picklist, the Siebel error will be thrown (when WriteRecord is called); the `setControlValue` silently returns the false. The `setControlValue` preferably should be used to update the Siebel Data, as `_setFieldValue` is a temporary method and probably will be removed in the next versions.
* `getFieldToControlMap` - returns the object where the keys are the fields names, and the values are controls names; the created object is cached into the `fieldToControlMap` property of the class.

### [Home](Home)