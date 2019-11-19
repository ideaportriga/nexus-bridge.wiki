### [Home](Home)

## Oracle Support for the Nexus Bridge approach

The standard Siebel approach for UI creation is doing required configuration in Siebel Tools and having Siebel automatically render UI for you. If this approach does not work, you can raise tickets to Oracle Support and they investigate and resolve those tickets with you. 

If you write your own custom code for rendering parts of the UI using jQuery PR, and your code does not work as you expect, Oracle Support won't be able to help you.  In that case, official Oracle support ends with the documented methods and properties of Open UI.

The same approach applies to the custom code written using React, Vue.js or Angular as well as the Nexus Bridge code itself: solving defects in this code is not Oracle's responsibility.

Siebel team at Oracle has reviewed the code of the Nexus Bridge JS library and how it uses the Open UI methods and properties. Based on our comments, the Nexus Bridge developers refactored the code, and now all major Oracle concerns have been addressed. Oracle does not object Siebel customers building custom PRs using various JavaScript frameworks and the Nexus Bridge, as long as the customers are aware of the following:
1. Nexus Bridge is not an Oracle product, and Oracle Support won't address the service requests related to it. 
2. Your custom PR application is not an Oracle product, and Oracle Support won't address the service requests related to it. 
3. Building custom PR application requires expertise both in the web framework of choice and the Siebel Open UI framework, especially if a customer decides to build complex custom PR applications. 

