**Minimal prerequisites:** Siebel Client and Tools. No server side required for a quick start. Local Siebel environment paths are used in the guide samples.

1. Copy file [`NBDefaultAppletPR.js`](https://raw.githubusercontent.com/ideaportriga/nexus-bridge/master/packages/nexus-bridge/SIEBEL/PUBLIC/NBDefaultAppletPR.js) into your `CUSTOM` folder.

1. [Go to Packages screen](../../../orgs/ideaportriga/packages). Click on the [`nexus-bridge` package](/ideaportriga/nexus-bridge/packages/64662). Download the archive displayed under the Assets.

1. Add the Nexus Bridge JavaScript library to your Siebel Application:

    * Copy the `/packages/nexus-bridge/dist/NexusBridge.js` to your custom scripts Siebel folder e.g. `C:\Siebel\[version]\Client\public\SCRIPTS\siebel\custom\`. **Note:** *This is a compiled Nexus Bridge class. However you can [compile the class](Compiling-Nexus-Bridge) on your own and per your needs*

    * Use Siebel Client to add the NexusBridge.js reference in Siebel Open UI Manifest as follows:
       * under `Administration - Application > Manifest Files` add a new record with: 
         * **Name:** `siebel/custom/NexusBridge.js`
       
       * under `Administration - Application > Manifest Administration` add a new record under **UI Objects** with: 
         * **Name:** `PLATFORM INDEPENDENT`
         * **Usage Type:** `Common`
         * **Type:** `Application`
         **Note**: there might be already `PLATFORM INDEPENDENT` record with custom files defined. In this case you will need to reuse it
         * add a new record under **Object Expression** with: **Level:** `1`
         * add a new record under **Files** with: **Name:** `siebel/custom/NexusBridge.js`

    * Empty browser cache and hard reload *(e.g. using Chrome: press F12, then right-click a browser Refresh button and press ‘Empty Cache and Hard Reload’)*

    * Restart Siebel Client application

    * Type `SiebelAppFacade.NexusBridge` in the Chrome Developer Tools console. You should see a class description in response, meaning that Nexus Bridge library is setup successfully.

1. (optional) Import a Nexus Bridge Siebel Business Service into your Siebel Application Repository
    The `N19 BS` business service provides extra methods(like business component refresh; returning MVG field, etc) that can be used in applications built using Nexus Bridge library. See [more details here](Nexus19-Siebel-Business-Service).
    * Use Siebel Tools to import the `/packages/nexus-bridge/SIEBEL/SIF/N19 BS.sif` project to your Siebel Repository through menu `Tools > Import from Archive`
    * Add a `ClientBusinessService[n]` Application user property to allow the `N19 BS` business service use in your Siebel Application. 
        *For example, if you have a Siebel Public Sector application - use Siebel Tools to find `Siebel Public Sector` Application and add a new User Property record with the following attributes:*<br>
            ***Name:** `ClientBusinessService[n]` where [n] is a sequential number [(see Bookshelf)](https://docs.oracle.com/cd/B40099_02/books/ToolsDevRef/ToolsDevRef_UserProps5.html)*<br>
            ***Value:** `N19 BS`*

    * Compile (Siebel IP16 and earlier) or deliver (Siebel IP17+):
        * imported `Nexus Bridge` project
        * Application object to which you've added user property

1. That's it! You can also explore lightweight Nexus Bridge library usage [examples](Quick-Start-Examples).

