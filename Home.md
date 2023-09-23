# Purpose & Status
As forks are not allowed on rsjaffe's repository the only way to document changes properly is to make a new branch. As it is unclear if the original is still maintained, I try to tweak MIDI2Lr slightly to iron out some issues.

I do this quite unwillingly as I would prefer to have only one repository, i.e. rsjaffe's. However, it is as it is and I will try my best.

Note: I am no professional programmer and I do not fully understand the original code (I would have never been able to write this from scratch). Therefore it is very likely that my code is not the most efficient or performant and there is room for improvement. So if anyone is willing to support, can and want to review the code, or has otherwise suggestions, I am happy to hear from you.

Currently I am heavily developing and testing. I want to get to a stable and satisfying state before I will release it and create a pull request to the original package from [rsjaffe/MIDI2LR](https://github.com/rsjaffe/MIDI2LR).

# Changes
See page [Changes](https://github.com/wunditta/MIDI2LR/wiki/Changes).

# Usage
See page [Usage & Options](https://github.com/wunditta/MIDI2LR/wiki/Usage-&-Options).

# Warning
This is currently an alpha or beta at best. I tested it and it works for me. But there are so many different systems out there. It is very likely that some of you will have issues or it will not working at all.

For the time being this is a **pre-release**. To download click on the Release link on the right side.

**I strongly suggest that only the brave of you, who are also technical firm and understand the nature of the Lr API, are testing this release for the next couple of weeks. I will continue to improve it and try to solve all issues asap. If the code seems stable enough, this warning will be gone and the release will be marked as "latest".**

# Install
For the time being the changed files have to be copied over the original files, i.e.:
1. Install the original release V5.4.0.0 of [rsjaffe/MIDI2LR plugin](https://github.com/rsjaffe/MIDI2LR/releases/tag/v5.4.0.0)
2. Download the latest release from here
3. Copy all files from the subdirectory 'MIDI2LR-v5.5.0.0' of the ZIP file into the plugins folder on your computer. The exact location can be seen in **File > Plug-in Manager...**, then select the MIDI2Lr plugin and the first line will be the path (ending with MIDI2LR.lrplugin). You can open that location in the Explorer/Finder by pressing the button below.
3. Overwrite all existing files.

# Uninstall
Open the original rsjaffe ZIP and copy all files from the folder **'MIDI2LR-5.4.0.0\src\plugin\'** into the same folder as above, again overwriting existing files. (Note: this will not revert the English translation strings, but this should make no difference as only texts were added, nothing changed. If you really have issues get the original file from the ZIP in 'MIDI2LR-5.4.0.0\data\plugin\'