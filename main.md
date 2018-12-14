## Form and List Applets.
The difference between the list and form applets from Nexus19 point of view:
* In sample Nexus Default List Applet PR we still have to call the methods of the superclass, ShowUI, BindEvents, and BindData.
* We are not aware of the required controls (list columns) on the list applet. For now, the required property cannot be found in the Presentation Model. For the form applet, we get the required properties from server rendered HTML in the constructor of the helper class.
* Some methods make sense only for the list applets, e.g. GotoNextSet, GotoPreviousSet, PositionOnRow. 

## Main Control Attributes
This section describes some prominent attributes of the control: 
* `name` - as in the Siebel Tools.
* `input name` - as in DOM, exampe `<input type="text" name="s_2_1_2_0"`, usually the value matches to `/^s(_\d\d?)+$/`.
* `label` - the caption as specified in the Siebel Tools (translatable, depending on the application language).
* `required` - see about about explanation about required.
* `staticPick` - true when  `staticLOV`, 'lovs'
* `boundedPick` and `pickApplet` allows to find if a list a dynamic.
* `isPostChanges` - true when the underlying field has the Immediate Post Changes attribute. In case of the update the control that has the value of this property is true, the Presentation Model is changed.
* `fieldName`
* `readonly`
Currently there 

## Approach to Get the Siebel Presentation Model
There are several ways
* ``


There are talks to consider the implementation of the publish/subscribe pattern to notify the subscribers about changes in Siebel Presentation Model.

## Methods
This section does not describe all methods that could be found in the source code.
Some methods existing in code were added for testing/investigation purposes and could be removed in the next version.  

### Public Methods

#### Common Methods

* `canInvokeMethod(method)` - returns true if an asked method could be executed, used privately and publicly.
* `getControls()` - returns the beautified object of the controls with their dynamic and static properties, the list should be regenerated in case of changing the Siebel Presentation Model.

#### Naviagtion

#### Searching

#### Data Manipulations

### Private Methods
* `_getControl(name)` - returns the instance of the control by the Control Name as specified in the Siebel Tools.
* `_returnControls()` - returns the object with the instances of the controls (a key is the Control Name).
* `_isSkipControl(type)` - used internally when a list of controls is beautified for returning to the external application and allows to skip the controls that are not interesting to the external application, e.g. the buttons or plain text.
* `_isRequired(inputName)` - checks the array created in the constructor and returns the true if the specified input name is found in the array, for the list applet the returned value is always false.
* `_getStaticLOV(arr)` - used internally when a list of controls is beautified for returning to the external application and converts the complicated Siebel output in more understandable.
* `_setActiveControl(name)` - sets the active control on the applet (used in the function that instantiates the popup applet).


