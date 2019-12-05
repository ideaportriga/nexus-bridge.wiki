## Create a new instance of the Nexus Bridge

You create a new instance of the Nexus Bridge passing the instance of applet's Presentation Model (PM).

The way you create the instance of the Nexus Bridge depends on how you included the [Nexus Bridge into your project](Development-Process-Planning):

* IIFE as done in [Setup Nexus Bridge](Setup-Nexus-Bridge): 
```js
const nexus = new SiebelAppFacade.NexusBridge({pm});
```

* Dependency
```js
import Nexus from '@ideaportriga/nexus-bridge';
const nexus = new Nexus ({pm});
```

### The Nexus Bridge Creation Settings

There are optional creation settings: 

* [`convertDates`](./Localization-and-Internationalization#date-and-datetime-values)

* [`returnRawNumbers`](./Localization-and-Internationalization#numbers)

* [`returnRawCurrencies`](./Localization-and-Internationalization#currencies).

*Note: the creation settings are propagated to the Nexus popup instances created by the popup controller, therefore to avoid ambiguousness it is better to create all Nexus instances with the same settings*.

Each applet configured on the Siebel View is represented by the separate instance of the Nexus Bridge.

The Nexus Bridge instances are not independent. Standard Siebel functionality is also triggered when you're manipulating Nexus Bridge instances. For example, when one Nexus Bridge instance is in the process of creating a new record, manipulating the another instance could cause the implicit write record of the first instance.

### Initialization Example

The external application can use the following approach to create the instances of `Nexus Bridge` class for each applet:

```js
  SiebelAppFacade.NB = SiebelAppFacade.NB || {};
  const appletmap = SiebelApp.S_App.GetActiveView().GetAppletMap();
  for (const applet in appletmap) {
    const pm = appletmap[applet].GetPModel();
    SiebelAppFacade.NB[appletName] = new SiebelAppFacade.NexusBridge({ pm, convertDates: true });
  }
```

The created instances of the `Nexus Bridge` is not necessarily needed to be stored in `SiebelAppFacade`.

*As outcome of the Oracle review, the NexusBridge is not allowed to use the GetPModel function and were recommended to use PR for initializing the instance of the Nexus Bridge.*

## View PR (optional)

* Overrides Init, BindData, BindEvents, and ShowUI, and does not call the methods of superclasses.

* Injects the external application that manipulates with Siebel Data using the instances of Nexus Bridge (not shown in the piece of the code below).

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

