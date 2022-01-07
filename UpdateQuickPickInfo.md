1.	Siebel Sample installed without any customizations. 
2.	Go to the view, open developer console.
3.	Type “var pm = SiebelApp.S_App.GetActiveView().GetActiveApplet().GetPModel()"
4.	Type “pm.AttachPMBinding('UpdateQuickPickInfo', () => console.log('UpdateQuickPick info'))"
5.	Try to open any dynamic picklist. See the result on the screenshot.
