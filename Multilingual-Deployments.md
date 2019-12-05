At least the following needs to be taken into account when working with multilingual Siebel Deployment: 
* Date and Time formats
* Numbers and Currencies decimal/grouping separators
* First day of week
* Months and weekdays translations

Nexus returns some useful localization information in the `localeData` property.

![Locale Data](img/localeData.png)


The following settins could be helpful when you are working in multilingual deployments:

* [`convertDates`](./Conversions#date-and-datetime-values)

* [`returnRawNumbers`](./Conversions#numbers)

* [`returnRawCurrencies`](./Conversions#currencies).

