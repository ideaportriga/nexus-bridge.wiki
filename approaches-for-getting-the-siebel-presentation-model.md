### [Home](Home)

## Approach to get the state of the Siebel Presentation Model
There are several ways to get the output of Siebel Presentation Model in the external application:
* Using the `getControls()`, `getRecordSet()` or `getRawRecordSet()`, `getSelection()`, and `getCurrentRecord(raw)` . This is quite an awkward approach that required a lot of coding in the external application. It was used in the old demo and currently is not used for new implementations. Probably some of these functions are going to be removed or converted to private methods in the next version.
* `getStaticLOV(name)` and `getCurrentRecordModel(controls)`. This approach requires less code in the external application, as getCurrentRecordModel returns the values and the attributes of the control in one object, and it also accepts the template object with the names of the controls to be returned. This approach is still not the best. Therefore the future changes are possible.

Both approaches should call the `getDynamicLOV(name)` to get the available values for the dynamic picklists. 

We are still looking for the best approach to consume the Siebel Presentation Model by the external application; therefore, the exact output of the methods used in both approaches could be changed in the next version. There are also talks to consider the implementation of the publish/subscribe pattern to notify the subscribers about changes in Siebel Presentation Model.

### [Home](Home)