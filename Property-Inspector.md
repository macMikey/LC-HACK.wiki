# Contents
* [Path](https://github.com/macMikey/LC-HACK/wiki/Property-Inspector/#path)
* [Description](https://github.com/macMikey/LC-HACK/wiki/Property-Inspector/#description)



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


# API?