### [Home](Home)

# Change Records


Example of the usage:
```js
nexus.positionOnRow(3, {shiftKey: true}); // or nexus.invokeMethod('SelectAll');
const popup = await nexus.changeRecords(true);
popup.popupAppletN19.setControlValue('Field 1', 'Status');
popup.popupAppletN19.setControlValue('Value 1', 'Active');
popup.popupAppletN19.invokeMethod('DoChangeRecords');
```


### [Home](Home)