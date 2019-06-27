## Nexus Bridge Static Files 

*You need to copy the file `NBDefaultAppletPR` into your `SIEBEL/CUSTOM` folder as written in [Setup Nexus Bridge](Setup Nexus Bridge#copy-the-file-nbdefaultappletprjs-from-packagesnexus19distpublic-into-your-your-custom-scripts-siebel-folder) :*

You do not need to modify these files. These files are not required to be loaded using Siebel Manifests.

## Custom Applet Physical Renderer Files

For each applet you use you need to apply a custom PR file that extends `NBDefaultAppletPR`. 

The following files could be used as examples:
* NBFormAppletPR.js
* NBListAppletPR.js

*Note: If you use the popup applets, consider loading the custom PR also Application/Common (load issue after hard reload)*

#### View PR (optional)

The view PR example below:
* Overrides BindData, BindEvents, and ShowUI, and does not call the methods of superclasses (commented out)
* Hides everything inside `_sweview`. You can also remove the not needed DOM elements.
* Injects the external application that manipulates with Siebel Data using the instances of Nexus Bridge (not shown in the piece of the code below)

```js
if (typeof (SiebelAppFacade.ServiceRequestDetailViewPR) === "undefined") {

  SiebelJS.Namespace("SiebelAppFacade.ServiceRequestDetailViewPR");
  define("siebel/custom/ServiceRequestDetailViewPR", ["siebel/viewpr", "siebel/custom/vue.js"],
    function () {
      SiebelAppFacade.ServiceRequestDetailViewPR = (function () {

        function ServiceRequestDetailViewPR(pm) {
          SiebelAppFacade.ServiceRequestDetailViewPR.superclass.constructor.apply(this, arguments);
        }

        SiebelJS.Extend(ServiceRequestDetailViewPR, SiebelAppFacade.ViewPR);

        ServiceRequestDetailViewPR.prototype.Init = function () {
          SiebelAppFacade.ServiceRequestDetailViewPR.superclass.Init.apply(this, arguments);
        }

        ServiceRequestDetailViewPR.prototype.ShowUI = function () {
          // SiebelAppFacade.ServiceRequestDetailViewPR.superclass.ShowUI.apply(this, arguments);
          document.querySelector('#_sweview > div').style.display = 'none';
          document.getElementById('_sweview').title = ''; // to remove tooltip
        }

        ServiceRequestDetailViewPR.prototype.BindData = function (bRefresh) {
          // SiebelAppFacade.ServiceRequestDetailViewPR.superclass.BindData.apply(this, arguments);
        }

        ServiceRequestDetailViewPR.prototype.BindEvents = function () {
          // SiebelAppFacade.ServiceRequestDetailViewPR.superclass.BindEvents.apply(this, arguments);
        }

        ServiceRequestDetailViewPR.prototype.EndLife = function () {
          SiebelAppFacade.ServiceRequestDetailViewPR.superclass.EndLife.apply(this, arguments);
        }

        return ServiceRequestDetailViewPR;
      }()
      );
      return "SiebelAppFacade.ServiceRequestDetailViewPR";
    })
}
```

## Modifying the Siebel Templates (optional)

Sometimes the Siebel server-side rendered HTML could appear for a short time while loading the view. Therefore you could consider the modifying and deploying the custom web-templates for your Nexus views and applets, just wrap the existing web template with the hidden div:

```HTML
<div style='display:none;'>
  .. the code of existing template
</div>
```

It also gives minor performance improvements for View loading.

It works for applets and views templates, just take care where to put your web application to have it displayed:
* View: _sweview > unnamed div > _svf0 > unnamed div > hidden div
* List and Form applets: S_A[X] >  s_S_A[X]_div > hidden div
