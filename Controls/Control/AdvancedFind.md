Render ```AdvancedFind``` control on the dialog

# Dialog UI
![advancedfind](https://github.com/phuocle/Dataverse-Dialog-Builder/wiki/Controls/Control/images/advancedfind.png)

# Draggable
* [Section](Section)

# Properties
![advancedfind_properties](https://github.com/phuocle/Dataverse-Dialog-Builder/wiki/Controls/Control/images/advancedfind_properties.png)

|#|Name|Required?|Type|Description
|:-: |:- |:-: |:-: |:-
```1```|Type||```AdvancedFind```|```Dataverse Dialog Builder AdvancedFind``` control
```2```|Logical Name|```x```|```string```|The ```logical name``` of the control
```3```|Parameter Entity Logical Name (SafeString)|```x```|```Parameter```|**```input```**, ```Primary entity``` use by ```AdvancedFind``` control
```4```|Parameter FetchXml (SafeString)|```x```|```Parameter```|**```output```**, return ```FetchXml``` code by ```AdvancedFind``` control
```5```|Parameter Is Valid (Boolean)|```x```|```Parameter```|**```output```**, return ```true``` if ```AdvancedFind``` control render error
```6```|Parameter Validation Error Message (SafeString)|```x```|```Parameter```|**```output```**, return ```error message``` when ```Parameter Is Valid (Boolean)``` return ```true```
```7```|Visible||```boolean```|```show``` or ```hide``` control when dialog load