## Nexus Bridge Default Applet PR

You need to copy the file `NBDefaultAppletPR` into your `SIEBEL/CUSTOM` folder as written in [Setup Nexus Bridge](Setup-Nexus-Bridge#copy-the-file-nbdefaultappletprjs-from-packagesnexus19distpublic-into-your-your-custom-scripts-siebel-folder). This file is not supposed to be modified.

## Custom Applet Physical Renderer Files

For each applet you use you need to apply a custom PR using the Siebel Manifiests. 

For Siebel regular list and form applets displayed on the Siebel view the `NBDefaultAppletPR` could be applied without any modifications. In this case, your application should take care of removing the Siebel server rendered HTML and initializing the instance of the Nexus Bridge. 

For the popup applets you need to apply PR that extends the `NBDefaultAppletPR` and creates the instance of the Nexus Bridge. You can take as example `/packages/nexus-bridge/SIEBEL/PUBLIC/NBAppletPR.js`. *This is required to pass the Oracle review, as we are not allowed to use the GetPModel function and were recommended to use PR for initializing the instance of the Nexus Bridge.*

*Note: If the same applet used by the Siebel view and Custom view, the PR could be loaded conditionally using Manifest Expressions that checks GetProfileAttr('ActiveViewName').*

*Note: If you use the popup applets, consider loading the custom PR also Application/Common (load issue after hard reload)*

## View PR (optional)

You can use the custom View PR:
* Overrides Init, BindData, BindEvents, and ShowUI, and does not call the methods of superclasses.
* Injects the external application that manipulates with Siebel Data using the instances of Nexus Bridge (not shown in the piece of the code below)

```js
if (typeof (SiebelAppFacade.DefaultViewPR) === "undefined") {

  SiebelJS.Namespace("SiebelAppFacade.DefaultViewPR");
  define("siebel/custom/DefaultViewPR", ["siebel/viewpr"],
    function () {
      SiebelAppFacade.DefaultViewPR = (function () {

        function DefaultViewPR(pm) {
          SiebelAppFacade.DefaultViewPR.superclass.constructor.apply(this, arguments);
        }

        SiebelJS.Extend(DefaultViewPR, SiebelAppFacade.ViewPR);

        DefaultViewPR.prototype.Init = function () { }

        DefaultViewPR.prototype.ShowUI = function () { }

        DefaultViewPR.prototype.BindData = function () { }

        DefaultViewPR.prototype.BindEvents = function () { }

        DefaultViewPR.prototype.EndLife = function () {
          SiebelAppFacade.DefaultViewPR.superclass.EndLife.apply(this, arguments);
        }

        return DefaultViewPR;
      }()
      );
      return "SiebelAppFacade.DefaultViewPR";
    })
}
```

## Dual PR (optional)

If you prefer to use the same applets for Siebel views and custom views, you can use the Dual PR approach (files could be found in `/packages/nexus-bridge/SIEBEL/DUALPR`):
* Static Files:
  * NBPR.js - contains the common functions to be used in NBDefaultFormAppletPR.js and NBDefaultListAppletPR.js.
  * NBDefaultFormAppletPR.js - PR for form applet, you don't need to modify it.
  * NBDefaultListAppletPR.js - PR for list applet, you don't need to modify it.
* Modifiable Files. Example. You can assign the expression to the this.isOpenUI according to your requirements, e.g. SiebelApp.S_App.GetActiveView().GetName().toUpperCase().indexOf('NEXUS') === -1, and call the helper functions (removeHtml, initializeNexus, destroyNexus) if needed :
  * NBFormAppletPR.js.
  * NBListAppletPR.js.

