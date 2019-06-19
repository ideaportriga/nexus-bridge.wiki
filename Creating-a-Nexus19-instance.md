### [Home](Home)

We will describe several options how to create an instance of the Nexus Bridge helper class.

Make sure that Nexus Bridge library is loaded and available for application as described in [Nexus Bridge Setup](Setup Nexus19).

## Create a new instance of the Nexus Bridge
The class definition is stored in `SiebelAppFacade.N19Helper`, and the new instance of the Nexus Bridge could be created using the instance of the applet's Presentation Model: `new SiebelAppFacade.N19Helper({pm})`

The class also exported as ES6 class: `export default class Nexus19`. The name of the class could be changed in future.

*Note:* In future the `Nexus Bridge` will be publsihed as an npm package, so the application could install it as a dependency. In the same time, we are planning to remove the injection of the class into `SiebelAppFacade.N19Helper`

Please pay attention to the optional creation settings: [`convertDates`](./Localization-and-Internationalization#date-and-datetime-values), [`useRawNumbers`](./Localization-and-Internationalization#numbers), and [`useRawCurrencies`](./Localization-and-Internationalization#currencies).

*Note: the creation settings are propagated to the Nexus popup instances created by the popup controller, therefore to avoid ambiguousness it is better to create all Nexus instances with the same settings*

Each applet configured on the Siebel View is represented by the separate instance of the Nexus Bridge.

The Nexus Bridge instances are not independent. Standard Siebel functionality is also triggered when you're manipulating Nexus Bridge instances. For example, when one Nexus Bridge instance is in the process of creating a new record, manipulating the another instance could cause the implicit write record of the first instance.

## Examples
This section describes a possible approach of how to create an instances of the Nexus Bridge class.
The created instance of the class could be stored just like the variable, not necessary to store it in the SiebelAppFacade.
Also, the initialization of the instance could be done without PR, e.g. the helper class could be consumed directly by the external application and the external application can use the applet map to iterate thru the applets and create the instances of the helper class (using the GetPModel method of the applet instance).

#### Form Applet PR

#### List Applet PR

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
    const pm = appletmap[applet].GetPModel();
    SiebelAppFacade.N19[appletName] = new SiebelAppFacade.N19Helper({ pm, convertDates: true });
  }
```

As it is written above, the created instances of the `Nexus Bridge` is not necessarily needed to be stored in `SiebelAppFacade`.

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