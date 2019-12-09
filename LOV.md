Methods that could be used to get the available values of the picklist:

* `getDynamicLOV(controlName)` - returns the available values for the dynamic picklist associated to the control. The Nexus Bridge puts the warning in the console when the method is called for not correct control. It doesn't return the currently selected value.

* `getStaticLOV(controlName)` - returns the available values for the static picklist associated to the control. If this method doesn't return values when there are no records displayed, set the value of the `HTML Type` control property to `Text` in the Tools. The Nexus Bridge puts the warning in the console when the method is called for not correct control.

* `getLOV(controlName)` - the wrapper method that checks the type of the control and calls `getDynamicLOV` or `getStaticLOV`. In the case of misconfiguration, it assumes that the LOV is dynamic.

* use `getStaticLOV` when the `staticPick` control attribute is true. also possible to check the value returned by the `isStatic(control)`.
* use `getDynamicLOV` when the control's `uiType` is JComboBox and `staticPick` is false; also possible to check the value returned by the `isDynamic(control)`.
