### [Home](Home)

# Known Issues and Possible Improvements

* The solution still depends on having Siebel controls in DOM (even hidden). 
  * For form applets, we don't need BindData, ShowUI, and BindEvents. Init should be called, as it populates the name attribute of the controls. We keep EndLife for cleanup.
  * For list applets, we have to keep all PR methods.
  * When all methods are skipped, the controls are not set. As the leave field code calls the update method of the business component, and it reads the value from the control. 
* The Siebel PRs still works when used with Nexus19; however, it is not visible. 
* We plan to publish a library as npm package, so a custom application could include the Nexus19 library using the standard web development approach. The *explicit* injection into the `SiebelAppFacade` will be removed from the main class, and to keep the backward compatibility, this injection could be done by separate class.

### [Home](Home)