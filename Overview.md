### [Home](Home)

# What is Nexus19
Nexus'19 is a JavaScript library that wraps the Siebel Open UI Presentation Model layer and exposes the necessary methods that allows building UI for Siebel using modern Javascript frameworks like React, Angular or Vue.js. We called this open-source project Nexus'19, named after the [Nexus project](https://www.infoworld.com/article/2671044/applications/will-nexus-save-siebel-.html) Siebel Systems worked on back in 2003.

# Sample video
[This video](https://www.youtube.com/watch?v=P6EAtZ0CN7k) shows HLS Case Form Applet rendered with VUE.JS instead of jQuery. On the top of the view the regular HLS Case List Applet. 

# Main Capabilities
* Creates a list of available controls with their static and dynamic properties, e.g., Name, Label, ReadOnly, Required, etc. 
* Supports navigation through a business component record sets (NextRecord, NextRecordSet, PrevRecord, PrevRecordSet, PositionOnTheRow), and fetching the records from the server when needed.
* Supports the navigation between views (Drilldown, GoToView).
* Supports the data manipulation methods (SetControlValue, WriteRecord, NewRecord, UndoRecord, DeleteRecord). Pay attention that logic specified in the Siebel Tools and the Siebel Application effective during the manipulation with the Siebel Data. It means all server scripts, including applets, all business component configuration, DVM, state models, etc. are effective  (it is not tested with the traditional browser scripts created in the Siebel Tools). 
* Supports querying of a business component by id and by the search criteria(using Siebel Query Language expressions).
* Supports LOVs, including static, hierarchical, based on a search specification or a state model.
* Supports editing MVG fields (using the non-UI instantiation of the shuttle applet). 
* Supports picking of a record (using the not-UI instantiation of the pick applet).

### [Home](Home)