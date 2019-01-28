The Siebel development process remains similar, in high level:
- Configuring Views and Applets definitions (including having controls added on the Applet Web Template) using the Siebel Tools.
- Creating Open UI Presentation Renderers for Views\Applets. 
   - Instantiate Nexus19 helper class as part of the PR.
   - Controls that are configured on the Applet Web Template are available for Nexus19 thus making field\value etc. manipulations possible.
- Use PRs to build a custom application using modern web frameworks. Manipulate Siebel data, trigger functionality and be aware of existing business layer logic using Nexus19 classes. 