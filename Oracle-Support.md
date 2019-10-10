### [Home](Home)

## Oracle Support for the Nexus Bridge approach
The standard Siebel approach for UI creation is doing required configuration in Siebel Tools and having Siebel automatically render UI for you. If this approach does not work, you can raise tickets to Oracle Support and they investigate and resolve those tickets with you. 

If you write your own custom code for rendering parts of the UI using jQuery, and your code does not work, Oracle Support won't be able to help you.  In that case, official Oracle support ends with the documented methods and properties of Open UI.

The same approach applies to the custom code written using React, Vue.js or Angular as well as the Nexus Bridge code itself: solving defects in this code is not Oracle's responsibility.

To make the boundaries of Oracle support very clear, we have documented all the Open UI methods and properties the Nexus Bridge depended on and started the process of review with Oracle, answering two questions:
1. can we use a particular property/method;
1. is particular Open UI property/method likely to change in the future, breaking our code.

You can view the document [here](https://docs.google.com/a/ideaportriga.lv/spreadsheets/d/e/2PACX-1vTeJa5etfipEWR3Mcs7SRklyBG6l463EBn57_fl13BwDJJWT27lrr0wO4GSrdH19a9FmjEMBNf1LmUY/pubhtml). 

As long as you understand the boundaries of the Oracle Support for the Nexus Bridge and agree to those, Oracle does not object to the approach of customizing PRs using React, Vue.js, and Angular and having the Nexus Bridge as a wrapper of PMs.

Our ultimate goal is that Oracle takes over the support for the Nexus Bridge, making it the official way for rendering UI using modern web frameworks.

### [Home](Home)