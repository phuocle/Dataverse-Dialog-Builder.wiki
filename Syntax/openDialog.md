# Syntax
```js
Xrm.Navigation.openDialog(dialogName, dialogOptions, dialogParameters).then(successCallback, errorCallback);
```

# Parameters
## dialogName
A ```logical name``` that you define in the ```Metadata``` control.

## dialogOptions
The dialogOptions object contains the following values.

| Name | Type | Description |
| --- | --- | --- |
| `width` | Number or Object | (```Required```) The width of dialog. To specify the width in pixels, just type a numeric value. To specify the width in percentage, specify an object of type SizeValue with the following properties:<br />- `value`: The numerical value of type Number.<br />- `unit`: The unit of measurement of type String. Specify `%` or `px`. Default value is `px`.|
| `height` | Number or Object | (```Required```) The height of dialog. To specify the height in pixels, just type a numeric value. To specify the width in percentage, specify an object of type SizeValue with the following properties:<br />- value: The numerical value of type Number.<br />- unit: The unit of measurement of type String. Specify `%` or `px`. Default value is `px`.|
| `position` | Number | (```Required```) Specify `1` to open the dialog in center; `2` to open the dialog on the far side.|

## dialogParameters
An object that you want to pass to dialog. You can access ```dialogParameters``` in the event ```OnLoad```.

# Return Value
Promise resolves when the dialog is closed. An object ```parameters``` passed to the result.