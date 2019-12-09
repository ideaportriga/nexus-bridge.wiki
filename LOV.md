* `getDynamicLOV(controlName)` - returns the available displayed values for the dynamic picklist associated to the given control. The Nexus Bridge puts the warning in the console when the method is called for not correct control. Take into account that the method doesn't return the currently selected value.

* `getStaticLOV(controlName)` - returns the available displayed values for the static picklist associated to the given control. If this method doesn't return values when there are no records displayed, for example, when called after query that did not return any values, set the value of the `HTML Type` control property to `Text` in the Siebel Tools. The Nexus Bridge puts the warning in the console when the method is called for not correct control.

* `getLOV(controlName)` - the wrapper method that checks the type of the control and calls `getDynamicLOV` or `getStaticLOV`. In the case of misconfiguration, assumes the dynamic LOV path.


### When to use `getStaticLOV` and `getDynamicLOV`

* use `getStaticLOV` when the control's `staticPick` is true; also possible to check the value returned by the `isStatic(control)`.
* use `getDynamicLOV` when the control's `uiType` is JComboBox and `staticPick` is false; also possible to check the value returned by the `isDynamic(control)`.

There is also the `getLOV(controlName)` method that checks the type of the control and calls internally `getStaticLOV` or `getDynamicLOV`



* `boundedPick` - it is a bit confusing, but most of the Siebel controls have the value of this property - `true`. Therefore to identify if the control has associated dynamic picklist (it means the available values could be different depending on the record) we need to check the control UI type - JComboBox, Pick, or MVG. Static. For controls with the associated dynamic pick, the `getDynamicLOV` method should be called whenever the values need to be displayed for selection. 
