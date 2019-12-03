The Nexus Bridge is shipped with the several Applet PR files. You do not need to use these files. However, if you use these files, you will get:

* ability to remove the server rendered HTML from the DOM. If you do not use these files, you will need to keep it hidden. 

* easier usage of the popup applets as the returned object (when promise is resolved) already contains the instances of the Nexus Bridge.

* the performance improvements as some jQuery code redundant when you build your custom PR will not be invoked


There are two types of PRs coming with the Nexus Bridge:

* [Light PR files](../tree/master/packages/nexus-bridge/SIEBEL/PUBLIC)

* [Dual PR files](../tree/master/packages/nexus-bridge/SIEBEL/DUALPR)


So there are three approaches:

* Do not use Applet PR files.

* Use Applet PR for each used applet (view applets and popup applets). You can use either Light PR files or Dual PR file.

* Use Applet PR files only for popup applets. You can use either Light PR files or Dual PR file.


## Light PR files

### Nexus Bridge Default Applet PR

Copy the [NBDefaultAppletPR](https://raw.githubusercontent.com/ideaportriga/nexus-bridge/master/packages/nexus-bridge/SIEBEL/PUBLIC/NBDefaultAppletPR.js) file into your `SIEBEL/CUSTOM` folder. 


This file defines three helper functions in prototype:

* initializeNexus

* destroyNexus

* removeHTML

You do not need to modify this file.

These files do not support displayed jQuery UI, therefore it simple and extends standard `PhysicalRenderer` and could be used also for list applets.

### Custom Applet Physical Renderer Files

Modify them per your needs.

For each applet you use you can deploy a custom PR-file using the Siebel Manifiests. 

For Siebel regular list and form applets displayed on the Siebel view the `NBDefaultAppletPR` could be applied without any modifications. In this case, your application should take care of removing the Siebel server rendered HTML and initializing the instance of the Nexus Bridge. 

For the popup applets you need to apply PR that extends the `NBDefaultAppletPR` and creates the instance of the Nexus Bridge. You can take as example `/packages/nexus-bridge/SIEBEL/PUBLIC/NBAppletPR.js`. *This is required to pass the Oracle review, as we are not allowed to use the GetPModel function and were recommended to use PR for initializing the instance of the Nexus Bridge.*

*Note: If the same applet used by the Siebel view and Custom view, the PR could be loaded conditionally using Manifest Expressions that checks GetProfileAttr('ActiveViewName').*

*Note: If you use the popup applets, consider loading the custom PR also Application/Common (load issue after hard reload)*

## Dual PR files

If you prefer to use the same applets for Siebel views and custom views, you can use the Dual PR approach (files could be found in `/packages/nexus-bridge/SIEBEL/DUALPR`):

* Static Files:

  * NBPR.js - contains the common functions to be used in NBDefaultFormAppletPR.js and NBDefaultListAppletPR.js.

  * NBDefaultFormAppletPR.js - PR for form applet, you don't need to modify it.

  * NBDefaultListAppletPR.js - PR for list applet, you don't need to modify it.

* Modifiable Files. Example. You can assign the expression to the this.isOpenUI according to your requirements, e.g. SiebelApp.S_App.GetActiveView().GetName().toUpperCase().indexOf('NEXUS') === -1, and call the helper functions (removeHtml, initializeNexus, destroyNexus) if needed:

  * NBFormAppletPR.js.

  * NBListAppletPR.js.


