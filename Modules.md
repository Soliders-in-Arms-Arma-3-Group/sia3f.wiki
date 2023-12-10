# 1. main

Backbone of other components, defining most of the commonly used macros.  Highly recommended, if not required, for use with CBA macros.

## 1.1 Macro Definitions

Custom macros not imported from CBA are defined here.
***

### 1.1.1 LOG_FUNC_START
Log the start of a function to the RPT file.  Should be inserted into the first line that is meant to be executed in a function, i.e, after any if statement that checks for mod presence, config values, etc.

Example RPT file output for the 'test' function in module 'balls':
```
[SIA3F] (balls) Function Started: /z/sia3f/addons/balls/functions/fnc_test.sqf
```

### 1.1.2 LOG_FUNC_END
Log the end of a function to the RPT file.  Should be inserted after the last line that is meant to be executed in a function.

Example RPT file output for the 'test' function in module 'balls':
```
[SIA3F] (balls) Function Ended: /z/sia3f/addons/balls/functions/fnc_test.sqf
```

### 1.1.3 LOG_FUNC_END_ERROR(error)
Log an error that causes a function to stop before the end (e.g, ``if (condition) exitWith {};``).

Example RPT file output for the 'test' function in module 'balls' with an `error` value of `"test"`:
```
[SIA3F] (balls) Function ended with error: test - /z/sia3f/addons/ace/functions/fnc_test.sqf
```

### 1.1.4 GUI_THEME_RGB_<R/G/B>
Get user defined GUI red/green/blue value.  Intended for use in GUI controls.  No parameters.

Default returns:

* Red: ``0.13``
* Green: ``0.54``
* Blue: ``0.21``

Example:
```
GUI_THEME_RGB_R
// Returns user-customized GUI red value or 0.13 if one does not exist.
```
***

### 1.1.5 GUI_THEME_ALPHA
Get user defined GUI alpha (transparency) value where a higher value is less transparent.  Intended for use in GUI controls.  By default, will return 0.8.  No parameters.

Example:
```
GUI_THEME_ALPHA
// Returns user-customized GUI alpha value or 0.8 if one does not exist.
```
***

### 1.1.6 GUI_THEME_COLOR
Gets a .hpp formatted array of the user defined GUI colors.  Intended for use in .hpp files when defining colors for a GUI.  By default, will return ``{0.13,0.54,0.21,0.8}``.  No parameters.

Example (relevant code marked by  ``!``, everything else is for context):
```hpp
// in someGUI.hpp
#include "script_component.hpp"

class GVAR(someGUI) {
	idd = 69420;
	class controls {
		class someControl: RscText {
			idc = 101;
			x = some_x_pos;
			y = some_y_pos;
			w = some_width;
			h = some_height;
			colorBackground[] = GUI_THEME_COLOR; // !
		};
	};
};
```
***

