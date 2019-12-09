Some of available methods that could be used to query the business component:

* `queryById(id, cb)`. The first parameter is the value of row id of the record to be found. Send the empty string to make the empty query (similar result as ClearToQuery/ExecuteQuery in eScript).

* `queryByIdSync(id)`. The input parameter is the value of row id or the array of the row id of the records to be found. Returns the amount of found records.

* `queryBySearchExprSync(expr)`. Does the query using the input parameter as search expression. The search expression could be any valid search expression, e.g. `Status LIKE 'A*' OR Stage LIKE 'A*'`.

* `query(obj, cb)`. The query method accepts the objects where keys are controls' names, and values are search criterion, supports also Siebel Query Language expressions, there are examples:
  * SiebelAppFacade.N19["HLS Case Form Applet"].query({Status: 'A*', Stage: 'A*'})
  * SiebelAppFacade.N19["HLS Case Form Applet"].query({Status: 'A*', Stage: 'A*', 'Sub Status': 'IS NOT NULL'})
  * SiebelAppFacade.N19["HLS Case Form Applet"].query({Status: 'A*', Stage: 'A*', InfoChanged: true})
  * SiebelAppFacade.N19["HLS Case Form Applet"].query({ClosedDate: '>11/15/2018'}). The date criterion accepts the Siebel formatted date. Do we need to do the date conversion inside the helper class or is it should be done in the external application?
  * obj.popupAppletN19.query({'Last Name': 'LIKE A* OR [First Name] LIKE A*'}) - an example of query with the OR condition.
  * Just passing {} does the empty query. It could be used to refresh the screen (but helper also provides another methods)

* `requery(name)` and `refresh(name)` - method to requery and refresh the given business component on the Server. Uses the `N19 BS` Siebel Tools business service.
  
Both asynchronous query methods - `queryById` and `query` - returns promise, the resolved promise returns the amount of the records in the recordset. 
