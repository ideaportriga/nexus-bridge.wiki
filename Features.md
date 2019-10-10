### [Home](Home)

`Nexus Bridge` allows to use the following Siebel features:

* Creates a list of available controls with their static and dynamic properties, e.g., Name, Label, ReadOnly, etc. 
* Supports navigation through a business component record sets (NextRecord, NextRecordSet, PrevRecord, PrevRecordSet, PositionOnRow), and fetching the records from the server when needed.
* Supports the navigation between views (Drilldown, GoToView).
* Supports the data manipulation methods (SetControlValue, WriteRecord, NewRecord, UndoRecord, DeleteRecord). Pay attention that the logic specified in the Siebel Tools and the Siebel Application effective during the manipulation with the Siebel Data. It means all server scripts, including applets, all business component configuration, DVM, state models, etc. are effective  (it was not tested with the old-fashion browser scripts created in the Siebel Tools, but it is expected that it works as well). 
* Supports querying of a business component by id and by the search criteria (using Siebel Query Language expressions).
* Supports static and dynamic LOVs, including hierarchical and with a search specification or a state model.
* Supports editing MVG fields (shuttle applet). 
* Supports picking of a record (pick applet).
* Supports associating of a record (association applet only).
* Change Records functionality.

### [Home](Home)