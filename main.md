## Form and List Applets.
The difference between the list and form applets from Nexus19 point of view:
* In sample Nexus Default PR we still have to call 
* We are not aware of the required controls (list columns) on the list applet, as for now 
* Some methods make sense only for list applets, e.g. GotoNextSet, GotoPreviousSet, PositionOnRow. 

## Methods
This section does not describe all methods that could be found in the source code.
Some methods existing in code were added for testing/investigation purposes and could be removed in the next version.  

### Public Methods
* `canInvokeMethod(method)` - return true if an asked method could be executed, used privately and publicly.

### Private Methods
* `_getControl(name)` - returns the instance of the control by the Control Name as specified in the Siebel Tools.
* `_returnControls()` - returns the object with the instances of the controls (a key is the Control Name).
* `_isSkipControl(type)` - used internally when a list of controls is beautified for returning to the external application, and allows to skip the controls that are not interesting to the external application, e.g. the buttons or plain text.

