### [Home](Home)

# Known Issues and Possible Improvements

* The solution still depends on having Siebel controls in DOM (even hidden). **This is not an issue anymore**
  * For form applets, we don't need BindData, ShowUI, and BindEvents. Init should be called, as it populates the name attribute of the controls. We keep EndLife for cleanup.
  * For list applets, we have to keep all PR methods. When all methods are skipped, the controls are not set. As the leave field code calls the update method of the business component, and it reads the value from the control. SO the Siebel PRs still works when used with Nexus Bridge; however, it is not visible.
 
* We plan to publish a library as npm package, so a custom application could include the `Nexus Bridge` using the standard web development approach. The *explicit* injection into the `SiebelAppFacade` will be removed from the main class, and to keep the backward compatibility, this injection could be done by separate class.

* Required (conditionally and unconditionally).

* When we invoke the `NewRecord` method on the child business component in M:M context, the association applet is displayed, the `CreateRecord` method creates a new record that will be associated to the parent business component on the write record. As temporary workaround, the external application could always call the `CreateRecord` method (as it seems in all other cases, the `CreateRecord` is an alias for the `NewRecord`). However, anyway we need to find a way to handle it internally in Nexus. It seems currently even the OpenUI PR does not know that calling the `NewRecord` brings up the association applet in this case; so maybe we could ask Oracle to get this indication at PM?

### [Home](Home)