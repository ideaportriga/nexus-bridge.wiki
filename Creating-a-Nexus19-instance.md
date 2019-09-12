### [Home](Home)

Make sure that Nexus Bridge library is loaded and available for application as described in [Nexus Bridge Setup](Setup Nexus19).

## Create a new instance of the Nexus Bridge
The class definition is stored in `SiebelAppFacade.N19Helper`, and the new instance of the Nexus Bridge could be created using the instance of the applet's Presentation Model: `new SiebelAppFacade.N19Helper({pm})`.

The class also exported as ES6 class: `export default class Nexus19`. The name of the class could be changed in future.

*Note:* In future the `Nexus Bridge` will be publsihed as an npm package, so the application could install it as a dependency. In the same time, we are planning to remove the injection of the class into `SiebelAppFacade.N19Helper`.

Please pay attention to the optional creation settings: [`convertDates`](./Localization-and-Internationalization#date-and-datetime-values), [`returnRawNumbers`](./Localization-and-Internationalization#numbers), and [`returnRawCurrencies`](./Localization-and-Internationalization#currencies).

*Note: the creation settings are propagated to the Nexus popup instances created by the popup controller, therefore to avoid ambiguousness it is better to create all Nexus instances with the same settings*.

Each applet configured on the Siebel View is represented by the separate instance of the Nexus Bridge.

The Nexus Bridge instances are not independent. Standard Siebel functionality is also triggered when you're manipulating Nexus Bridge instances. For example, when one Nexus Bridge instance is in the process of creating a new record, manipulating the another instance could cause the implicit write record of the first instance.

### Initialization Example

The external application can use the following approach to create the instances of `Nexus Bridge` class for each applet:

```js
  SiebelAppFacade.N19 = SiebelAppFacade.N19 || {};
  const appletmap = SiebelApp.S_App.GetActiveView().GetAppletMap();
  for (const applet in appletmap) {
    const pm = appletmap[applet].GetPModel();
    SiebelAppFacade.N19[appletName] = new SiebelAppFacade.N19Helper({ pm, convertDates: true });
  }
```

The created instances of the `Nexus Bridge` is not necessarily needed to be stored in `SiebelAppFacade`.

### [Home](Home)