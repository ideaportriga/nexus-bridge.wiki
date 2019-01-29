The Siebel development process remains similar, in high level:
- Configuring View and Applets definitions (including having controls added on the Applet Web Template) using the Siebel Tools.
- Creating the Siebel Open UI Physical Renderers (PR) for View/Applets. 
   - [Instantiate Nexus19 helper class](Creating-a-Nexus19-instance) e.g. as part of the PR or using any other option that's valid per your development approach.
   - Controls that are configured on the Applet Web Template are available for Nexus19 thus making the field/value etc. manipulations possible.
- Build your custom and sophisticated Siebel UI with the help of modern web frameworks. Use Nexus19 classes to display and manipulate the Siebel data and honor all the Siebel business layer logic. 