* **LOV** - the `setControlValue` method accepts the displayed value.
* Phone formats
* **Date Formats** - the `setControlValue` method accepts the dates as formatted values.
* Decimal Separator
* Currency
* First day of week
* Months and weekdays translated
* UTC offset and current time zone
* CKEDITOR control

Seems with everything mentioned above the `SiebelApp.S_App.LocaleObject` and `SiebelApp.S_App.LocaleObject.m_spProfilePS` helps.

There are some differences how Siebel represents and store the some data types, the most prominent is Boolean that stored as Y/N in the database. Other examples are DateTime and Phone. It seems Open UI has a set of the objects to handle these differences, e.g. `SiebelApp.S_App.DatumBoolObject`, `SiebelApp.S_App.DatumPhoneObject`, and `SiebelApp.S_App.DatumUTCDateTimeObject`. They provide not straightforward API, but it seems it is better to use them to minimize the upgrade/internalization risks?

## Conversion

### Boolean values
