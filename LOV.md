
### When to use `getStaticLOV` and `getDynamicLOV`

* use `getStaticLOV` when the control's `staticPick` is true; also possible to check the value returned by the `isStatic(control)`.
* use `getDynamicLOV` when the control's `uiType` is JComboBox and `staticPick` is false; also possible to check the value returned by the `isDynamic(control)`.

There is also the `getLOV(controlName)` method that checks the type of the control and calls internally `getStaticLOV` or `getDynamicLOV`



* `boundedPick` - it is a bit confusing, but most of the Siebel controls have the value of this property - `true`. Therefore to identify if the control has associated dynamic picklist (it means the available values could be different depending on the record) we need to check the control UI type - JComboBox, Pick, or MVG. Static. For controls with the associated dynamic pick, the `getDynamicLOV` method should be called whenever the values need to be displayed for selection. 
