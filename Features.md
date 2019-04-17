### [Home](Home)

`Nexus Bridge` allows to use the following Siebel features:

* Creates a list of available controls with their static and dynamic properties, e.g., Name, Label, ReadOnly, Required, etc. 
* Supports navigation through a business component record sets (NextRecord, NextRecordSet, PrevRecord, PrevRecordSet, PositionOnTheRow), and fetching the records from the server when needed.
* Supports the navigation between views (Drilldown, GoToView).
* Supports the data manipulation methods (SetControlValue, WriteRecord, NewRecord, UndoRecord, DeleteRecord). Pay attention that logic specified in the Siebel Tools and the Siebel Application effective during the manipulation with the Siebel Data. It means all server scripts, including applets, all business component configuration, DVM, state models, etc. are effective  (it is not tested with the traditional browser scripts created in the Siebel Tools). 
* Supports querying of a business component by id and by the search criteria (using Siebel Query Language expressions).
* Supports LOVs, including static, hierarchical, based on a search specification or a state model.
* Supports editing MVG fields (shuttle applet). 
* Supports picking of a record (pick applet).
* Supports associating of a record (association applet only).
* Change Records functionality.

### [Home](Home)