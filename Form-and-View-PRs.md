### [Home](Home)

This description describes just one of the possible options how the instances of the helper class could be created.

## Implementation Approach
The Siebel development process remains the same - View and Applet definitions are configured using the Siebel Tools. Each applet configured on the Siebel View is represented by the separate instance of the N19Helper class. The appropriate controls should be added on the applet web template to make their field's value available for Nexus19. 
The applet layouts are then designed as part of the web framework application.  A custom built application then manipulates the data using the methods of the N19Helper class. Note: please pay attention that the instances are not independent, and manipulating with them the standard Siebel limitations are in place, e.g., when one instance is in the process of creating a new record, manipulating with another instance could cause the implicit write record in the first instance.

## Siebel Manifest
Load the `N19Helper.js` or `N19Helper.min.js` as described in [Nexus19 Setup](Setup Nexus19).

## Create a new instance of the Nexus
Currently the class definition is stored into `SiebelAppFacade.N19Helper`, and the new instance of the Nexus could be created:
1. Using the applet name: `new SiebelAppFacade.N19Helper({appletName: 'HLS Case List Applet'})`
2. Using the instance of the applet's Presentation Model: `new SiebelAppFacade.N19Helper({pm})`

We plan to publish a library as npm package, so the external application would include the Nexus library using the standard development approach. The *explicit* injection into the `SiebelAppFacade` will be removed from the main class, and to keep the backward compatibility, this injection could be done by separate class.

## Siebel JS Files
This section describes the possible approach for creating the instances of the class.

Read the [Thoughts](#thoughts) section below to learn more about possible deployment options in the future. 

### Form Applet PR
* Overrides BindData, BindEvents, and ShowUI, and does not call the methods of superclasses (commented out)
* Hides the applet's div. It would be better to remove; however PM still has some dependences on DOM, so for now, it remains. Actually, to hide the server-rendered HTML as soon as possible, the `Init` method of the View Presentation Model could be used, as it is the first "official" point to inject our code. Another option is modifying the [Siebel Web Templates](#modifying-the-siebel-templates).
* Initializes the instance of N19Helper in the Init method.

[NexusDefaultFormAppletPR.js](https://cbox.ideaportriga.lv/oleg.koleskin/n19helper/blob/master/PUBLIC/NexusDefaultFormAppletPR.js)
```js
if (typeof (SiebelAppFacade.NexusDefaultFormAppletPR) === "undefined") {

  SiebelJS.Namespace("SiebelAppFacade.NexusDefaultFormAppletPR");
  define("siebel/custom/NexusDefaultFormAppletPR", ["siebel/phyrenderer"],
    function () {
      SiebelAppFacade.NexusDefaultFormAppletPR = (function () {

        function NexusDefaultFormAppletPR(pm) {
          SiebelAppFacade.NexusDefaultFormAppletPR.superclass.constructor.apply(this, arguments);
        }

        SiebelJS.Extend(NexusDefaultFormAppletPR, SiebelAppFacade.PhysicalRenderer);

        NexusDefaultFormAppletPR.prototype.Init = function () {
          SiebelAppFacade.NexusDefaultFormAppletPR.superclass.Init.apply(this, arguments);

          // initialize the instance of N19 helper
          var pm = this.GetPM();
          var appletName = pm.Get('GetName');
          SiebelAppFacade.N19 = SiebelAppFacade.N19 || {};
          SiebelAppFacade.N19[appletName] = new SiebelAppFacade.N19Helper({ pm: pm });

          //hide the server rendered html, better to remove, but not now
          divId = "s_" + pm.Get('GetFullId') + "_div";
          document.querySelector('#' + divId + ' form').style.display = 'none';
        }

        NexusDefaultFormAppletPR.prototype.ShowUI = function () {
          // SiebelAppFacade.NexusDefaultFormAppletPR.superclass.ShowUI.apply(this, arguments);
        }

        NexusDefaultFormAppletPR.prototype.BindData = function (bRefresh) {
          // SiebelAppFacade.NexusDefaultFormAppletPR.superclass.BindData.apply(this, arguments);
        }

        NexusDefaultFormAppletPR.prototype.BindEvents = function () {
          // SiebelAppFacade.NexusDefaultFormAppletPR.superclass.BindEvents.apply(this, arguments);
        }

        NexusDefaultFormAppletPR.prototype.EndLife = function () {
          var appletName = this.GetPM().Get("GetName");
          if (SiebelAppFacade.N19 && SiebelAppFacade.N19[appletName]) {
            SiebelAppFacade.N19[appletName] = null;
            delete SiebelAppFacade.N19[appletName];
          }
          SiebelAppFacade.NexusDefaultFormAppletPR.superclass.EndLife.apply(this, arguments);
        }

        return NexusDefaultFormAppletPR;
      }()
      );
      return "SiebelAppFacade.NexusDefaultFormAppletPR";
    })
}
```
The List Applet Default PR is nearly the same; however, at the moment of writing, for List Applet we still need to call all methods of superclass; otherwise there are issues with setting the control values. One of the observed behaviors when the methods of the superclass were not called: trying to set the invalid value for the control based on the bounded pick list, the procedure returned `true`, but the value was not set. 

### View PR
* Overrides BindData, BindEvents, and ShowUI, and does not call the methods of superclasses (commented out)
* Hides everything inside `_sweview` 
* Injects the external application that manipulates with Siebel Data using the instances of N19Helpers (not shown in the piece of the code below)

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
          //SiebelAppFacade.ServiceRequestDetailViewPR.superclass.ShowUI.apply(this, arguments);
          document.querySelector('#_sweview > div').style.display = 'none';
        }

        ServiceRequestDetailViewPR.prototype.BindData = function (bRefresh) {
          //SiebelAppFacade.ServiceRequestDetailViewPR.superclass.BindData.apply(this, arguments);
        }

        ServiceRequestDetailViewPR.prototype.BindEvents = function () {
          //SiebelAppFacade.ServiceRequestDetailViewPR.superclass.BindEvents.apply(this, arguments);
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

The initialized instances of the `N19Helper` class could be iterated in the following way:

```js
var appletmap = SiebelApp.S_App.GetActiveView().GetAppletMap();
for (var applet in appletmap) {
  console.log(SiebelAppFacade.N19[appletmap[applet].GetName()]);
}
```

## Modifying the Siebel Templates
Sometimes the Siebel server-side rendered HTML could appear for a short time while loading the view. Therefore you could consider the modifying and deploying the custom web-templates for your Nexus views and applets, just wrap the existing web template with the hidden div:

```HTML
<div style='display:none;'>
  .. the code of existing template
</div>
```

In also give minor performance improvement for view loading.

It works for applets and views templates, just take care where to put your web application to have it displayed:
* View: _sweview > unnamed div > _svf0 > unnamed div > hidden div
* List and Form applets: S_A[X] >  s_S_A[X]_div > hidden div

## Thoughts
Please take into the account that the approach described below is not the only way to initialize the instances of the helper class, e.g. the created instance of the class could be placed into another scope, not in the SiebelAppFacade.

Also, the initialization of the instance could be done without PR, e.g. the helper class could be consumed directly by the external application and the external application can use the applet map to iterate thru the applets and create the instances of the helper class (using the GetPModel method of the applet instance OR just the applet name). However, the benefit of using the form applets PR is an ability to do not call the superclass' methods that gives little performance benefit. 

### [Home](Home)