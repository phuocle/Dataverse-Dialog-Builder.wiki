The following table list ```control``` you can drag'n'drop to ```Dataverse Dialog Builder``` designer

- ```Control Level 1``` can drag'n'drop to ```main``` ```Dataverse Dialog Builder``` designer
- ```Control Level 2``` can drag'n'drop to ```Control Level 1```
- ```Control Level 3``` can drag'n'drop to ```Control Level 2```
- ```Control Level 4``` can drag'n'drop to ```Control Level 3```
- ```Control Level 5``` can drag'n'drop to ```Control Level 4```

|Control Level 1|Control Level 2|Control Level 3|Control Level 4|Control Level 5|Notes
|:- |:- |:- |:- |:- |:-
|[MetaData](MetaData)|||||```cannot delete``` or ```add new```
||[Parameter](Parameter)
||[Event](Event)
||[JavaScript](JavaScript)
|[Header](Header)|||||Only ```1``` ```Header``` per ```dialog```, ```can delete```
||[Label](Label)
|[Tabs](Tabs)|||||```cannot delete``` or ```add new```
||[Tab](Tab)||||<ul><li>Can ```add multiple tab``` to ```dialog```</li><li>```First tab``` display when ```dialog``` ```load```</li><li>```Other tab``` need use [move to another tab](moveTo) function to display</li></ul>
|||[TabHeader](TabHeader)|||Only ```1``` ```tabheader``` per ```tab```
||||[Label](Label)
|||[Sections](Sections)|||Only ```1``` ```sections``` per ```tab```
||||[Section](Section)||<ul><li>Can ```add multiple section``` per ```sections```</li><li>Only alllow ```3``` ```section``` per ```sections```</li><li>```Section``` render as ```column``` on ```dialog```</li></ul>
|||||[Label](Label)
|||||[Button](Button)
|||||[TextBox](TextBox)
|||||[TextArea](TextArea)
|||||[Rich TextBox](Rich-TextBox)
|||||[DateTime](DateTime)
|||||[Number](Number)
|||||[Lookup](Lookup)
|||||[Regarding](Regarding)
|||||[Multiselect Lookup](Multiselect-Lookup)
|||||[Iframe](Iframe)
|||||[Dropdown](Dropdown)
|||||[OptionSet](OptionSet)
|||||[Entity OptionSet](Entity-OptionSet)
|||||[TwoOptions](TwoOptions)
|||||[Subgrid](Subgrid)
|||||[Chart](Chart)
|||||[Advanced Find](Advanced-Find)
|||||[Advanced Find Result](Advanced-Find-Result)
|||||[Advanced Find And Result](Advanced-Find-And-Result)
|||||[Upload](Upload)
|||[TabFooter](TabFooter)|||Only ```1``` ```tabfooter``` per ```tab```
||||[Button](Button)
|[Footer](Footer)|||||Only ```1``` ```Footer``` per ```dialog```, ```can delete```
||[Button](Button)