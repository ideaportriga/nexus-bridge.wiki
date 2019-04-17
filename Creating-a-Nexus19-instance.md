### [Home](Home)

We will describe several options how to create an instance of the Nexus Bridge helper class.

Make sure that Nexus Bridge library is loaded and available for application as described in [Nexus Bridge Setup](Setup Nexus19).

## Create a new instance of the Nexus Bridge
The class definition is stored in `SiebelAppFacade.N19Helper`, thus the new instance of the Nexus Bridge could be created:
1. using the applet name: `new SiebelAppFacade.N19Helper({appletName: 'HLS Case List Applet'})`
2. or using the instance of the applet's Presentation Model: `new SiebelAppFacade.N19Helper({pm})`

The class also exported as ES6 class: `export default class Nexus19`.

*Note:* In future the `Nexus Bridge` will be publsihed as an npm package. In the same time, we are planning to remove the injection of the class into `SiebelAppFacade.N19Helper`

Please pay attention to the optional [`convertDates`](./Localization-and-Internationalization#date-and-datetime-values), [`useRawNumbers`](./Localization-and-Internationalization#numbers), and [`useRawCurrencies`](./Localization-and-Internationalization#currencies).

*Note: the creation settings are propagated to the Nexus popup instances created by the popup controller, therefore to avoid  	ambiguousnessб it is better to create all Nexus instances with the same settings*

Each applet configured on the Siebel View can be represented by the separate instance of the N19Helper class.

The Nexus Bridge instances are not independent. Standard Siebel functionality is also triggered when you're manipulating Nexus Bridge instances. For example, when one Nexus Bridge instance is in the process of creating a new record, manipulating the another instance could cause the implicit write record of the first instance.

## Examples
This section describes a possible approach of how to create an instances of the Nexus Bridge class.
It is not the only way. The possibility to skip calling the superclass' methods and use Form Applet PRs gives a little performance benefit.
Alternatively, the created instance of the class could be stored just like the variable, not necessary to store it in the SiebelAppFacade.
Also, the initialization of the instance could be done without PR, e.g. the helper class could be consumed directly by the external application and the external application can use the applet map to iterate thru the applets and create the instances of the helper class (using the GetPModel method of the applet instance OR just the applet name).

#### Form Applet PR
* Overrides BindData, BindEvents, and ShowUI, and does not call the methods of superclasses (commented out)
* Hides the applet's div. It would be better to remove; however PM still has some dependencies on DOM, so for now, it remains. Actually, to hide the server-rendered HTML as soon as possible, the `Init` method of the View Presentation Model could be used, as it is the first "official" point to inject our code. Another option is modifying the [Siebel Web Templates](#modifying-the-siebel-templates).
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

#### View PR
You don't need to deploy the separate PR for each applet, you can use the `GetAppletMap` method to iterate over the applets and create the instances of the `Nexus Bridge` class.

The view PR example below:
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

The external application can use the following code to create the instance of `Nexus Bridge` class:
```js
  const appletmap = SiebelApp.S_App.GetActiveView().GetAppletMap();
  for (const applet in appletmap) {
    const appletName = appletmap[applet].GetName();
    SiebelAppFacade.N19[appletName] = new SiebelAppFacade.N19Helper({ appletName, convertDates: true });
  }
```

As is written above, the created instances of the `Nexus Bridge` is not necessarily needed to be stored in `SiebelAppFacade`.

## Modifying the Siebel Templates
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

### [Home](Home)