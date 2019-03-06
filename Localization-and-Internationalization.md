* **LOV** - the `setControlValue` method accepts the displayed value.
* **Phone formats**
* **Date Formats** - the `setControlValue` method accepts the dates as formatted values.
* Decimal Separator
* Currency
* **First day of week**. `SiebelApp.S_App.LocaleObject.GetWeekStartDay()`; 0 means Sunday, and 1 means Monday.
* **Months and weekdays translated**
* UTC offset and current time zone
* CKEDITOR control

Seems with everything mentioned above the `SiebelApp.S_App.LocaleObject` and `SiebelApp.S_App.LocaleObject.m_spProfilePS` helps, and also `SiebelApp.S_App.LocaleObject.GetData('PreLoadLocale')` that calls the `SWE Locale Service` Business Service and seems returns all localization data available in Open UI.

There are some differences how Siebel represents and store the some data types, the most prominent is Boolean that stored as Y/N in the database. Other examples are DateTime and Phone. It seems Open UI has a set of the objects to handle these differences, e.g. `SiebelApp.S_App.DatumBoolObject`, `SiebelApp.S_App.DatumPhoneObject`, and `SiebelApp.S_App.DatumUTCDateTimeObject`. They provide not straightforward API, but it seems it is better to use them to minimize the upgrade/internalization risks?

## Conversion

### Getters

* `getMVF` - only primary is converted, as it is not aware of the controls names, but just of the fields. It could be a gap that needs to be closed later.
* `getControlsRecordSet` - does conversion.
* `getCurrentRecordModel` - does conversion.
* `getCurrentRecord` - not yet, maybe it should?
* `getRecordSet` - not yet, maybe it should? 
* `getRawRecordSet` - not yet, maybe it should? 

### Setters

* `setControlValue` - does conversion.

#### Boolean values

The Boolean value are presented in Siebel as **Y** and **N**, sometimes NULL. When the Boolean field exposed as a checkbox control, the user could set the value only to **Y** or **N**; in the same time if value of the field is NULL, for the user it looks the same **N**. We will keep this logic for now, while converting the values from Siebel representation to JS and back.

#### Date and DateTime values

* Nexus does not include any additional libraries that could help with date and datetime conversion. The external application could get the raw/formatted values and the displayed format checking the displayedFormat property of the control. Nexus does the dates and datetimes conversion, when the `convertDates` property of the `settings` object was `true` on the class instantiation. 
* We don't care about UTC values, as both record sets, raw and formatted, contains the values in the user's timezone. 
* If the control has specified Displayed Format, e.g. `Date TimeNoSec`, it affects the formatted record set of the list applet. For the form applet both record sets, formatted and raw, contain raw values.
* Current Nexus will not convert date time value for query criteria. 

#### Phones
