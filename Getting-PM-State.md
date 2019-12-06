The methods that could be used to understand the current PM state and what could be done:

* `canInvokeMethod(method)` - returns true if an asked method could be executed.

* `getControls()` - returns the beautified object of the controls with their dynamic and static attributes, the list should be regenerated when the Siebel Presentation Model is changed because of the possible change of the dynamic properties.

* `getRecordSet(addRecordIndex)` and `getRawRecordSet(addRecordIndex)` - return the current set of records displayed in the applet (always copy and also return the Id value). The `getRawRecordSet` method returns not formatted values, the `getRecordSet` returns formatted values. When the list applet is displayed on the view, the methods return the records displayed in the list applet even if the methods are called for the form applet (if the form and the list applets are based on the same business component). If the optional parameter `addRecordIndex` has truthy value, the output contains the zero-based index of the record (`_indx`). *Note: `getRecordSet` returns one empty record in the query mode.*

* `getControlsRecordSet(addRecordIndex)` - the same as `getRecordSet(addRecordIndex)`, but the objects' keys are controls' names (not fields' names as in the output of the `getRecordSet` method). The method converts the values and always returns the `Id` value.

* `getSelection()` - returns the zero-based index of the currently selected record; if no records, it returns -1. Please pay attention that the returned value doesn't correspond to the record index in the recordset fetched from the server:
  * If the current view is a typical list view (where the list and form applet are based on the same business component), the `getSelection` method for both applets returns the zero-based index of the record selected in the list applet, e.g. if the recordset fetched to 91st record, and this 91st record is displayed in the list applet on the first row and this first record is highlighted => the getSelection method returns **0** for both applets. If the second row is highlighted => the getSelection method returns **1** for both applets.
  * If the current view is a typical detail view (where the form applet is based on the parent business component, and the list applet is based on the child business component), the getSelection for the parent form applet always returns 0.   

* `getCurrentRecord(raw)` - returns the currently selected record, if the `raw` input parameter is true, the raw recordset is returned.

* `getDynamicLOV(controlName)` - returns the available displayed values for the dynamic picklist associated to the given control. The Nexus Bridge puts the warning in the console when the method is called for not correct control. Take into account that the method doesn't return the currently selected value.

* `getStaticLOV(controlName)` - returns the available displayed values for the static picklist associated to the given control. If this method doesn't return values when there are no records displayed, for example, when called after query that did not return any values, set the value of the `HTML Type` control property to `Text` in the Siebel Tools. The Nexus Bridge puts the warning in the console when the method is called for not correct control.

* `getLOV(controlName)` - the wrapper method that checks the type of the control and calls `getDynamicLOV` or `getStaticLOV`. In the case of misconfiguration, assumes the dynamic LOV path.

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

* `getPaginationInfo()` returns `{ start, end, total, hasMore, current }`
