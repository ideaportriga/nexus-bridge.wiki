## Planning

* Configure View and Applets using the Tools. Remember to map controls/list columns on applet web template to make it available in Presentation Model. The list columns should be visible in the list.

* Decide how you include the Nexus Bridge into your project. There are two ways:
    * Use IIFE build as in [Setup Nexus Bridge](Setup-Nexus-Bridge). The Nexus Bridge class is loaded in `SiebelAppFacade.NexusBridge`.
    * Add the Nexus Bridge as dependency to your application from [NPM](https://www.npmjs.com/package/@ideaportriga/nexus-bridge).

* Decide how you load your custom PR application and where you [create the instances of the Nexus Bridge](Creating-a-Nexus-Bridge-instance). You can do that in applets PRs or view PR. You need an instance of the Nexus Bridge for each used applet.

* Decide how you listen to the Presentation Model [changes](Listening-to-PM-changes).

* Optionally deploy [applet PR files](Applet-PR-Files) and [Web Templates](Web-Templates).

* Build your custom PR application.  

### Some pointers for Siebel Configuration and Web Development

#### Siebel

* Creating Siebel views to be used with custom PR application, do not place the different applets (especially form applets) for the same business component. Such layout complicates the development, slows down the performance, and don't give any benefits. Prefer to use the list applets, as there are some differences between form and list applets. The known differences are handled by Nexus Bridge, but some other could be found in future. *Nexus user Siebel Notifications to react to the changes, however when changes are done on the form applet to get propagated it to the list applet based on the same business component, the NotifyObject should be used in addition. This is not handled by NB now assuming that the list applet is the most common option* 

* However if you decided to operate with form applets, make all needed controls visible in `Show Less` mode. The value of the control displayed in `Show More` only, could be set in the `Show Less` mode, but this value will not be saved (disappear after `WriteRecord`)

* Operating with list applets, make all needed list columns displayed in list by default.

* Nexus uses the names of the controls as specified in the Siebel Tools, therefore it is better to specify the names of the controls without spaces. An alternate option that you could consider naming the controls as the underlying business components fields.

* Ensure that the applets' controls and list columns that expose the picklists have the following attributes:
  * `HTML Type` - `Text`, not `Field`
  * `Runtime` - `Y`

* Place the `currency code fields` on the applet web template when working with currency fields.

#### Web Development

* Always `"close"` the popup applet before manipulating with the data on the originating applet.

* Prefer working with the not formatted values (number, currency, date).
