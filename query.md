There are two methods:
	• queryById. It accepts just the value of the row id.
	• query. The query method accepts the objects where keys are controls' names, and values are search criterion, supports also Siebel Query Language expressions

SiebelAppFacade.N19["HLS Case Form Applet"].query({Status: 'A*', Stage: 'A*'})
SiebelAppFacade.N19["HLS Case Form Applet"].query({Status: 'A*', Stage: 'A*', 'Sub Status': 'IS NOT NULL'})
SiebelAppFacade.N19["HLS Case Form Applet"].query({Status: 'A*', Stage: 'A*', InfoChanged: true})

Do we need to do the date conversion inside helper class
SiebelAppFacade.N19["HLS Case Form Applet"].query({ClosedDate: '>11/15/2018'})

Just passing {} does the empty query
