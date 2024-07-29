There are two types of conversions done by the Nexus Bridge:

* **Implicit**. Most of the Nexus Bridge methods always convert the the [Boolean values](#Boolean-values).

* **Explicit**. The conversion is done only when the instance of the Nexus Bridge was created with some of the following settings:

	* [`convertDates`](#date-and-datetime-values)

	* [`returnRawNumbers`](#numbers) and [`returnRawIntegers`](#numbers)

	* [`returnRawCurrencies`](#currencies)

### The Nexus Bridge methods and supported conversions

* `getMVF` - only implicit conversion of `SSA Primary Field`.

* `getControlsRecordSet` - does implicit conversion and also explicit when required.

* `getCurrentRecordModel` - does implicit conversion and also explicit when required.

* `getCurrentRecord` - returned values are not converted.

* `getRecordSet` - returned values are not converted. 

* `getRawRecordSet` - returned values are not converted by NexusBridge, bet `pm.Get('GetRawRecordSet')` used there already returns not formatted values.

* `setControlValue` - does implicit conversion and also explicit when required.

#### Boolean values

The Boolean value are presented in Siebel as **Y** and **N**, or NULL. When the Boolean field exposed as a checkbox control, the user can set the value only to **Y** or **N**; and NULL looks the same as **N**. The same logic is applied for conversion.

For Boolean fields use controls with HTML Type Checkbox to get the Boolean values converted.

#### Date and DateTime values

* Nexus does not include any additional libraries that can help with date and datetime conversion. 
* When the `convertDates` property of the `settings` object was `true` on the class instantiation, the instances of JavaScript Date Objects are returned by the Nexus Bridge methods that supports explicit conversion. 
* When your application needs to display formatted values, it can check the [`localeObject`](Multilingual-Deployments) Nexus Bridge property to find the date and date time formats. Take into account that the control also has the `displayedFormat` property, and the value of this property takes precedence over format specified in the `localeObject`. 
* The values are not converted when used as search criteria.
* Both record sets, raw and formatted, return the values in the user's timezone. 
* Your application can get the raw/formatted values and the displayed format checking the displayedFormat property of the control. 
* Please consider that you need to set the correct field type on the business component (DTYPE_DATE, DTYPE_DATETIME, and DTYPE_UTCDATETIME). Otherwise, OpenUI creates text control, and the conversion will not be applied. Also the control should have the Runtime property set to True. If conversion is not applied, check if the rendered control has calendar icon in pure OpenUI.

#### Numbers

* When the `returnRawNumbers` / `returnRawIntegers` property of the `settings` object was `true` on the class instantiation, not formatted number and integer values are returned as strings (e.g., 12,345 will be returned as 12345) by the Nexus Bridge methods that supports explicit conversion. 

* When your application needs to format raw values, it can check the [`localeObject`](Multilingual-Deployments) Nexus Bridge property to find the numbers decimal and grouping separators.

#### Currencies

* When the `returnRawCurrencies` property of the `settings` object was `true` on the class instantiation, not formatted values are returned by the Nexus Bridge methods that supports explicit conversion. 

* When your application needs to format raw values, it can check the [`localeObject`](Multilingual-Deployments) Nexus Bridge property to find the currency decimal and grouping separators. Also it can check the `currencyCodeField` control property to learn where to find the Currency Code (EUR, USD, etc.) for the value in this control. 

* Ensure that all used currency fields have Currency Code Field specified. Otherwise, the value will not be converted.

#### Phones

* Phones do not have a special type of control and can be identified only by the data type of the business component field. This attribute is returned by the getControls method, the returned value is `phone` that can be compared to `siebConsts.get("SWE_CTRL_PHONE").toLowerCase()`.

* The Nexus Bridge does not do any conversion for getting or setting the phone number, and now the Nexus Bridge behavior is the same as in the regular Siebel Application (described in the Siebel Applications Administration Guide). 