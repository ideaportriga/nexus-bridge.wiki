Class name `N19baseApplet`:

##### [Getting PM State](Getting-PM-State)

##### [Navigation](Navigation)

##### [Query](Query)

##### [Data Manipulations](Data-Manipulation)

##### [LOV](LOV)

##### [Change Records](change-records)

##### Misc

* `invokeMethod(method)` - returns true if an asked method was successfully executed. Before the actual invocation, it also calls the `canInvokeMethod`, and if the method could not be called, it returns false.  
* `savePref(name, value)` - saves the value into the user spf-file as the `name` property. The stored value could be retrieved by `readPref(name)`. The stored value is bounded to the current view and the current applet.
* `sort(controlName, isAscending)` - makes sense only for list applet, otherwise the `false` returned. The control (list columns) name should be valid and should not display the calculated field.

