### [Home](Home)

# Change Records

It is implemented using the Siebel Applet - `Change Records Popup Applet (SWE)`
	
Example of the usage:
```js
nexus.positionOnRow(3, {shiftKey: true}); // or nexus.invokeMethod('SelectAll');
const popup = await nexus.changeRecords(true);
// Field 1, Field 2, Field 3, Field 4
// the possible values for Field could be retrieved by getStaticLOV('Field 1')
// just getLOV doesn't work good enough
popup.popupAppletN19.setControlValue('Field 1', 'Status'); // actually expected the control's label
popup.popupAppletN19.setControlValue('Value 1', 'Active');
popup.popupAppletN19.invokeMethod('DoChangeRecords');
```

The same behavior as in Siebel in case of error - the error message is displayed, and the process stopped.

Keep in mind that the selection remains when the process is completed.

### [Home](Home)