# What is Nexus19
Nexus19 is a js library that works on top of Siebel Presentation Model, decouples the Siebel Physical Renderer, and allows to build UI for Siebel using any modern JS framework. At the moment of writing, the Siebel PR still effective when used with Nexus19; however, it is not visible. There are some plans in mind to get rid of jQueryUI/PR as much as possible, maybe even skipping loading the jQueryUI files. 

# Sample
[This video](https://www.youtube.com/watch?v=P6EAtZ0CN7k) shows HLS Case Form Applet rendered with VUE.JS instead of jQuery. On the top of the view the regular HLS Case List Applet. 

# Scope
This Wiki describes the helper class and its methods, the class loading in Siebel, and also the common default applet/view PRs. It doesn't describe how the web application could be built or loaded. 
 