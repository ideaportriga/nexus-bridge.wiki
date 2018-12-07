#Known Issues and Possible Improvements

## Common issues 
* Get rid of references of SiebelAppFacade in the code, or at least minimize its usage. Take into the account the example mentioned by Andris that the procedure that closes the popup applet expects the instance to be initialized in SiebelAppFacade.N19. **The library should not constrain the consumers how to initialize the instance of it.**
* The Siebel applet is appearing for a couple of seconds while loading on the slow connections. We need to investigate if it could be hidden in the template (check applet/view). In addition, to check if #_sweview > div could be hidden in the Init method of the ViewPM. It seems this is the first official point to put the custom JS. It should be investigated even if the next issue is solved, as even PR is not effective, Siebel sends server rendered HTML file.  
* The solution still depends on having Siebel controls in DOM (even hidden). 
  * For form applets, we don't need BindData, ShowUI, and BindEvents. Init should be called, as it populates the name attribute of the controls. We keep EndLife for cleanup.
  * For list applets, we have to keep all PR methods.
  * When all methods are skipped, the controls are not set. As the leave field code calls the update method of the business component, and it reads the value from the control. Therefore seems we still
 
# MVG/Pick
* Maybe we don't need to create the separate manifest entry for each applet to be automated. It should happen inside n19popup class. So the external application would not be needed to know the name of the applet, and call the methods on 
* Check if using of PostProxyExecution handler is better than the viewLoaded handler for resolving the promise. Check that works first.