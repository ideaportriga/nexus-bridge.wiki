## View Applets and Popup Applets

The Nexus Bridge distinguishes the two main types of the Siebel applets:
* View applets - the applets displayed on the Siebel view, currently supported form and list applets (see below). From the Nexus Bridge's point of view, the difference between them is minimal, and they could be managed by the same class. 
* Popup applets. 

## Form and List Applets

The difference between the **list** and **form** applets from the Nexus Bridge perspective:
* Open UI is not aware of the required controls (list columns) on the list applet. For the form applet, we can get the required properties from server rendered HTML in the constructor of the helper class. For now, the required property cannot be found in the Presentation Model. There is the presentation model property `RequiredControl`, but it always has an empty value. Oracle advised us to use `pm.ExecuteMethod("IsRequired", control.GetName())`, however it does not work in 16.19/18.11, and still uses the always empty `RequiredControl` PM property. Oracle said the `IsRequired` is a candidate for documentation, so hopefully, it will work soon and also correctly indicate the conditionally required controls. The temporary workaround that for the list applet we could get the required controls from the definition of the business component in the Siebel Tools using the Siebel REST API, however, it does not give us the conditionally required controls.
* Some methods make sense only for the list applets, e.g., GotoNextSet, GotoPreviousSet, PositionOnRow. 
* There are some other minor differences that we found, and they sometimes could make the difference, therefore `Nexus Bridge` handles them:
  * From our current observation, the `GetRecordSet` PM method for form applets returns also the `Id` property even if this field is not exposed on the applet web template. The `getRecordSet` Nexus Bridge method always return the `Id` property.
  * The output of the `GetRecordSet` PM method for the form applets could be accidentally modified, it seems no issue for the list applets. For the output of the `GetRawRecordSet` method, it could happen for both - for the form and the list applets. Therefore the `Nexus Bridge` returns the copies.
  * The `GetRecordSet` PM method for the form applet returns not formatted values (form applet returns busComp.GetRecordSet(). list applet returns SiebelApp.S_App.ListApplet.superclass.GetRecordSet.call(this) + applet.GetFormattedFieldValue). `Nexus Bridge` handles it and returns the formatted values also for form applet.
   
### Siebel Tree Applets
For now, when a Nexus Bridge is instantiated for the Siebel Tree Applet, the warning is put into the console, and the `isTreeApplet` property is set to `true`. For handling the tree applet beneficial the PM properties - `currentnode` and `root`. Observed that the performance of the Siebel Tree Applet is not good enough, as clicking on the node of different type causes the view reload and several requests to the server (4 in Sample DB on CUT Account Explorer View). So maybe in the case of need to display tree is better and more comfortable to build a custom tree based on the list applet.

