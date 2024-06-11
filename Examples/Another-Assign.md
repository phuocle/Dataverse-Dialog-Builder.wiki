After the [first example](Find-User-Id), you already familiar with ```Dataverse Dialog Builder```.  In this example, we demonstrate how you can move between each tab.

The ```Dialog``` we should build like this\
![dialog](https://github.com/phuocle/Dataverse-Dialog-Builder/wiki/images/examples/2/dialog.gif)

* This dialog includes a header, subheader, tab header, and tab footer. On the first tab, you’ll find an optionset control that automatically populates the value ```Me```.
The ```Next button``` is currently invisible. The ```Assign to Me button``` is visible. When clicked, it closes the dialog and confirms the action as ```Assign to Me```.

* If you change the optionset value to ```User or Team```, the ```Next button``` becomes visible, and the ```Assign to Me button``` disappears. Clicking the ```Next button``` will navigate to the second tab where you can select either a ```User``` or ```Team``` record. On this tab, you can also click the ```Back button``` to return to the first tab. Additionally, clicking the ```Assign button``` will perform the ```Assign``` action and closes the dialog.

* In any case, you can always click the ```Cancel button``` to cancel the ```Another Assign``` action.

Let's get started building a dialog using ```Dataverse Dialog Builder```.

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

### 2. Drag and drop controls to ```Dataverse Dialog Builder``` as the picture below

![00](https://github.com/phuocle/Dataverse-Dialog-Builder/wiki/images/examples/2/00.png)
```