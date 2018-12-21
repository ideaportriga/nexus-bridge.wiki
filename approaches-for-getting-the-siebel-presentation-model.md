### [Home](Home)

## Approaches to get the state of the Siebel Presentation Model
We could define two types of approaches for getting the changes of the Siebel Presentation Model:
* **Active**. When the external application did some action that could cause the change of the Siebel Presentation Model, e.g. when an Immediate Post Change field is updated, it has to get the new state of the Siebel Presentation Model, and currently there are two ways to adopt this approach:
  * Using the `getControls()`, `getRecordSet()` or `getRawRecordSet()`, `getSelection()`, and `getCurrentRecord(raw)` . This is quite an awkward approach that required a lot of coding in the external application. It was used in the old demo and currently is not used for new implementations. Probably some of these functions are going to be removed or converted to private methods in the next version.
  * `getStaticLOV(name)` and `getCurrentRecordModel(controls)`. This approach requires less code in the external application, as getCurrentRecordModel returns the values and the attributes of the control in one object, and it also accepts the template object with the names of the controls to be returned. This approach is still not the best. Therefore the future changes are possible.
* **Reactive** pubSub for changes 

In addition, all approaches should call the `getDynamicLOV(name)` to get the available values for the dynamic picklists. 

We are still looking for the best approach to consume the Siebel Presentation Model by the external application; therefore, the exact output of the methods used in both approaches could be changed in the next version. 

### [Home](Home)