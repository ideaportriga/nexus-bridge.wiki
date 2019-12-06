

N19baseApplet 

#### [Getting the State](Getting-PM-State)

#### [Navigation](Navigation)

#### [Query](Query)

#### [Data Manipulations](Data-Manipulation)

#### [LOV](LOV)

#### [Change Records](change-records)


##### Misc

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
