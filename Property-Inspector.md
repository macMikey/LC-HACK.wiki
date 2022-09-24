# Contents
* [Path](https://github.com/macMikey/LC-HACK/wiki/Property-Inspector/#path)
* [Description](https://github.com/macMikey/LC-HACK/wiki/Property-Inspector/#description)
* [How does the PI pull properties](https://github.com/macMikey/LC-HACK/wiki/Property-Inspector/#how-does-the-pi-retrieve-object-properties)



# Path
*/Contents/Tools/Toolset/palettes/inspector/*

Contains no binary stacks, several script-only-stacks and a folder, which contains all the default property editors

sub-folder | filename | description
-- | -- | --
behaviors/ | revinspectorbehavior.livecodescript |
behaviors/ | revinspectoreditorbehavior.livecodescript |
behaviors/ | revinspectorgroupbehavior.livecodescript |
behaviors/ | revinspectorpopupstackbehavior.livecodescript |
editors/ | (various) | [default editor stacks and their behaviors](https://github.com/macMikey/LCB-missing-manual/wiki/Property-Editors#built-in-property-editors)
|| revinspector.livecodescript | 
|| revinspectortemplate.livecodescript | 
|| revstandalonesettingsnew.livecodescript | contains the handlers for managing the standalone settings for a project

# Description
The Property Inspector does not exist as a binary stack. It consists of several script-only-stacks which build the UI in a revPalette.

## Stack Organization
```bash
└── revPropertyInspector [number]               (revPaletteBehavior)         (revInspectorBehavior)     (stack script)
    └── card id 1002                            ()
        ├── (group) background                  ()
        │   ├── (widget) header_background      ()
        ├── (group) template                    (revInspectorGroupBehavior)
        │   ├── (field) rowLabel                ()
        └── (group) inspector                   ()
            ├── (group)  [propertyName]         (revInspectorGroupBehavior)                              ()
            │   ├── (field) rowLabel            ()
            │   └── (group)  [propertyName]     (revInspectorEditorBehavior) ([editor stack behavior])   ()
            │       └── Field                   ()
            └── etc.
```
# How does the PI retrieve object properties
* I'm trying to find how the PI pulls the properties for an object so I can build a tool to manage updating of widgets to the latest versions and preserve their settings in the process. We can use `export widget` and `import widget` but that does not pull the default object properties (like *name* and *rect*, and `properties` does not work with widgets)
* Bernd's findTextInIDE only has one stack that sets *inspectorData*: **revInspectorTemplate**.

## revInspectorTemplate.livecodescript
There are two handlers that `set the inspectorData`: **openStack** and **setProp cSelectedObjects pSelectedObjects**
### openStack
`set the inspectorData of me to revIDEPropertiesInfo(sSelectedObjects)`

### setProp cSelectedObjects pSelectedObjects
`set the inspectorData of me to revIDEPropertiesInfo(pSelectedObjects)`

revIDEPropertiesInfo is located in *revIDELibrary.8.livecodescript*

## revIDELibrary.8.livecodescript
Located in */Tools/Toolset/libraries/*
```
function revIDEPropertiesInfo pObjectList
   return revIDEPropertiesInfoOfSection(pObjectList)
end revIDEPropertiesInfo
```

```
function revIDEPropertiesInfoOfSection pObjectList, pSection
...
   put __revIDEPropertiesInfoOfSection(pObjectList, pSection) into tSharedPropertiesA
...
```


```
function __revIDEPropertiesInfoOfSection pObjectList, pSection
...   
   # Work out the type of the selected objects
   local tObjectTypeList
   put ideObjectTypesFromObjectList(pObjectList) into tObjectTypeList

   # Return this list of all the properties to read for the given type list
   local tProperties
   put __objectPropertiesShared(tObjectTypeList, true, pSection) into tProperties
   
   # Include multiple object properties if required
   if the number of lines in pObjectList > 1 then
      if pSection is empty then
         union tProperties with sClassicObjectPropertiesInfo["com.livecode.interface.MultipleObjects"] recursively
      else
         union tProperties with sClassicObjectPropertiesInfo["com.livecode.interface.MultipleObjects"][pSection] recursively
      end if
   end if
   return tProperties
end __revIDEPropertiesInfoOfSection
```

## Using this knowledge
`get revIDEPropertiesInfo (the long id of <someObject>)`

## What we got from it
* A numerically-indexed array of grouplists (panels/tabs in the PI) 
* Each item consists of the properties that go in that panel in the PI. In the case of a polyList, those are (Basic, Contents, Columns, Custom, Colors, Position, Text, Advanced, Geometry Manager)
