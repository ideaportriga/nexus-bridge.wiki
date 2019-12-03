Server-side rendered HTML could appear for a short time while loading the view; to eliminate this blinking you could modify the existing web templates or create the custom web templates.

You can use two approaches:

* Hide the applet div in the Web Template `<div style='display:none;'>`

* Deploy Light Web Temlates

## List Applet Light Web Template (optional)

We need to have something in the template file to avoid the error that the template is empty, so it is:

*This template could be applied also to pick applet, assoc applets, and mvg applets.*

## Form Applet Light Web Template (optional)

For now we need the `form-applet-layout` just to parse the HTML to identify the required controls. When the required controls will be available in PM property, we could use the same web template as for list applets (above).

Old syntax:
```html
<div style='display:none;'>
  <swe:form-applet-layout></swe:form-applet-layout>
</div>
```

New syntax:
```html
<div style='display:none;'>
  <div od-type="form-applet-layout"/>
</div>
```

### Modifying the Siebel Web Templates (optional)

To modify the existing web templates, wrap the existing web template with the hidden div:

```html
<div style='display:none;'>
  .. the code of existing template
</div>
```


*Note: *