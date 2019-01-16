This guide will help you setting up Nexus19 javascript helper class with optional Siebel Business Service (N19 BS)

*  **Pre-requisites:** Siebel Client and Tools (e.g. with Sample database. No server side required for a quick start).

1. [Download](https://cbox.ideaportriga.lv/oleg.koleskin/n19helper/-/archive/master/n19helper-master.zip) the Nexus19 library project.
1. Add a Nexus19 javascript helper library to your Siebel Application as follows:
    1. Copy the `n19helper\dist\N19Helper.min.js` to `siebel/custom/Nexus19/`
<br>**Note:** *This is a compiled N19 class. You can compile the class on your own and per your needs, using Node.js - [see wiki](url).*
    1. Add references to the `siebel/custom/Nexus19/N19Helper.min.js` file in Siebel Manifest files
    1. Add references to the `N19Helper.min.js` under `PLATFORM INDEPENDENT`  in Siebel Manifest administration
    1. Empty browser cache and hard reload (e.g. using Chrome: press F12, then right-click a browser Refresh button and press ‘Empty Cache and Hard Reload’)
    1. Start/Restart Siebel Client application
    1. Type `SiebelAppFacade.N19Helper` in the Chrome Developer Tools console. You should see class description in response, meaning that Nexus19 library is setup successfully:
1. Add a Nexus19 Siebel project to your Siebel Application Repository as follows:
    1. Import the “n19helper\SIF\N19 BS.sif”  project to your Siebel Repository
    1. Add a ‘ClientBusinessService[n]’ Application user property to allow the ‘N19 BS’ business service use in you Siebel Application. 
<br><br>For example, if you have a Siebel Public Sector application - use Siebel Tools to find “Siebel Public Sector” Application and add a new User Property record with the following attributes:
<br>**Name:** `ClientBusinessService[n]` where [n] is a sequential number [(see Bookshelf )](https://docs.oracle.com/cd/B40099_02/books/ToolsDevRef/ToolsDevRef_UserProps5.html)
<br>**Value:** `N19 BS`
1. Compile SRF


