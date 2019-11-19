### [Home](Home)

# Known Issues and Possible Improvements

* We plan to publish a library as npm package, so a custom application could include the `Nexus Bridge` using the standard web development approach. The *explicit* injection into the `SiebelAppFacade` will be removed from the main class, and to keep the backward compatibility, the separate IIFE build will be done.

* Required (conditionally and unconditionally). The PM property (RequiredControl, IsRequired) from our observations never gets populated. 

* When we invoke the `NewRecord` method on the child business component in M:M context, the association applet is displayed, the `CreateRecord` method creates a new record that will be associated to the parent business component on the write record. As a temporary workaround, the external application could always call the `CreateRecord` method (as it seems in all other cases, the `CreateRecord` is an alias for the `NewRecord`). However, anyway, we need to find a way to handle it internally in Nexus. It seems the Open UI PR does not know that calling the `NewRecord` brings up the association applet in this case, so maybe we could ask Oracle to get this indication at the PM level?

### [Home](Home)