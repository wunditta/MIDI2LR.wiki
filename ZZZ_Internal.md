Just for my personal reference...

# Adding New Command
1. Close Lr
1. Add command in Database.lua
1. Add command with function call in Client.lua (not for virtual commands like repeat)
1. Delete "...\AppData\Roaming\MIDI2LR\MenuTrans.xml" (will be created after next start from data within Database.lua)
1. Open Lr
1. Run Menu > File > Plugin Extras > Build files (creates Commands.md with data from Database.lua; this is Github wiki code to be copied to the Commands page)
1. Put content of Commands.md to Wiki

# Changed Files
* Presets.lua
* Init.lua
* Client.lua
* ClientUtilities.lua
* Options.lua
* Datbase.lua (needs building to generate Commands.md)
* data\plugin\MenuTrans.xml (...\AppData\Roaming\MIDI2LR)
* TranslatedStrings_en.txt (to change shortcut for grid size (+ instead of=), but this is only for German keyboards and Lr in EN
* Profiles.lua
* CopySettings.lua (NEW)
* Build.lua
* KeyShortcuts.lua
* Limits.lua
* PresetsDialog.lua
* PresetGroupsDialog.lua (NEW)
* Info.lua

Also check according to modified date.