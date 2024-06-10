### 1. Create a ```JavaScript``` file and upload to your Dataverse environment
```js
"use strict";
var FindUserId = (function () {
    "use strict";
    async function OnOpen(executionContext) {
    }
    async function OnLoad(executionContext) {
    }
    async function OnClickFind(executionContext) {
    }
    async function OnClickClose(executionContext) {
    }
    return {
        OnOpen,
        OnLoad,
        OnClickFind,
        OnClickClose
    }
})();
```
### 2. Drag and drop controls to Dataverse Dialog Builder as the picture below

![00](https://github.com/phuocle/DataverseDialogBuilder/wiki/images/examples/1/00.png)

|#|Control|Properties
|:-|:-|:-
|1|[Metadata](Metadata)|![01](https://github.com/phuocle/DataverseDialogBuilder/wiki/images/examples/1/01.png)
|2|[Parameter](Parameter)|![02](https://github.com/phuocle/DataverseDialogBuilder/wiki/images/examples/1/02.png)
|3|[Parameter](Parameter)|![03](https://github.com/phuocle/DataverseDialogBuilder/wiki/images/examples/1/03.png)
|4|[Event](Event)|![04](https://github.com/phuocle/DataverseDialogBuilder/wiki/images/examples/1/04.png)
|5|[Event](Event)|![05](https://github.com/phuocle/DataverseDialogBuilder/wiki/images/examples/1/05.png)
|6|[Event](Event)|![06](https://github.com/phuocle/DataverseDialogBuilder/wiki/images/examples/1/06.png)
|7|[Label](Label)|![07](https://github.com/phuocle/DataverseDialogBuilder/wiki/images/examples/1/07.png)
|8|[Label](Label)|![08](https://github.com/phuocle/DataverseDialogBuilder/wiki/images/examples/1/08.png)
|9|[Tab](Tab)|![09](https://github.com/phuocle/DataverseDialogBuilder/wiki/images/examples/1/09.png)
|10|[Section](Section)|![10](https://github.com/phuocle/DataverseDialogBuilder/wiki/images/examples/1/10.png)
|11|[Textbox](Textbox)|![11](https://github.com/phuocle/DataverseDialogBuilder/wiki/images/examples/1/11.png)
|12|[Textbox](Textbox)|![12](https://github.com/phuocle/DataverseDialogBuilder/wiki/images/examples/1/12.png)
|13|[Button](Button)|![13](https://github.com/phuocle/DataverseDialogBuilder/wiki/images/examples/1/13.png)
|14|[Button](Button)|![14](https://github.com/phuocle/DataverseDialogBuilder/wiki/images/examples/1/14.png)

### 3. Update ```JavaScript``` code
```js
"use strict";
var FindUserId = (function () {
    "use strict";
    async function OnOpen(executionContext) {
        const options = {
            position: 1,
            width: 600,
            height: 270
        };
        const { userName } = Xrm.Utility.getGlobalContext().userSettings;
        const params = {
            pl_input_user_name: userName
        };
        const result = await Xrm.Navigation.openDialog("pl_find_user_id", options, params);
        if (result?.parameters?.pl_output_user_id?.length > 0) {
            //continue working with the user id you found ...
        }
    }
    async function OnLoad(executionContext) {
        const formContext = executionContext.getFormContext();
        const pl_input_user_name = formContext.getAttribute("pl_input_user_name").getValue();
        formContext.getAttribute("pl_textbox_user_name").setValue(pl_input_user_name);
    }
    async function OnClickFind(executionContext) {
        const formContext = executionContext.getFormContext();
        const userName = formContext.getAttribute("pl_textbox_user_name").getValue();
        const fetchData = {
            fullname: userName
        };
        let fetchXml = `
<fetch version='1.0' output-format='xml-platform' mapping='logical' distinct='false'>
  <entity name='systemuser'>
    <attribute name='systemuserid'/>
    <filter type='and'>
      <condition attribute='fullname' operator='eq' value='${fetchData.fullname}'/>
    </filter>
  </entity>
</fetch>
`;
        fetchXml = "?fetchXml=" + encodeURIComponent(fetchXml);
        Xrm.Utility.showProgressIndicator("Processing ...");
        const response = await Xrm.WebApi.retrieveMultipleRecords("systemuser", fetchXml);
        Xrm.Utility.closeProgressIndicator();
        if (response.entities.length === 1) {
            const entity = response.entities[0];
            userId = entity.systemuserid;
            formContext.getAttribute("pl_textbox_user_id").setValue(userId.toUpperCase());
            formContext.getAttribute("pl_output_user_id").setValue(userId.toUpperCase());
        }
        else {
            formContext.getAttribute("pl_textbox_user_id").setValue(null);
            formContext.getAttribute("pl_output_user_id").setValue(null);
        }
    }
    async function OnClickClose(executionContext) {
        const formContext = executionContext.getFormContext();
        formContext.ui.close();
    }
    return {
        OnOpen,
        OnLoad,
        OnClickFind,
        OnClickClose
    }
})();
```

### 4. Explain code
* You used ```Xrm.Navigation.openDialog``` to open the dialog with logical name ```pl_find_user_id``` that you already define in ```Metadata number 1```
* All your knowledge of ```JavaScript``` remains the same as what you're already familiar with develop ```Main``` form
* Make sure you check the syntax [openDialog](openDialog) for more information

### 5. The picture below show when you open ```Dialog``` built by ```Dataverse Dialog Builder```

![dialog](https://github.com/phuocle/DataverseDialogBuilder/wiki/images/examples/1/dialog.png)

### 6. And, when user click the ```Find``` button. The code ```FindUserId.OnClickFind``` execute by your define``` Event number 5```)

![dialog2](https://github.com/phuocle/DataverseDialogBuilder/wiki/images/examples/1/dialog2.png)

### 7. Finally, the ```result``` object after user click the ```Close``` button. The code ```FindUserId.OnClickClose``` execute by your define ```Event number 6```)

![result](https://github.com/phuocle/DataverseDialogBuilder/wiki/images/examples/1/result.png)

### 8. Add ```Dialog``` to your solution and ready to deploy to another environment

![solution1](https://github.com/phuocle/DataverseDialogBuilder/wiki/images/examples/1/solution1.png)

![solution2](https://github.com/phuocle/DataverseDialogBuilder/wiki/images/examples/1/solution2.png)

### 9. Check solution [DataverseDialogBuilder.Examples.sln](https://github.com/phuocle/DataverseDialogBuilder/DataverseDialogBuilder.Examples) to see the final code