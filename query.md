There are two query methods:
* queryById. It accepts just the value of the row id.
* query. The query method accepts the objects where keys are controls' names, and values are search criterion, supports also Siebel Query Language expressions, there are examples:
  * SiebelAppFacade.N19["HLS Case Form Applet"].query({Status: 'A*', Stage: 'A*'})
  * SiebelAppFacade.N19["HLS Case Form Applet"].query({Status: 'A*', Stage: 'A*', 'Sub Status': 'IS NOT NULL'})
  * SiebelAppFacade.N19["HLS Case Form Applet"].query({Status: 'A*', Stage: 'A*', InfoChanged: true})
  * SiebelAppFacade.N19["HLS Case Form Applet"].query({ClosedDate: '>11/15/2018'}). The date criterion accepts the Siebel formatted date. Do we need to do the date conversion inside the helper class or is it should be done in the external application?
  * obj.popupAppletN19.query({'Last Name': 'LIKE A* OR [First Name] LIKE A*'}) - an example of query with the OR condition.
  * Just passing {} does the empty query. It could be used to refresh the screen (but helper also provides another methods)
  
