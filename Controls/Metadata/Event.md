An event bind with [Button](Button) ```OnClick``` or [Metadata](Metadata) ```OnLoad```
# Virtual UI
* Used by ```Dataverse Dialog Builder```

# Draggable
* [Metadata](Metadata)

# Properties
![event_properties](https://github.com/phuocle/Dataverse-Dialog-Builder/wiki/Controls/Metadata/images/event_properties.png)

|**#**|**Name**|**Required?**|**Type**|**Description**
|:-: |:- |:-: |:-: |:-
```1```|Type||```Event```|```Dataverse Dialog Builder Event``` control
```2```|Event Type|```x```|```string```|Supported ```2``` types<ul><li>```OnClick```</li><li>```OnLoad```</li></ul>
```3```|Library Name|```x```|```string```|A ```javascript webresource```
```4```|Function Name|```x```|```string```|Call ```Function Name``` when event fire ```OnClick``` or ```OnLoad```
```5```|Execution Context||```boolean```|If ```true``` pass the ```Execution Context``` as the ```first``` parameter in the ```Function Name```
```6```|Parameters||```string```|Pass ```Parameters``` value to the next parameter (```first``` or ```second```) in the function ```Function Name```