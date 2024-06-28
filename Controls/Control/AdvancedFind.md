Render ```AdvancedFind``` control on the dialog

# Dialog UI
![advancedfind](https://github.com/phuocle/Dataverse-Dialog-Builder/wiki/Controls/Control/images/advancedfind.png)

# Draggable
* [Section](Section)

# Properties
![advancedfind_properties](https://github.com/phuocle/Dataverse-Dialog-Builder/wiki/Controls/Control/images/advancedfind_properties.png)

|#|Name|Required?|Type|Description|Note
|:-: |:- |:-: |:-: |:- |:-
```1```|Type||```AdvancedFind```|```Dataverse Dialog Builder AdvancedFind``` control
```2```|Logical Name|```x```|```string```|The ```logical name``` of the control
```3```|Parameter FetchXml (SafeString)|```x```|```Parameter```|```output```, Return ```FetchXml``` code by ```AdvancedFind``` control
```4```|Parameter Entity Logical Name (SafeString)|```x```|```Parameter```|```input```, Primary entity use by ```AdvancedFind``` control
```5```|Parameter Validation Error Message (SafeString)|```x```|```Parameter```|```output```, Return ```string``` error message when ```Parameter Is Valid (Boolean)``` return ```true```
```6```|Parameter Is Valid (Boolean)|```x```|```Parameter```|```output```, A ```boolean``` parameter return ```true``` if the control render error
```7```|Visible||```boolean```|```show``` or ```hide``` control when dialog load|![visible](https://github.com/phuocle/Dataverse-Dialog-Builder/wiki/Controls/Control/images/visible.png)