### [Home](Home)

#Known Issues and Possible Improvements

* Do not put the main class into SiebelAppFacade. Create a separate class for main class injection if needed.
* The solution still depends on having Siebel controls in DOM (even hidden). 
  * For form applets, we don't need BindData, ShowUI, and BindEvents. Init should be called, as it populates the name attribute of the controls. We keep EndLife for cleanup.
  * For list applets, we have to keep all PR methods.
  * When all methods are skipped, the controls are not set. As the leave field code calls the update method of the business component, and it reads the value from the control. 
* The Siebel PRs still work when used with Nexus19; however, it is not visible. There are some plans in mind to get rid of jQueryUI/PR as much as possible, maybe even skipping loading the jQueryUI files.
* Not tested: the association of the record using the pure association applet without the MVG applet. 
* Opening a popup applet on the top of another popup applet is not supported now (e.g., when a new record is created thru popup applet on the pick applet).
* We plan to publish a library as npm package, so the external application would include the Nexus library using the standard web development approach. The *explicit* injection into the `SiebelAppFacade` will be removed from the main class, and to keep the backward compatibility, this injection could be done by separate class.
### [Home](Home)