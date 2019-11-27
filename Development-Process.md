The Siebel development process remains similar, at a high level:
- Configure View and Applets using the Siebel/Web Tools. Remember to map controls/list columns on applet web template to make it available for Siebel Presentation Model. The list columns should be visible in the list.
- Create the Siebel Open UI Physical Renderers (PR) for Views/Applets. 
   - [Instantiate Nexus Bridge helper class](Creating-a-Nexus19-instance) e.g. as part of the PR or using any other option that's valid per your development approach.
   - Controls that are configured on the Applet Web Template are available for Nexus Bridge thus making the field/value etc. manipulations possible. In the same time, try do not place the not used controls on the web template (should give small performance improvement) 
- Deploy the custom PR file for [each Siebel applet](Nexus-Bridge-Files-for-the-Open-UI-Framework#custom-applet-physical-renderer-files). //TODO: describe that it is optional
- Build your custom Siebel UI with the help of modern web frameworks. Use the Nexus Bridge classes to display and manipulate the Siebel data and to honor all the existing Siebel business layer logic. 

### Good Practices for Siebel Configuration and Web Development

#### Siebel

* Nexus uses the name of the controls as specified in the Siebel Tools, therefore it is better to specify the names of the controls without spaces. An alternate option that you could consider name the controls as the underlying business components fields.
* The applets' controls and list columns that expose the picklists:
  * `HTML Type` - `Text`, not `Field`
  * `Runtime` - `Y`

*Not tested how Nexus works with unbounded picklists.*

* Form applets. It is better to make all controls visible in `Show Less` mode, otherwise, the control displayed in `Show More` only, could be set in the `Show Less` mode, but the value will not be saved (disappear after `WriteRecord`)
* **Disputable.** Put the `currency code fields` on the applet web template when working with currency fields.

#### Web

* Always `"close"` the popup applet before manipulating with the data on the underlying applet.
* Prefer to manipulate with not formatted values (number, currency, date).
* Do not call the setControlValue on each type in your control, in most scenarios "on blur" update will be enough.

