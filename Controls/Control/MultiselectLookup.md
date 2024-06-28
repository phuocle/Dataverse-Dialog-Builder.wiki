Render ```MultiselectLookup``` control on the dialog

# Dialog UI
![multiselectlookup](https://github.com/phuocle/Dataverse-Dialog-Builder/wiki/Controls/Control/images/multiselectlookup.png)

# Draggable
* [Section](Section)

# Properties
![multiselectlookup_properties](https://github.com/phuocle/Dataverse-Dialog-Builder/wiki/Controls/Control/images/multiselectlookup_properties.png)

|#|Name|Required?|Type|Description
|:-: |:- |:-: |:-: |:-
```1```|Type||```Upload```|```Dataverse Dialog Builder Upload``` control
```2```|Logical Name|```x```|```string```|The ```logical name``` of the control
```3```|Label||```string```|The text you want to display
```4```|Parameter Target Entities (SafeString)|```x```|```Parameter```|```input```, concat ```string``` seperator by ```,``` ```entity logical name```
```5```|Parameter Selected Entities (SafeString)|```x```|```Parameter```|```output```, return ```array``` object ```selected``` value
```6```|Parameter Is Disabled (SafeString)|```x```|```Parameter```|```input```, set conrol ```Disabled```
```7```|Parameter Disable Mru (SafeString)|```x```|```Parameter```|```input```, disable mru
```8```|Visible||```boolean```|```show``` or ```hide``` control when dialog load