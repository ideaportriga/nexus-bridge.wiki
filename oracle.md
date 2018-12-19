### [Home](Home)

# How Oracle Potentially Could Help:
* Provide the Open UI source files (at least PM/PM)
* Deliver the Parallel loading or lazy loading (promised in Siebel 19?)
* Indication if a field is required or not should be in PM, for now, we are taking it from server-rendered form applet HTML. It means we are not aware of conditionally-required and required on list applet. Therefore we cannot control it the front-end, and we need to send the message to the server (as Siebel does know). Other option that for the list applet we could get the required from the definition of the business component in the Siebel Tools using the Siebel REST API. There is the presentation model property RequiredControl, but it is always an empty array.

### [Home](Home)