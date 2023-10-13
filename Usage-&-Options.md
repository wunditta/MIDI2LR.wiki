This page explains the new or changed options. For the basic explanation see [rsjaffe/MIDI2LR > Plugin Options Dialog](https://github.com/rsjaffe/MIDI2LR/wiki/Plugin-Options-Dialog).


# General Options Dialog
![](https://github.com/wunditta/Images/blob/main/MIDI2LR/GeneralOptionsOthersDialog.png)

The tabs of the dialog changed, as the limits and other general options have their own tab 'Other' now. There are additional tabs as well, which are explained below. As well as the new options here.

# Next/Previous/Cycle Develop Preset
Until now develop presets stacked if multiple were applied with next/previous. This in most cases is unwanted and was changed:
When applying a next/previous preset an already applied preset will be undone before.

When the active photo is changed or any other setting is changed, the previously applied preset is not undone (see note below).

When cycling through presets they do not wrap around. If you advance to the next preset after the last (or before the first) the last preset is actually undone (and no other applied). An on-screen message will tell you that. When you then continue cycling the last preset is restored and you can continue, e.g. cycling back. The purpose of this is to be able to decide if you want to apply a preset after having seen all, and all of that with the same control (most suitable a dial knob).

Cycling through the presets would normally cause motorized sliders to constantly jump up and down. To prevent this, there is a timeout (default 2 seconds). When cycling, no controls are updated within that period. If you wait longer then the sliders will move to their correct positions. This has not other consequences. You can continue cycling normally (the timeout starts with every new preset). The time is configurable (see below).

There are two special features, you might want to remember:
* When cycling through presets and then changing to another photo you will start with preset 1 as described above. But only if you use "Next Preset". If you use "Previous Preset" then the same preset as for the last photo will be applied and you start cycling from there.
* When you create a Virtual Copy while cycling, the cycling does not start over, but continues as it would be the same photo. The purpose is to easily create different virtual copies with different develop presets. Whenever you like a preset, but still want to look for alternatives, just create a virtual copy and continue.

Note: Unfortunately this needs a word of warning. Lr does not provide functions to access the history or undo list (not even read out). Therefore the previous preset has to be removed with the Undo function. But this is not bullet-proof. If you do something directly in Lr (except for develop settings), say like turning the image, while cycling the presets, this will cause issues, as not the last preset is undone, but your last action (turning). In addition, sometimes Lr gets confused when cycling through many presets and thinks a development setting was changed. To prevent this, the timeout mentioned above also blocks development changes from Lr.

## Configuration
There are two new options in General options > Others > Cycle Presets:
* **Confirm application of last cycled preset (default: off)**: If enabled, you need to confirm the currently previewed preset with the function 'Confirm last cycled preset' (in group 'Develop Presets'). If you do not confirm, the preset will be removed, if you perform another action or change the photo.
* **Time to block development settings (and MIDI update)**: The timeout mentioned above.

# Cycle Develop Preset Groups
This is a new function for cycling develop presets. Especially if you organize your presets by theme or similarity into groups and want to preview the presets of one group only. This would require assigning a big number of presets manually to the list of presets with the [https://github.com/rsjaffe/MIDI2LR/wiki/Plugin-Develop-Presets-Dialog original function].

With this function, you do not specify the presets you want to cycle, but the groups (i.e. folders) where you have organized your presets in. You can define up to 16 groups. In addition you can combine multiple groups to a multi group, e.g. you want to combine all groups together containing B/W presets. You can have up to 6 of those multi groups.

You can mix presets from different groups and for each group the last applied preset is remembered. For example: You have set group 1 with BW presets, group 2 with portrait presets. When you cycle through group 1, e.g. until preset #4, and then you start cycling through group 2, you will start there with the first preset. When you then continue cycling through group 1, you will continue with preset #5 of that group.

The basic behavior is the same as with the standard function described in the section above.

## Configuration
![](https://github.com/wunditta/Images/blob/main/MIDI2LR/DevelopPresetGroupsDialog.png)

Under File > Plug-in Extras > Develop Preset Groups a dialog opens where you can configure the develop preset groups.
* Single groups: You can specify up to 16 groups with the drop downs. Each row is a group.
* Multi groups: You can specify up to 16 groups, which are combined together, i.e. the presets of all of these groups are cycled in the specified order. Specify the groups with the drop downs in the same column for each multi group.

## Commands
When you assign commands to the MIDI controller a new subgroup 'Develop Preset Groups' shows up in the popup. There are all the commands:

For each single group you have the following commands (x=1..16):
* Preset Group x Next preset
* Preset Group x Previous preset
* Cycle Preset Group x (for dial knobs to go back and forth)

For each multi group you have the following commands (y=1..6):
* Multi PG y Next preset
* Multi PG y Previous preset
* Cycle Preset Multi Group y

In addition there are commands to cycle all presets:
* All presets Next preset
* All presets Previous preset
* Cycle All Develop Presets

# Create Virtual from Master & Stack Top
Under Develop submenu there are new commands:
* **Create Virtual from Master**: Creates a virtual copy of the master photo of the current photo (if current is master, it behaves as the standard Lr function). Use-case: quickly generate different versions of a photo with different develop presets or settings. Also see special feature for cycling presets.
* **Create Virtual Copy from 1st of Stack**: Creates a virtual copy from the top (first) photo of a stack. Use-case is to create several different versions of a photo, but leaving master photo untouched. For example, you make some basic edits (e.g. cropping) to a virtual copy, put this to the top of the stack, and then create some virtual copies from that with different develop presets or settings.

# Library Filters
Applying the same library filter again will deactivate filtering.

# Remember Last Selected Photo(s)
The last selected photo(s) in each source (folder, collection, ...) is remembered and restored after coming back to this source.

There is an option in File > Plug-in Extras > General Options > Other: **Remember Selection for each folder** to enable or disable this (default is enabled).

Currently this is not saved and restored after restart of Lr.

# Set Rating, Color Label & Flag
There are new commands in **Flagging > Set Color Label** and **Set Flag** (in addition to old command **Rating > Set Rating**). All are intended for usage with (motorized) sliders. The behavior is like this:
* Rating: When moving the slider up/down the rating is increased/decreased (from 0 to 5 stars).
* Color label: The color labels are cycled through (none <> red <> yellow <> green <> blue <>purple).
* Flag: The flag statuses are set from bottom to top: Rejected <> Unflagged <> Flagged

The full range of the slider is used and divided to assign the possible values.

Motorized sliders are moved to the corresponding position in case the parameters are changed elsewhere (or if photo is changed).

# Color Profiles
Currently the API does not (and maybe never will) give control over the color profiles, except the amount slider (in basic tone submenu). The only workaround so far I know of, is to create develop presets for the profiles you want and apply those:
1. Apply color profile to an image
1. Create new preset with only Treatment & Profile checkbox enabled

# Copy Develop Settings Presets
When copying development settings normally you have to check the parameters you want to copy manually. If you are one of those needing different parameters almost every time then this is for you. Now you can have up to 6 different presets for the parameters to be copied.

## Configuration
![](https://github.com/wunditta/Images/blob/main/MIDI2LR/CopyDevelopSettingsPresetsDialog.png)

**File > Plug-in Extras > General options > Copy Develop Settings Presets**: For each of the 6 presets check the parameters you want to copy.

Special features like Healing and Masking are missing as they cannot be copied via the API as for now.

## Commands
When assigning commands to the MIDI controller there is a new submenu **Copy Develop Settings Presets**. There are 2 commands for each preset (x=1..6):
* Copy Settings Preset x
* Paste Settings Preset x

## Usage
The settings are copied per preset, so copying settings for e.g. preset 2 will not overwrite already copied settings for another preset. Therefore you can mix the effects of two presets copied from different photos.

# Point Curve Movement
Use case: If you have defined a tone curve with some points and you want to soften the image by cutting off the blacks or whites then you would have to move all the points manually. Doing this with the mouse and trying to preserve the shape of the curve some will not find easy.

With the new commands you can move the blacks or whites up/down while at the same time preserving the shape of the curve.

It works like this: The shift up/down is applied to all points, but the effect is reduced towards the other end (with the non-linear function 1-x^2.5 (this is necessary to keep the shape)). For example when moving up the blacks, the leftmost point is moved up most, the rightmost point not at all, all others somewhere in-between. Well, who cares? Just look at the pictures how nicely this works:

| Before | After Moving Up Blacks |
| ----- | ----- |
| ![](https://github.com/wunditta/Images/blob/main/MIDI2LR/PointCurveOriginal.png) | ![](https://github.com/wunditta/Images/blob/main/MIDI2LR/PointCurveMovedUp.png) |

## Commands
The new commands are in **Tone Curve** submenu:
* Tone Curve Blacks Up &nbsp; | &nbsp; Tone Curve Whites Up
* Tone Curve Blacks Down &nbsp; | &nbsp; Tone Curve Whites Down
* Tone Curve Blacks Up-Down &nbsp; | &nbsp; Tone Curve Whites Up-Down (for dial knobs)

# Cropping
Cropping commands now honor the photo orientation, i.e. CropBottom always crops the bottom side of the photo, no matter its orientation.

The controls (especially sliders) should feel more intuitive now, as left and bottom is min (slider down), while top and right are max (slider up). Therefore cropping an image for example vertically is moving the bottom slider up and the top slider down. This also allows to move the image vertically by moving both sliders at the same time (same for horizontal).

CropAll now works like this: The current **aspect ratio** and the **center of the crop area** will be kept as is, i.e. the crop area will expand from the current center until a side hits a border of the photo. Then it will not expand anymore, keeping aspect ratio.

Cropping also supports fine-tuning, where here fine-tuning is not deactivated as long as using cropping controls. Therefore you can fine-tune all sides without having to reactivate fine-tuning every time.

# Fine-tune Adjustments
_A MIDI slider has only 128 different values. If you want to set the exposure between -4 and 4 this results in increments of 0.06. Similar with e.g. Clarity from -100 to 100, which gives steps of 1.56 (so it is not possible to assign every possible value).<br />
In general this is good enough (and when you use the mouse your steps are even bigger). However, there is a nitpicker in all of us..._

When fine-tuning is activated the movement of a control will result in much smaller changes (default is 1/6), so that you can really fine-tune any parameter (e.g. Exposure in 0.01 steps).

## Configuration
The following options can be found in **File > Plug-in Extras > General options > Other**:
* Enable Fine-tuning: enable or disable the function (default is disabled)
* Movement Divisor: The movement is divided by this factor, e.g. when set to 5 you have to move 5 times the way to have the same effect
* Auto-activate Sensitivity: This controls the sensitivity when detecting small movements and automatically activating fine-tuning. The smaller the value the less likely it is activated. Set to 0 to disable auto-activation (although any value below 2 will in fact prevent auto-activation).
* Deactivation timeout: When the control is not moved for that amount of time (in seconds) the fine-tuning is deactivated. This is true when activated manually or by auto-activation. Set to 0 to disable the timeout (then you can manually deactivate it or just change a different parameter).

## Commands
The following commands are found in **Develop**:
* Fine-tune On
* Fine-tune Off
* Fine-tune Toggle

## Usage
### Manual Activation
First you have to change a parameter. You can then activate fine-tuning with a button (ON or Toggle), which activates fine-tuning mode with that parameter. The message on the screen now shows 'Fine-tuning' in front of the parameter, e.g. 'Fine-tuning Exposure 0.45'

**Important**: When activated manually, a motorized slider will jump to the center! This gives you the maximum movement range. 

The Deactivation Timeout will still deactivate fine-tuning, i.e. if you do not move the slider for so long. So if you want full manual control than set the timeout to 0. You always can deactivate manually with the OFF or Toggle button.<br />
If you change any other parameter then fine-tuning is disabled (e.g. you fine-tune Exposure and then change the Clarity). This is not true for other functions, like applying a preset.

Upon deactivation, a motorized slider will jump to the correct position of the current setting value. So, lift your finger!

Note: When you change the value directly in Lr when fine-tuning is active this will very likely move a motorized slider to an endpoint, as the set value is out of range. It does not cause any issues, just be careful.

### Automatic Activation
When auto-activation is enabled, fine-tuning will be activated when you move the slider very slowly for about 1 second. You can tell if it is activated as the message on the screen changes like above.  

In this case the slider will not move to the center, of course. You can just continue to move it with a much finer granularity. While this feels very naturally, it has an inevitable drawback though. When activated near an end-position there is not much room left for moving the slider in that direction. So sometimes you may not be able to reach your desired value. According to my experience this is not really an issue, but in case it troubles you use the manual mode.

Everything else applies as for manual mode, i.e. you can deactivate by timeout or button, and be aware that a motorized slider will also jump to the correct position. So, again, it is strongly recommended, when you are happy with the result, lift your finger and wait until the slider has moved!

# Special Keys (NEW)
_Some functions of the plugin use keyboard shortcuts. For this the standard Lr shortcuts are used, which in principle are localized. However, Lr does not cover cases of mixed setups, e.g. English Lr with a German keyboard. In such cases some of the shortcuts simply do not work._

In General Options > Keyboard Shortcuts > Special Keys there is the option to override those special shortcuts. However, please note that this is an advanced feature. You have to input the shortcut as a combination of a number, which represents the modifier keys (Shift, Alt, etc) and the key (lower case), separated by a space. More info in the option dialog. Only change this, if really necessary.

# Select Individual Photos (NEW)
When browsing the photos you can mark/remember the active photo to be added to a selection list with the function Photos > Add/Remove to Selection list. This works as a toggle, so a already marked photo will be unmarked.

With the function Photos > Select all photos of Selection list, the previously marked photos are selected.

This allows to select individual photos for e.g. Survey comparison.

Special feature: To quickly check the photos on the Selection list, press the 'Select all photos on the Selection list', as you would do normally. Then within 2 seconds press it again and the previous selection is restored. You can now continue to add/remove photos to the Selection list. (After the 2 seconds the function resets, i.e. the list is empty and you start over.)