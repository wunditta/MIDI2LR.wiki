Those are all the changes I did:

# Next/Previous Preset
Applying multiple presets causes them to add up their effects (which was how it worked originally), which is not desired in most cases. Now the previous preset is undone before applying the next/previous preset.

Small bug fix: When using these functions for the first time, it started with the second preset. Now it really starts with 1.

Presets do not wrap around anymore when cycling.

[Manual](https://github.com/wunditta/MIDI2LR/wiki/Usage-&-Options#nextprevious-develop-preset)

# Apply Preset
Applying a specific preset 1-80 is now applied to all selected photos, not just the active one.

# Cycle Develop Preset Groups (NEW)
A whole new option to apply/test develop presets. With this you cycle through the develop presets of a specific group/folder (up to 16). In addition it is possible to combine multiple groups to cycle through all presets in those groups.

[Manual](https://github.com/wunditta/MIDI2LR/wiki/Usage-&-Options#develop-preset-groups)

# Profiles for Modules
_If I am mistaken it does not make sense to configure a profile for module "Develop" and another for the tool "Loupe" as going into develop mode is always the loupe tool. There is no develop mode without a tool active. Since there are two input fields in the general options this can be misleading and is error prone (of course it happened to me as well). In order to work correctly the profile has to be set for loupe tool._

When there is a profile configured for develop, but not for loupe, the profile is copied to loupe tool when starting up Lr.

# Create Virtual from Master & Stack Top(NEW)
[Manual](https://github.com/wunditta/MIDI2LR/wiki/Usage-&-Options#create-virtual-from-master)

# Prev/Next Photo and Add to Selection Right
The native Lr next/prev photo commands and the extend selection left/right commands have a flaw, if **no** photo is selected:
* the next/add right commands select/add the last photo
* the previous/add left commands select/add the first photo

This is corrected by custom functions, i.e. next/add right select first, previous/add left select last.

In addition there is a new selection function: **Add or Remove Right**: Turning the knob cw adds to selection on right end, ccw removes a photo from selection on the right end.

# Library Filters
Applying the same library filter again will deactivate filtering.

# Tone Curve Refine Saturation (NEW)
Added the newer function to Tone Curve > Refine Saturation.

# Masking (NEW)
Added the newer functions for background, object, people (note: people seems not to be implemented correctly as it does nothing; it is there in case this is fixed in the future).

# Remember Last Selected Photo(s) (NEW)
The last selected photo(s) in each source (folder, collection, ...) is remembered and restored after coming back to this source.

[Manual](https://github.com/wunditta/MIDI2LR/wiki/Usage-&-Options#remember-last-selected-photos)

# Error when profile assigned to masking (BUG)
The [Error when profile assigned to masking](https://github.com/rsjaffe/MIDI2LR/issues/666) is fixed.

# Set Rating, Color Label & Flag (NEW)
Similar to SetRating new commands allow to set the color label and flag status depending on the position of a slider.

Added the function that motorized sliders move to the set value, i.e. the position corresponding to the index within the possible values.

[Manual](https://github.com/wunditta/MIDI2LR/wiki/Usage-&-Options#set-rating--color-label)

# Profile Amount
Now in Lr the color profiles are found in the basic tone panel. The function was therefore moved to that section too.

In addition the slider did not move to the current setting. This was corrected and it moves now.
Also the tracking delay did not apply resulting in a new history entry for every minor change, and the entry was wrongly labeled as profile assignment. This was corrected too.

There is still a minor bug in Lr: When changing the value the basic tone panel is not shown as it should (depending on settings).

[Manual](https://github.com/wunditta/MIDI2LR/wiki/Usage-&-Options#color-profiles)

# "Convert to Grayscale" doesn't work (BUG)
Now this is a strange one. I could confirm the [bug](https://github.com/rsjaffe/MIDI2LR/issues/706), it didn't work for me too. I tried to find the error and added some debug code. All of a sudden it worked. I removed the debug code, so the code is actually as it was before. However it works now. Maybe one of the big universal mysteries... ;-)

# Develop Settings Parameters
The File > Plug-in Extras > Build command creates a second file 'DevelopSettings.md' (in the pluing folder) with all currently available settings, as the official documentation is not up-to-date. As for the first file 'Commands.md' the text is in markdown and can be copied to a wiki.

# Motorslider Minimal Movements
I sometimes had minimal movements of the motorized sliders on the X-Touch Compact. Those should be gone now.

# Copy Develop Settings Presets (NEW)
You can define up to 6 presets for develop parameters you want to copy and paste. Configuration is done in the plugin's options, quite similar to the native function. However special features like Healing and Masking cannot be done as for now.

[Manual](https://github.com/wunditta/MIDI2LR/wiki/Usage-&-Options#copy-develop-settings-presets)

# Point Curve Manipulation (NEW)
Added functions to move the tone curve on the left or right side up/down while preserving the shape of the curve.

[Manual](https://github.com/wunditta/MIDI2LR/wiki/Usage-&-Options#point-curve-movement)

# Cropping Honoring Orientation (Lr BUG)
That was a beast and took me several days, but finally it works. Crop now honors the photo orientation and supports fine-tuning as well. CropAll is also fixed.

Manual](https://github.com/wunditta/MIDI2LR/wiki/Usage-&-Options#cropping)

# Crop Area Rotate (NEW)
A new function 'QuickDevCropAspectTurn90' was added to rotate the crop area by 90 degrees. Either it is me, or this is in fact a pain in the b... to do this manually in Lr.

# Fine-tune Adjustments (NEW)
A new feature allows to adjust development parameters with much smaller increments. The function can be activated automatically or with a button.

[Manual](https://github.com/wunditta/MIDI2LR/wiki/Usage-&-Options#fine-tune-adjustments)

# Language Support
I only updated the English language file. There are some new entries in the 'TranslatedStrings_en.txt' file, which are not translated to the other languages. I am sorry, but I will not do this (I only could do German though). But if anyone wants to help, you are welcome.

# On Screen Notifications
1. The notifications are now localized.
1. Showing notifications for all actions (not only changes to develop parameters (e.g. resetting Exposure will show 'Reset Exposure' on screen)) needs more work and may be added in the future. If done it addresses [this enhancement](https://github.com/rsjaffe/MIDI2LR/issues/475).

# ActionSeries
There are two small changes:
* The command **PAUSE** as described in the original Wiki was not present. It is now available. However the supposed wait time of 0.02 seconds seems way to short. It is not set to 0.2 sec. Even than it is necessary to add 3 pauses between some commands (e.g. applying multiple presets).
* The first "command" can now be a title for the action series. A # hash has to be written in front. For example here "#Test Preset_1 Preset_2" the title would be 'Test' and would be ignored when running the action series. It is used for the next change below.

# Concrete Command Titles
For several functions, e.g. keyboard shortcuts, develop presets, develop preset groups, action series's, filters, etc the configured values are shown when assigning the function to a control.

For example in the application command popup instead of
* 'Keyboard shortcut : Key 1' it now could say 'Keyboard shortcut : Key 1 (Ctrl+Shift+A)', or instead of
* 'Command sequence : Command sequence 2' it could say 'Command sequence : Command sequence 2 (Test)' (as for the example above), and so on.

This should make it easier to assign functions to controls.

# Snapshots
New function (Develop > Create Snapshot) added.

# Special Keys
The special keys defined in KeyShortcuts.lua depend on the faulty shortcut implementation of Lr, i.e. in a mixed setup (e.g. EN Lr with German keyboard) some do not work. In General options > Keyboard Shortcuts it is now possible to override those special keys.

[Manual](https://github.com/wunditta/MIDI2LR/wiki/Usage-&-Options#special-keys)

# Select Individual Photos (NEW)
Two functions, one to remember active photo, second to select all remembered photos.

[Manual](https://github.com/wunditta/MIDI2LR/wiki/Usage-&-Options#select-individual-photos-new)