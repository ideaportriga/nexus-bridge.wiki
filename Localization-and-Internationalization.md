* **LOV** - the `setControlValue` method accepts the displayed value.
* *Phone formats*. **Test displaying the extensions numbers**.
* **Date Formats** - the `setControlValue` method accepts the dates as formatted values.
* Number Decimal/Grouping Separator
* Currency. Currency Decimal/Grouping Separator
* **First day of week**. `SiebelApp.S_App.LocaleObject.GetWeekStartDay()`; 0 means Sunday, and 1 means Monday.
* **Months and weekdays translated**
* UTC offset and current time zone
* CKEDITOR control
* *The scenario when OM is ENU, but the employee's preferred locale is different*

Seems with everything mentioned above the `SiebelApp.S_App.LocaleObject` and `SiebelApp.S_App.LocaleObject.m_spProfilePS` helps, and also `SiebelApp.S_App.LocaleObject.GetData('PreLoadLocale')` that calls the `SWE Locale Service` Business Service and seems returns all localization data available in Open UI.

There are some differences how Siebel represents and store some data types, the most prominent is Boolean that stored as Y/N in the database. Other examples are DateTime and Phone. It seems Open UI has a set of the objects to handle these differences, e.g. `SiebelApp.S_App.DatumBoolObject`, `SiebelApp.S_App.DatumPhoneObject`, and `SiebelApp.S_App.DatumUTCDateTimeObject`. They provide not straightforward API, but it seems it is better to use them to minimize the upgrade/internalization risks?

## Conversion

### Nexus Locale Data

Nexus returns localization information in `localeData` property.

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

* Nexus does not include any additional libraries that could help with date and datetime conversion. The external application could get the raw/formatted values and the displayed format checking the displayedFormat property of the control. Nexus does the dates and datetimes conversion when the `convertDates` property of the `settings` object was `true` on the class instantiation. 
* We don't care about UTC values, as both record sets, raw and formatted, contains the values in the user's timezone. 
* If the control has specified Displayed Format, e.g. `Date TimeNoSec`, it affects the formatted record set of the list applet. For the form applet both record sets, formatted and raw, contain raw values.
* Current Nexus will not convert date time value for query criteria. 

#### Phones

Phones do not have a special type of control; therefore the phones numbers could be identified only by the data type of the business component field. Currently, this attribute is returned only by the getControls method, for phone fields, the returned value is `phone` that could be compared to `siebConsts.get("SWE_CTRL_PHONE").toLowerCase()`.

We don't need to apply any special conversion for getting or setting the phone number, as the current Nexus'19 behavior is the same as for Siebel Application (described in the Siebel Applications Administration Guide).

Note: One exception is displaying the phone numbers from the locale country when the instance of Nexus Bridge class is based on the form applet, as currently for some reasons the GetRecordSet method for the form applet returns not formatted values. Therefore such phones will be displayed in full format (including country code), and at the same time, regular Siebel form applet displays the values without the country code. If needed, this difference could be handling in the `_getJSValue` method, however now it is not worth, as mainly in Nexus Bridge we use the Siebel List Applets where the behavior is correct.

Note: Nexus Bridge returns the local country phone format as the `localedData.localCountryPhoneCode`, example value is `+44`.

### Numbers
By default the `getCurrentRecordModel` and `getControlsRecordSet` methods return formatted values for list value.
When the `returnRawNumbers` property of the `settings` object was `true` on the class instantiation, they return the not formatted values. 

When the not formatted values are returned, the application needs to format it by itself. So tThe application needs to check the `localeObject` to find the numbers decimal and grouping separators.

### Currencies
By default the `getCurrentRecordModel` and `getControlsRecordSet` methods return formatted values for list value.
When the `returnRawCurrencies` property of the `settings` object was `true` on the class instantiation, they return the not formatted values.

When the not formatted values are returned, the application needs to format it by itself. So the application needs to check the `localeObject` to find the currencies decimal and grouping separators, and also `currencyCode` and `currencyCodeField` controls' attributes.
