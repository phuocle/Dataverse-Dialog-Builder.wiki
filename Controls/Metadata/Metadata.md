Contains ```virtual UI``` used by ```Dataverse Dialog Builder```, ```cannot delete```

# Virtual UI
* Used by ```Dataverse Dialog Builder```

# Droppable
* [Parameter](Parameter)
* [Event](Event)
* [JavaScript](JavaScript)

# Properties
![metadata_properties](https://github.com/phuocle/Dataverse-Dialog-Builder/wiki/Controls/Metadata/images/metadata_properties.png)

|**#**|**Name**|**Required?**|**Type**|**Description**
|:-: |:- |:-: |:-: |:-
```1```|Type||```Metadata```|```Dataverse Dialog Builder Metadata``` control
```2```|Logical Name|```x```|```string```|The ```logical name``` of the control<br/>Use with [openDialog](openDialog) function to show dialog
```3```|Language Code|```x```|```string```|```Default``` current base ```language code```<br/>You ```cannot``` change this value
```4```|Description|```x```|```string```|Short description for dialog<br/>Show as ```display name``` in the ```open dialog form```
```5```|Full Description||```string```|Full description for dialog
```6```|On Load||```Event```|Trigger an [event](Event) ```OnLoad``` when dialog load