### 1.1.7 GET_CONFIG(var,default)
Gets the [mission config value](https://community.bistudio.com/wiki/getMissionConfigValue) of a variable, returning the ``default`` value if ``var`` is undefined.  Intended for use to get the framework settings set in the Eden Editor.

Parameters: ``var``: the variable name to be fetched from the mission config. ``default``: the default value to return is ``var`` is undefined.

Example for the ``personalRadio`` listbox.  In this example, the mission maker did not touch this value, so it was never defined in the mission.sqm file.
```sqf
private _personalRadioClassname = ["ACRE_PRC343", "ACRE_BF888S"] select GET_CONFIG(personalRadio,0);
// _personalRadioClassname == "ACRE_PRC343"
```
***

### 1.1.8 PREP(fncName)
Originally from CBA and modified for the ACE 3 mod, which is where it was stolen from.  Loads and caches a function for later use with the ``FUNC``<!-- ToDo: add link to macro --> macro.

Parameters: ``fncName``: the function name

Example for a function named ``exampleFunction`` in the ``tree`` module.
```hpp
// XEH_PREP.hpp, included in XEH_preInit.sqf

PREP(exampleFunction);
// Will prep the file located at \addons\tree\functions\fnc_exampleFunction.sqf
```
***

# 2. core

Handles all of the vanilla/essential aspects of the framework e.g, start mission, mission phases.

# 3. configuration

Handles all functionality in the Eden Editor.  (Note: The expression attribute for objects is only executed on the server.  I do not fully understand this, but I *think* that it works on local MP and singleplayer, but only on the server for dedicated MP.)

## 3.1 Config Definitions
This will define all of the variables that can be used with ``GET_CONFIG(var,default)``.  The following table lists the variable name, in-game name, description , and type of  every config value.  Ordered in the same way it is in-game.

``frameworkSettings`` section:
|Variable Name|In Game Name|Description|Type|Default Value|
|-------------|------------|-----------|----|-------------|
|**Mission Info**|
|missionLocationName|Mission Location Name|The location of the mission.  Used in persistent hint and intro text scroll.|String|""|
|westFactionName|Blufor Faction Name|The Blufor side's name (e.g, US Army).  Used in persistent hint and intro text scroll.|String|""|
|independentFactionName|Independent Faction Name|The Independent side's name (e.g, Altis Armed Forces).  Used in persistent hint and intro text scroll.|String|""|
|eastFactionName|Opfor Faction Name|The Opfor side's name (e.g, Kazerghastan Royal Guard).  Used in persistent hint and intro text scroll.|String|""|
|showSafestartHint|Show SafeStart Hint|If checked, the status hint will be shown by default.  If not, the status hint will be hidden by default.  Either way, it can still be toggled by the player.|Boolean|True|
|showIntroText|Show Intro Text|Shows intro text if checked, does not if it is not checked.|Boolean|True|
|**Arsenal Options**|
|disableArsenalOnRespawn|Disable Arsenal On Respawn|*Currently no functionality.*  In the future, if checked it will disable the arsenal for the player after they respawn.|Boolean|False|
|haveBasics|Add Basics|If checked, basic items such as compasses, maps, and first aid supplies will be added.|Boolean|True|
|haveCTab|Add CTab|If checked and if CTab is loaded in the mission, CTab items such as the helmet camera and rugged tablet will be added.|Boolean|True|
|haveKATMedical|KAT Medical Availability|Options are "FULL" (2), "LIMITED" (1), or "NONE" (0).  Full will add all KAT items, Limited will add some KAT items (e.g, guedel tube, chest Seal, painkillers, etc.), and None will add no KAT items.|Integer<0, 1, 2>|2|
|**ACRE Radio Options**|
|acreEnabled|ACRE Enabled|To be changed to "Radio Enabled".  If checked and if ACRE is loaded in the mission, radio ACE Options and arsenal items will be added.|Boolean|True|
|personalRadio|Personal Radio|Option of what the personal radio is (added to all units).  Options are "AN/PRC-343" (0) or "Beofeng 888S" (1).|Integer<0, 1>|0|
|handheldRadio|Handheld Radio|Option of what the handheld radio is (added to units defined in ``sia3f_acre_fnc_giveRadios``).  Options are "AN/PRC-152" (0) or "AN/PRC-148" (1).|Integer<0, 1>|0|
|manpackRadio|Manpack Radio|Option of what the handheld radio is (added to units defined in ``sia3f_acre_fnc_giveRadios``).  Options are "AN/PRC-177F" (0) or "AN/PRC-77" (1).|Integer<0, 1>|0|
|**ACE Actions Options**|
|enableTPMenu|Teleport Menu|If checked, the teleport menu will be enabled on the ACE Buttons, allowing players to teleport to any other player on their side.|Boolean|True|
|enableTPToSquad|Teleport to Squad|If checked, players can TP to their squad member (leader if available, then random-ish) via the ACE Buttons.|Boolean|True|
|enableManageKit|Kit Manager|If checked, players can save/load their kits on ACE Buttons, which are then loaded on respawn.|Boolean|True|
|enableLoadoutInfo|Loadout Information|Enables players to update the briefing loadout info on ACE Buttons.|Boolean|True|
|enableGoAFK|Go AFK|Enables players to go AFK via the self-interact menu.|Boolean|True|
|**Briefing Additional Settings**|
|briefORBAT|Player ORBAT|If checked, adds ORBAT information to the briefing.|Boolean|True|
|briefWeather|Weather Information|If checked, adds a weather report to the briefing.|Boolean|True|
|briefLoadout|Loadout Information|If checked, adds loadout information to the briefing.|Boolean|True|
|**On Mission Start**|
|onMissionStartCode|On Mission Start Code|Code to be executed on mission start.|STRING|""|
|**Objects**|
|isArsenal|Is Arsenal|If checked, makes the object an arsenal.|Boolean|False|
|isButton|Is Button|If checked, makes the object a button.|Boolean|False|
|role|Is Arsenal|The unit's role (e.g, "Rifleman").  Only needs to be defined on playable units.|String|""|

``hiddenConfigValues`` section:
|Variable Name|Description|Type|Default Value|
|-------------|-----------|----|-------------|
|**Initialization Values**|
|frameworkInit|Should only be true if the ``initFramework`` function has been executed successfully.|Boolean|False|
|roles|Hashmap of roles and all of their properties.  Value array is ``[isMedic, isEngineer, hasHandheldRadio, hasManpackRadio, [additional items]]``.|Hashmap|createHashMap|
|groups|Hashmap of roles and all of their properties.  Value array is ``[isMedic, isEngineer, hasHandheldRadio, hasManpackRadio, [additional items], [roles in group]]``|Hashmap|createHashMap|

## 3.2 Macro Definitions
This module's custom macros are defined here.  They cannot be used outside of this module.

### 3.2.1 SET_CONFIG(section,var,value)
Sets the [mission config value](https://community.bistudio.com/wiki/set3DENMissionAttribute) of a variable.  Should be followed by ``do3DENAction "MissionSave";`` in order to actually save the value.  Using ``GET_CONFIG`` on the variable without first saving will return the old value.

|Parameter|Description|
|-|-|
|section|The section that the config value belongs to.  As of the time of writing, this parameter can be either ``frameworkSettings`` or ``hiddenConfigValues``.|
|var|The config value to set.  See the tables above for valid values.|
|value|The value to set to ``var``.

# 4. ace

Adds [ace](https://steamcommunity.com/workshop/filedetails/?id=463939057) items to the arsenal, takes over vanilla core functions (e.g, interaction, arsenal) where necessary, and adds on to core functions such as safe start.

# 5. radio

Handles radio channels, settings, arsenal items, etc for [ACRE2](https://steamcommunity.com/workshop/filedetails/?id=751965892) or [TFAR](https://steamcommunity.com/workshop/filedetails/?id=894678801) (TFAR functionality is not yet implemented).
