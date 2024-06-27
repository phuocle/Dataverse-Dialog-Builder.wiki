* Each tab, you can add only 1 [TabHeader](TabHeader) and only 1 [TabFooter](TabFooter)
* Each tab, You can add maximun 3 [Section](Section)
>Section = column\
>1 section = 1 column with width 100%\
>2 sections = 2 columns with width for each column 50%\
>3 sections = 3 columns with width for each column 33%

# Virtual UI
* Used by ```Dataverse Dialog Builder```

# Droppable
* [TabHeader](TabHeader)
* [Sections](Sections)
* [TabFooter](TabFooter)

# Draggable
* [Tabs](Tabs)

# Properties
![tab_properties](https://github.com/phuocle/Dataverse-Dialog-Builder/wiki/Controls/Container/images/tab_properties.png)

|#|Name|Required?|Type|Description|Note
|:-: |:- |:-: |:-: |:- |:-
```1```|Type||```Tab```|```Dataverse Dialog Builder Tab``` control
```2```|Logical Name|```x```|```string```|The ```logical name``` of the control|This ```logical name``` used with [moveTo](moveTo) function to move between each tab
```3```|Visible||```boolean```|```show``` or ```hide``` tab