1. Siebel Sample installed without any customizations. 
2. Go to the view, open the developer console.
3. Type `var pm = SiebelApp.S_App.GetActiveView().GetActiveApplet().GetPModel()` and hit the Enter key.
4. Type `pm.AttachPMBinding('UpdateQuickPickInfo', () => console.log('UpdateQuickPick info'))` and hit the Enter key.
5. Try to open any **dynamic picklist**. See the result on the screenshot. Nexus Bridge uses the AttachPMBinding method for UpdateQuickPickInfo to get the values of the dynamic picklists. Therefore when the instance of Nexus Bridge is created, the same behavior observed. 

![UpdateQuickPickInfo](img/UpdateQuickPickInfo.png)
