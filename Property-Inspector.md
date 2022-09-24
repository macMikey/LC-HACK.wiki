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
