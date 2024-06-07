1. Create ```JavaScript``` file and upload to your Dataverse environment
```js
var FindUserId = (function () {
    async function OnOpen(executionContext) {
    }
    async function OnLoad(executionContext) {
    }
    async function OnClickOk(executionContext) {
    }
    async function OnClickCancel(executionContext) {
    }
    return {
        OnOpen,
        OnLoad,
        OnClickOk,
        OnClickCancel
    }
})();
```
2. Drag and drop controls to Dataverse Dialog Builder as the picture below

![00](https://github.com/phuocle/DataverseDialogBuilder/wiki/images/examples/1/00.png)


|#|Control|Properties
|:-|:-|:-
|1|Metadata|![01](../wiki/Examples/images/1/01.png)
|2|Parameter|![02](../wiki/Examples/images/1/02.png)
|3|Parameter|![03](../wiki/Examples/images/1/03.png)
|4|Event|![04](../wiki/Examples/images/1/04.png)
|5|Event|![05](../wiki/Examples/images/1/05.png)
|6|Event|![06](../wiki/Examples/images/1/06.png)
|7|Label|![07](../wiki/Examples/images/1/07.png)
|8|Label|![08](../wiki/Examples/images/1/08.png)
|9|Tab|![09](../wiki/Examples/images/1/09.png)
|10|Section|![10](../wiki/Examples/images/1/10.png)
|11|Textbox|![11](../wiki/Examples/images/1/11.png)
|12|Textbox|![12](../wiki/Examples/images/1/12.png)
|13|Button|![13](../wiki/Examples/images/1/13.png)
|14|Button|![14](../wiki/Examples/images/1/14.png)