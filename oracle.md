### [Home](Home)

## Oracle Expected Support
In general, the Nexus19 implementation approach does not object to 
* Nexus19 could be loaded using the Siebel Manifest Administration.
* The instances of the Nexus19 class could be created using the standard Siebel Physical Renderer loaded using the Siebel Manifest Administration.
* The Nexus19 methods are mainly just the wrappers around the Siebel OpenUI methods that are described in the Siebel Bookshelf and on My Oracle Support. Therefore Nexus19 implementation could be considered as Siebel configuration. We don't expect any issues with the Nexus19 approach, and our understanding that Oracle could officially support that. The only exception is "hiding" the popup applets, as Nexus19 overrides the Siebel code to "hide" the instantiated popup applet. 

## How Oracle Potentially Could Help:
* Take over Nexus19 development or provide another official way to build the web applications using the modern frameworks on top of the Siebel OpenUI (similar as Salesforce has done recently)
* Provide the Open UI source files (at least PM/PM).
* Build the Parallel loading or lazy loading (promised in Siebel 19?).
* Indication if a field is required or not should be in PM, for now, we are taking it from server-rendered form applet HTML. It means we are not aware of conditionally-required and required on list applet. Therefore we cannot control it the front-end, and we need to send the message to the server (as Siebel does know). Other option that for the list applet we could get the required from the definition of the business component in the Siebel Tools using the Siebel REST API. There is the presentation model property RequiredControl, but it is always an empty array.

### [Home](Home)