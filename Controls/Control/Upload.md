# Dialog UI
![upload](https://github.com/phuocle/Dataverse-Dialog-Builder/wiki/Controls/Control/images/upload.png)

# Draggable
* [Section](Section)

# Properties
![upload_properties](https://github.com/phuocle/Dataverse-Dialog-Builder/wiki/Controls/Control/images/upload_properties.png)

|#|Name|Required?|Type|Description
|:-: |:- |:-: |:-: |:-
```1```|Type||```Upload```|```Dataverse Dialog Builder Upload``` control
```2```|Logical Name|```x```|```string```|The ```logical name``` of the control
```3```|Parameter Attachment File Name (SafeString)|```x```|```Parameter```|**```output```**, return ```File Name``` by ```Upload``` control
```4```|Parameter Uploaded File Size (Integer)|```x```|```Parameter```|**```output```**, return ```File Size``` by ```Upload``` control
```5```|Visible||```boolean```|```show``` or ```hide``` control

# Note
* Use ```getValue``` function from ```formContext``` with the ```logical name``` will return ```base64 string``` for uploaded file
* Parameter ```output``` ```Parameter Attachment File Name (SafeString)``` return the uploaded file name
* Parameter ```output``` ```Parameter Uploaded File Size (Integer)``` return the uploaded file size