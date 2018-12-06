The initailized instances of `N19Helper` could be iterated as 

```js
var appletmap = SiebelApp.S_App.GetActiveView().GetAppletMap();
for (var applet in appletmap) {
  console.log(SiebelAppFacade.N19[appletmap[applet].GetName()]);
}
```

### SetControlValue

```js
SiebelAppFacade.N19["Service Request Detail Applet"].setControlValue('Status', 'Pending')
````

```js
SiebelAppFacade.N19["Service Request List Applet"].setControlValue('Commit Time', '31/10/2018 10:18:00 AM')
```

