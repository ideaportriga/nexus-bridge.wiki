### [Home](Home)
  >This guide will help you to setup Nexus19 javascript library. 
  >Local Siebel environment paths are used in the guide samples.
  >
  >**Pre-requisites:** Siebel Client and Tools (e.g. with Sample database. No server side required for a quick start).

1. ### [Download](https://cbox.ideaportriga.lv/oleg.koleskin/n19helper/-/archive/master/n19helper-master.zip) the Nexus19 library project.

1. ### Add the Nexus19 JavaScript library to your Siebel Application
    1. Copy the `n19helper-master/packages/nexus19/dist/N19Helper.js` to your custom scripts Siebel folder e.g. `C:\Siebel\[version]\Client\public\SCRIPTS\siebel\custom\`

**Note:** *This is a compiled Nexus19 class. However you can [compile the class](Compiling-Nexus19-Class) on your own and per your needs*
    1. Use Siebel Client to add the N19Helper.js reference in Siebel Open UI Manifest as follows:
        - under `Administration - Application > Manifest Files` 
        >- add a new record with: 
        ><br>**Name:** `siebel/custom/N19Helper.js`
       
        - under `Administration - Application > Manifest Administration` 
          <br> (**Note**: there might be already `PLATFORM INDEPENDENT` record with multiple files defined. You need to create a new one specifically for Nexus19 files, as described below)
       >- add a new record under **UI Objects** with: 
       >    <br>**Name:** `PLATFORM INDEPENDENT`
       >    <br>**Usage Type:** `Common`
       >    <br>**Type:** `Application`

       >- add a new record under **Object Expression** with:
       >    <br>**Level:** `1`

       >- add a new record under **Files** with:
       >    <br>**Name:** `siebel/custom/N19Helper.js`

    1. Empty browser cache and hard reload 
    <br>*(e.g. using Chrome: press F12, then right-click a browser Refresh button and press ‘Empty Cache and Hard Reload’)*
    1. Restart Siebel Client application
    1. Type `SiebelAppFacade.N19Helper` in the Chrome Developer Tools console. You should see a class description in response, meaning that Nexus19 library is setup successfully: ![Nexus 19 Helper Class successfull setup](/img/N19Success.png)

1. ### (optional) Import a Nexus19 Siebel Business Service into your Siebel Application Repository
    The `N19 BS` business service provides extra methods(like business component refresh; returning MVG field, etc) that can be used in applications built using Nexus19 library. See [more details here](Nexus19-Siebel-Business-Service).
    1. Use Siebel Tools to import the `n19helper-master/dist/SIF/N19 BS.sif` project to your Siebel Repository through menu `Tools > Import from Archive`
    1. Add a `ClientBusinessService[n]` Application user property to allow the `N19 BS` business service use in your Siebel Application. 
        <br><br>    *For example, if you have a Siebel Public Sector application - use Siebel Tools to find `Siebel Public Sector` Application and add a new User Property record with the following attributes:*<br>
            ***Name:** `ClientBusinessService[n]` where [n] is a sequential number [(see Bookshelf)](https://docs.oracle.com/cd/B40099_02/books/ToolsDevRef/ToolsDevRef_UserProps5.html)*<br>
            ***Value:** `N19 BS`*

    1. Compile(Siebel IP16 and earlier) or Deliver(Siebel IP17+) the 
        * imported `Nexus19` project
        * Application object to which you've added user property

1. ### That's it!
    You can also explore lightweight Nexus19 library usage [examples](Quick-Start-Examples).

### [Home](Home)