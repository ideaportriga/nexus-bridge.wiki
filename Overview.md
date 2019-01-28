### [Home](Home)

# What is Nexus19
Nexus'19 is a JavaScript library that wraps the Siebel Open UI Presentation Model layer and exposes the necessary methods that allows building UI for Siebel using modern Javascript frameworks like React, Angular or Vue.js. We called this open-source project Nexus'19, named after the [Nexus project](https://www.infoworld.com/article/2671044/applications/will-nexus-save-siebel-.html) Siebel Systems worked on back in 2003.

# Sample video
[This video](https://www.youtube.com/watch?v=P6EAtZ0CN7k) shows HLS Case Form Applet rendered with VUE.JS instead of jQuery. On the top of the view the regular HLS Case List Applet. 

# Scope
This Wiki describes the v.1.1.0 of helper class and its methods, the class loading in Siebel, and also the common default applet/view PRs. It doesn't describe how the web application could be built or loaded. 

# Main Capabilities
* Creates a list of available controls with their static and dynamic properties, e.g., Name, Label, ReadOnly, Required, etc. 
* Supports the navigation in the business component record sets, including fetching the records from the server when needed (NextRecord, NextRecordSet, PrevRecord, PrevRecordSet, PositionOnTheRow).
* Supports the navigation between views (Drilldown, GoToView).
* Supports the data manipulation methods (SetControlValue, WriteRecord, NewRecord, UndoRecord, DeleteRecord). Pay attention that logic specified in the Siebel Tools and the Siebel Application effective during the manipulation with the Siebel Data. It means all server scripts, including applets, all business component configuration, DVM, state models, etc. are effective  (it is not tested with the traditional browser scripts created in the Siebel Tools). 
* Supports querying the business component by id and by the search criteria supporting Siebel Query Language expressions.
* Supports the LOV, including the static, hierarchical, based on a search specification or a state model.
* Supports editing MVG fields (using the non-UI instantiation of the shuttle applet). 
* Supports the picking the record (using the not-UI instantiation of the pick applet).

Note: currently not tested the association of the record using the pure association applet without the MVG applet. Also, the opening a popup applet on the top of another popup applet is not supported now (e.g., when a new record is created thru popup applet on the pick applet).

# Implementation Approach
The Siebel Tools development remains the same, it means, the views and applets definitions are managed in the Siebel Tools. To make the field's value available for Nexus19, the appropriate control should be added on the applet web template in the Siebel Tools. However, for now, Nexus19 doesn't respect the applet layout designed in the Siebel Tools, but everything else is respected.

Each applet configured on the Siebel View is represented by the separate instance of the N19Helper class. The external application manipulates the data using the methods of the N19Helper class. Note: please pay attention that the instances are not independent, and manipulating with them the standard Siebel limitations are in place, e.g., when one instance is in the process of creating a new record, manipulating with another instance could cause the implicit write record in the first instance.

### [Home](Home)