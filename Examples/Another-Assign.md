After the [first example](Find-User-Id), you already familiar with ```Dataverse Dialog Builder```.  In this example, we demonstrate how you can move between each tab.

The ```Dialog``` we should build like this\
![dialog](https://github.com/phuocle/Dataverse-Dialog-Builder/wiki/images/examples/2/dialog.gif)


### 1. Create a ```JavaScript``` file and upload to your Dataverse environment
```js
"use strict";
var AnotherAssign = (function () {
    "use strict";
    async function OnOpen(executionContext) {
    }
    async function OnLoad(executionContext) {
    }
    async function OnClickCancel(executionContext) {

    }
    return {
        OnOpen,
        OnLoad,
        OnClickCancel
    }
})();
```