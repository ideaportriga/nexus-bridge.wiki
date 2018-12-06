#Known Issues and Possible Improvements

## Common issues 
* The Siebel applet is appearing for a couple of seconds while loading on the slow connections. We need to investigate if it could be hidden in the template (check applet/view). In addition, to check if #_sweview > div could be hidden in the Init method of the ViewPM. It seems this is the first official point to put the custom JS
* The solution still depends on having Siebel controls in DOM (even hidden). 
  * For form applets, we don't need BindData, ShowUI, BindEvent
  * For list applets, we have to keep all PR methods.
  * When all methods are skipped, the controls are not ser
 
# MVG/Pick
* Maybe we don't need to create the separate manifest entry for each class to be analyzed