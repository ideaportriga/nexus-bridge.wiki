### [Home](Home)

## Oracle Expected Support
In general, the Nexus19 implementation approach does not object to the Open UI configuration approach suggested by the Oracle:
* Nexus19 class could be loaded using the Siebel Manifest Administration.
* The instances of the Nexus19 class could be created using the standard Siebel Physical Renderer loaded using the Siebel Manifest Administration.
* The Nexus19 methods are mainly just the wrappers around the Siebel OpenUI methods that are described in the Siebel Bookshelf and on My Oracle Support. Therefore Nexus19 implementation hopefully could be considered as the supported Siebel configuration. We hope to get the Oracle support for Nexus19, or at least the Oracle official confirmation that the Nexus19 is a safe way to go, as some customers are afraid to start such initiatives without the Oracle approval.  

## How Oracle Potentially Could Help:
* Take over Nexus19 development or provide another official way to build the web applications using the modern frameworks on top of the Siebel OpenUI (similar as Salesforce has done recently).
* Document more Open UI methods in the Siebel Bookshelf. While developing the Nexus19, we are trying to use only officially documented in the Siebel Bookshelf methods; however, sometimes it is not possible to implement the required functionality, using only the documented methods. We are maintaining the list of [the Open UI methods used by the Nexus19](https://docs.google.com/a/ideaportriga.lv/spreadsheets/d/e/2PACX-1vTeJa5etfipEWR3Mcs7SRklyBG6l463EBn57_fl13BwDJJWT27lrr0wO4GSrdH19a9FmjEMBNf1LmUY/pubhtml). We also have a mapping of [the Nexus19 methods to the Open UI methods](https://docs.google.com/a/ideaportriga.lv/spreadsheets/d/e/2PACX-1vRcDItQZbuz8nO4nXG7FUDcPuBE8_xsv5PenASTz5gRDrzkE9PpABoET14juMzvV2vlgeW9EEeAbAxy/pubhtml).
* Provide the Open UI source files (at least PM/PM).
* Build the Parallel loading or lazy loading (promised in Siebel 19?).
* Indication if a field is required or not should be in PM, for now, we are taking it from server-rendered form applet HTML. It means we are not aware of conditionally-required and required on list applet. Therefore we cannot control it in the front-end, and we need to send the WriteRecord message to the server (as Siebel does now). Other option that for the list applet we could get the required from the definition of the business component in the Siebel Tools using the Siebel REST API. There is the presentation model property RequiredControl, but it is always an empty array.

### [Home](Home)