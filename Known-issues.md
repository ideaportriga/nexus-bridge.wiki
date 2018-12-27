### [Home](Home)

#Known Issues and Possible Improvements

* Do not put the main class into SiebelAppFacade. Create a separate class for main class injection if needed.
* The solution still depends on having Siebel controls in DOM (even hidden). 
  * For form applets, we don't need BindData, ShowUI, and BindEvents. Init should be called, as it populates the name attribute of the controls. We keep EndLife for cleanup.
  * For list applets, we have to keep all PR methods.
  * When all methods are skipped, the controls are not set. As the leave field code calls the update method of the business component, and it reads the value from the control. Therefore seems we still

### [Home](Home)