How Oracle Potentially Could Help
* Open UI source files (at least PM/PM)
* Parallel loading (19) or lazy loading
* Indication if a field is required or not should be in PM, for now, we are taking it from server-rendered form applet HTML. It means we are not aware of conditionally-required and required on list applet. Therefore we cannot control it the front-end, and we need to send the message to the server (as Siebel does know). Other option that for the list applet we could get the required from the definition of the business component in the Siebel Tools u