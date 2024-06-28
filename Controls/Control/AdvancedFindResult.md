Render a ```AdvancedFindResult``` control on the dialog

# Dialog UI
![andfindresult](https://github.com/phuocle/Dataverse-Dialog-Builder/wiki/Controls/Control/images/andfindresult.png)

# Draggable
* [Section](Section)

# Properties
![andfindresult_properties](https://github.com/phuocle/Dataverse-Dialog-Builder/wiki/Controls/Control/images/andfindresult_properties.png)

|#|Name|Required?|Type|Description|Note
|:-: |:- |:-: |:-: |:- |:-
```1```|Type||```AdvancedFindResult```|```Dataverse Dialog Builder AdvancedFindResult``` control
```2```|Logical Name|```x```|```string```|The ```logical name``` of the control
```3```|Parameter FetchXml (SafeString)|```x```|```Parameter```|```input```, ```FetchXml``` code use to render subgrid by ```AdvancedFindResult``` control
```4```|Parameter Entity Logical Name (SafeString)|```x```|```Parameter```|```input```, Primary entity use by ```AdvancedFindResult``` control
```5```|Parameter Layout Xml (SafeString)|```x```|```Parameter```|```input```, ```LayoutXml``` code to build subgrid columns
```6```|Parameter Selected Records (SafeString)|```x```|```Parameter```|```output```, Return ```selected records``` in the subgrid by ```AdvancedFindResult``` control
```7```|Rows|```x```|```int```|How many rows you want control render
```8```|Visible||```boolean```|```show``` or ```hide``` control when dialog load|![visible](https://github.com/phuocle/Dataverse-Dialog-Builder/wiki/Controls/Control/images/visible.png)