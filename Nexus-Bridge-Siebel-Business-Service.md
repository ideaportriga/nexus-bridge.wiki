The `N19 BS` business service has 3 methods:
* Refresh
* Requery
* ReturnMVGField

## Method Refresh

Calls the `RefreshBusComp` method on the specified by the `name` input parameter business component in the active business object.

## Method Requery

Does the empty query on the specified by the `name` input parameter business component in the active business object.

## Method ReturnMVGField

This method should be called using the `getMVF` method of the Nexus Bridge class that returns the promise.

There are two input parameters
1. Array of the ID
2. Object where keys are the control names, and values the array of the fields names to be returned to which Id and SSA Primary Field are always added.
3. Optional boolean parameter - useActiveBO. If true, the first parameter is ignored.

Example code to call the `getMVF` method 
```js
  const ret = await nexus.getMVF(
  nexus.getRawRecordSet().map(el => el.Id),
  {
    Organization: ['Organization', 'Organization Id'],
    'Sales Rep': ['Active Login Name', 'First Name', 'Last Name'],
    'Benefit Plan': []
  });
```

The example of the output
```js
{
  "9SIA-83L7P": {
    "Organization": [],
    "Sales Rep": [
      {
        "Active First Name": "Ted", 
        "Active Last Name": "Arnold", 
        "Active Login Name": "TARNOLD", 
        Id: "7SIA-5DZZ2", 
        "SSA Primary Field": true
      },
      {
        ...
      }
    ],
    "Benefit Plan": []
  }
}
```
For now, only `SSA Primary Field` is converted Y/N => true/false and otherwise. Other fields are not converted.

