### [Home](Home)

## Standard and Popup Applets
The Nexus Bridge distinguishes the two main types of the Siebel applets:
* Standard or regular applet - the applets displayed on the Siebel view, currently supported form and list applets (see below). From the Nexus's point of view, the difference between them is minimal, and they could be managed by the same class. 
* Popup applets - currently supports pick and shuttle applets. As standard applets mentioned above could be the form or the list applets, however most of the popup applets expected to be the list applets.

## Form and List Applets
The difference between the **list** and **form** applets from the Nexus Bridge perspective:
* In sample Nexus Default List Applet PR we still have to call the methods of the superclass, ShowUI, BindEvents, and BindData.
* Open UI is not aware of the required controls (list columns) on the list applet. For the form applet, we can get the required properties from server rendered HTML in the constructor of the helper class. For now, the required property cannot be found in the Presentation Model. There is the presentation model property `RequiredControl`, but it always has an empty value. Oracle advised us to use `pm.ExecuteMethod("IsRequired", control.GetName())`, however it does not work in 16.19/18.11, and still uses the always empty `RequiredControl` PM property. Oracle said the `IsRequired` is a candidate for documentation, so hopefully, it will work soon and also correctly indicate the conditionally required controls. The temporary workaround that for the list applet we could get the required controls from the definition of the business component in the Siebel Tools using the Siebel REST API, however, it does not give us the conditionally required controls.
* Some methods make sense only for the list applets, e.g., GotoNextSet, GotoPreviousSet, PositionOnRow. 
* There are some other minor distinctions that sometimes could make the difference:
  * From our current observation, the `getRecordSet` method for the form applets returns the also the `Id` even if this field is not exposed on the applet web template.
  * The output of the `GetRecordSet` PM method for the form applets could be accidentally modified, it seems no issue for the list applets. For the output of the `GetRawRecordSet` method, it could happen for both - for the form and the list applets.
  * The `GetRecordSet` method for the form applet returns not formatted values (form applet returns busComp.GetRecordSet(). list applet returns SiebelApp.S_App.ListApplet.superclass.GetRecordSet.call(this) + applet.GetFormattedFieldValue)

*This is an open question do we need to redefine the method for one applet type to get the consistent output, or do we need to stick only to one applet type - list applet.*
   
### Siebel Tree Applets
For now, when a Nexus is instantiated for the Siebel Tree Applet, the warning is put into the console, and the `isTreeApplet` property is set to `true`. For handling the tree applet beneficial the PM properties - `currentnode` and `root`. Observed that the performance of the Siebel Tree Applet is not good enough, as clicking on the node of different type causes the view reload and several requests to the server (4 in Sample DB on CUT Account Explorer View). So maybe in the case of need to display tree is better and more comfortable to build a custom tree based on the list applet.

## Main Control Attributes
When we are talking about controls' attributes, we could distinguish the two main types:
* Static Attributes. It means the value never changed during application life-cycle. So these attributes could be retrieved and cached on the application start.
* Dynamic Attributes. The value could be changed because of the current context. There are only two dynamic property in the list below - `readonly` and `currencyCode`. It would be very good to have also the dynamic `required`.

This section describes some prominent attributes of the control: 
* `name` - as in the Siebel Tools. Static.
* `inputName` - as in DOM, example `<input type="text" name="s_2_1_2_0"`, usually the value matches to `/^s(_\d\d?)+$/`. Static.
* `label` - the caption as specified in the Siebel Tools (translatable, depending on the application language). Static.
* `required` - see above about explanation about finding the required properties. Should be Dynamic, but is Static (see above to read more explanations about the `required` attribute)
* `staticPick` - true when the control has an associated static picklist, it means the available values are never changed. Static. The output of the `getControls` method, for now, has two different control's properties (`staticLOV` and `lovs`) that return the available values in two different formats.
* `pickApplet` contains the name of the PickList associated to the Business Component Field for the static and dynamic picklists based on the LOV; if picklist is based on another business component, the returned value is empty. So it is not related to the Pick Applet property of the control in the Siebel Tools. *Removed* as it is not needed for the external application, and could be confusing. Static. 
* `boundedPick` - it is a bit confusing, but most of the Siebel controls have the value of this property - `true`. Therefore to identify if the control has associated dynamic picklist (it means the available values could be different depending on the record) we need to check the control UI type - JComboBox, Pick, or MVG. Static. For controls with the associated dynamic pick, the `getDynamicLOV` method should be called whenever the values need to be displayed for selection. 
* `isPostChanges` - true when the update of the control causes the sending update to the server (in most cases true when the underlying field has the Immediate Post Changes attribute). Static. When the control that has the value of this property is true is updated, the Presentation Model could be changed, and the external application should consume it again. 
* `fieldName`. Static.
* `readonly`. Dynamic. It is doubled also as `readOnly`, but it will be removed, so safer to use `readonly`. Respect the value of this property, and don't try to update the value of `readonly` control; it will not work.
* `maxSize` and `maxChars`. Static. The `maxChars` always return 0, so it was *removed* from the `getControls` output. The `maxSize` is useful for the text fields to know how many characters the user can enter for this field.
* `displayFormat`. Static. Checks the `Display Format` property of the control/list column is specified in the Siebel Tools; and when this property is not specified and the control is displaying date or datetime value, the locale format is taken. E.g. if the value in the Siebel Tools is `Date TimeNoSec`, the `displayFormat` could be `DD/MM/YYYY HH:mm` (depending on the used locale).
* `isLOV` Static. The value is true when control exposes dynamic or static picklist, and the `getLOV(controlName)` method could be called for that control.
* `dataType`. Static. Returns the data type of the underlying business component field.
* `currencyCodeField`. Static. Returns the currency code field name (as in the Siebel Tools).
* `currencyCode`. Dynamic. Returns the 3-letters currency code for the current record (e.g. USD, EUR). Actually the value of the `currencyCodeField`.
* `uiType/popupType`. 
* `props`. The control's PM properties configured in the Siebel Tools.
* `iconMap`

*Note. Nexus works with the `CKEDITOR` control in the same way as with other controls. uiType - JRTCEmbedded*

### When use getStaticLOV and getDynamicLOV
* use `getStaticLOV` when the control's `staticPick` is true; also possible to check the value returned by the `isStatic(control)`.
* use `getDynamicLOV` when the control's `uiType` is JComboBox and `staticPick` is false; also possible to check the value returned by the `isDynamic(control)`.

There is also the `getLOV(controlName)` method that checks the type of the control and calls internally `getStaticLOV` or `getDynamicLOV`

### [Home](Home)