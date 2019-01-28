The Siebel development process remains similar, in high level:
- Configuring View and Applets definitions (including having controls added on the Applet Web Template) using the Siebel Tools.
- Creating the Siebel Open UI Physical Renderers (PR) for View/Applets. 
   - *Optionally depending on your development approach.* Instantiate Nexus19 helper class as part of the PR.
   - Controls that are configured on the Applet Web Template are available for Nexus19 thus making the field/value etc. manipulations possible.
- Use PRs to initialize your custom application built with the modern web frameworks. Using the Nexus19 classes you can display and manipulate the Siebel data honoring all logic in Siebel business layer. 