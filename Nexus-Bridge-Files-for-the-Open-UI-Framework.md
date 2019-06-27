## Nexus Bridge Default Applet PR

*You need to copy the file `NBDefaultAppletPR` into your `SIEBEL/CUSTOM` folder as written in [Setup Nexus Bridge](Setup Nexus Bridge#copy-the-file-nbdefaultappletprjs-from-packagesnexus19distpublic-into-your-your-custom-scripts-siebel-folder) :*

You do not need to modify this file. 

## Custom Applet Physical Renderer Files

For each applet you use you need to apply a custom PR using the Siebel Manifiests. 

For Siebel regular list and form applets displayed on the Siebel view the `NBDefaultAppletPR` could be applied without any modifications. In this case, your application should take care of removing the Siebel server rendered HTML and initializing the instance of the Nexus Bridge. 

For the popup applets you need to apply PR that extends the `NBDefaultAppletPR` and creates the instance of the Nexus Bridge. You can take as example `/packages/nexus19/PUBLIC/NBAppletPR.js`. *This is required to pass the Oracle review, as we are not allowed to use the GetPModel function and were recommended to use PR for initializing the instance of the Nexus Bridge.*

*Note: If the same applet used by the Siebel view and Custom view, the PR could be loaded conditionally using Manifest Expressions that checks GetProfileAttr('ActiveViewName').*

*Note: If you use the popup applets, consider loading the custom PR also Application/Common (load issue after hard reload)*

## View PR (optional)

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

## Nexus Bridge Siebel Web Templates (optional)

Siebel server-side rendered HTML could appear for a short time while loading the view; to eliminate this blinking you could modify the existing web templates or create the custom web templates.

### List Applet Template (optional)

We need to have something in the template file to avoid the error that the template is empty, so it is:

```HTML
<div style='display:none;'></div>
```

### Form Applet Template (optional)

For now we need the `form-applet-layout` just to parse the HTML to identify the required controls. When the required controls will be available in PM property, we could use the same web template as for list applets (above).

```HTML
<div style='display:none;'>
  <swe:form-applet-layout></swe:form-applet-layout>
</div>
```

### Modifying the Siebel Web Templates (optional)

To modify the existing web templates, wrap the existing web template with the hidden div:

```HTML
<div style='display:none;'>
  .. the code of existing template
</div>
```

It also gives minor performance improvements for View loading.

It works for applets and views templates, just take care where to put your web application to have it displayed:
* View: _sweview > unnamed div > _svf0 > unnamed div > hidden div
* List and Form applets: S_A[X] >  s_S_A[X]_div > hidden div
