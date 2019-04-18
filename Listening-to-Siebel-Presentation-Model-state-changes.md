### [Home](Home)

## Approaches to get the state of the Siebel Presentation Model
We could define two types of approaches for getting the changes in the Siebel Presentation Model:
* **Explicitly calling the method to get the updated Siebel Presentation Model**. When the external application did some action that could cause the change of the Siebel Presentation Model, e.g. when an Immediate Post Change field is updated, it has to get the new state of the Siebel Presentation Model, and currently, there are two ways to adopt this approach:
  * Using the `getControls()`, `getRecordSet()` or `getRawRecordSet()`, `getSelection()`, and `getCurrentRecord(raw)` . This is quite an awkward approach that required a lot of coding in the external application. It was used in the old demo and currently is not used for new implementations. Probably some of these functions are going to be removed or converted to private methods in the next version.
  * `getStaticLOV(name)` and `getCurrentRecordModel(controls)`. This approach requires less code in the external application, as getCurrentRecordModel returns the values and the attributes of the control in one object, and it also accepts the template object with the names of the controls to be returned. This approach is still not finalized finally, and depending on the development feedback, could be changed in the next version.

*Please note that the setting value of the control that exposes not immediate post change field (control's attribute isPostChanges is false), doesn't update the value in the Siebel Presentation Model, therefore the application should not check the model when such control is updated; if it does, the new value will be lost! We have a discussion #45 about it, so maybe it will be handled inside Nexus.*


* **Using the pubSub pattern:** when an external application could subscribe to the changes in the Siebel Presentation Model. This approach is easier to implement and maintain, and we will try to follow this approach. There are two methods to use that approach:
  * `subscribe(func)`. Returns the token that could be used as an input parameter for the `unsubscribe` method. The input parameter is a function to be invoked when a state of the Siebel Presentation Model is changed. *If the function is a named function, the token will be the function name, and for the repeated call with the function with the same name, the previous subscription will be canceled.*
  * `unsubscribe(token)`. 

The current implementation doesn't have separate event bus or the separate class that handles the notifications/subscriptions, currently, each instance of the Nexus Bridge applet class has its own subscribers.  

The subscribed functions do not receive any input parameters now, and the called function still needs to call some functions to get the current state of the Siebel Presentation Model and update the displayed external applications controls.

In addition, all approaches should call the `getDynamicLOV(name)` to get the available values for the dynamic picklists. 

### [Home](Home)