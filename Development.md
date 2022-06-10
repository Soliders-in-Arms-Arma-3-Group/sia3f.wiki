# Development Standards

All standards for writing functions, scripts, configs, macros, documentation, etc. are defined here.  Many of these standards are inspired by [ACE 3's Coding Guidelines](https://ace3.acemod.org/wiki/development/coding-guidelines.html).


## 1. [Variables](https://community.bistudio.com/wiki/Variables)

### 1.1 [Private Variables](https://community.bistudio.com/wiki/Variables#Local_Variables_Scope)
Private variables should be used instead of public variables whenever possible.  They MUST be prefixed with an underscore and have a sufficiently self-explanatory name.

### 1.2 [Public Variables](https://community.bistudio.com/wiki/Variables#Global_Scope)
Public (or global) variable names MUST use the following format: ``sia_COMPONENT_varName``.  the ``varName`` portion MUST NOT begin with ``fnc_``.  They should only be used to save a value that will be used later at an unknown time or place.  Passing values through parameters is always preferrable.  The ``GVAR``<!-- ToDo: add link to macro --> macro family should always be used to define and access public variables.

### 1.3 [Functions](https://community.bistudio.com/wiki/Function)
All callable code should be defined in its own function.  Code defined in a variable is allowed, strongly discouraged.
#### 1.3.1 Function Names
All function names MUST use the following format: ``sia_COMPONENT_fnc_functionName``.  The ``PREP``<!-- ToDo: add link to macro --> macro should always be used to do this.
#### 1.3.2 Function Files
All functions MUST be put in their own ``.sqf`` files.  The file's name MUST use the following format: ``fnc_functionName.sqf``.  The file MUST be located within the ``COMPONENT\functions\`` subdirectory.
#### 1.3.3 Function Format
All functions MUST include ``script_component.hpp`` on the first line with all other includes or defines following this.  After the includes and/or defines, all functions MUST have a header in the following format:
```
/*
 * Author: [Name of Author(s)]
 * [Description]
 *
 * Arguments:
 * 0: The first argument <STRING>
 * 1: The second argument <OBJECT>
 * 2: Multiple input types <STRING|ARRAY|CODE>
 * 3: Optional input <BOOL> (default: true)
 * 4: Optional input with multiple types <CODE|STRING> (default: {true})
 * 5: Not mandatory input <STRING> (default: nil)
 *
 * Return Value:
 * The return value <BOOL>
 *
 * Example:
 * ["something", player] call ace_common_fnc_imanexample
 */
```
Example function:
```sqf
#include "script_component.hpp"
#include "some_file.hpp"

#define SOME_CONSTANT value

/*
 * Author: Siege
 * Returns the player's position in ATL format.
 *
 * Arguments:
 * 0: Player <OBJECT>
 *
 * Return Value:
 * The player's position in ATL format <ARRAY>
 *
 * Example:
 * ["something", player] call ace_common_fnc_imanexample
 */

params [
  ["_player", objNull, [objNull]]
];

getPosATL _player
```

## 2. [Macros](https://community.bistudio.com/wiki/PreProcessor_Commands#Macros)

2.1 GVAR Family


***
# Development Help
## Building Addons
These instructions are very similar to those for [CBA_A3](https://github.com/CBATeam/CBA_A3/wiki/Building-CBA-from-source) and [ACE 3](https://ace3.acemod.org/wiki/development/setting-up-the-development-environment.html).
### Requirements for building
Note: These requirements are subject to change.  If you have problems building in the future, check back here.

- Arma 3 Tools
- project (P) drive
- Python version >= 3.0
- [Mikero Tools](https://mikero.bytex.digital/Downloads) PboProject
- ArmaScriptCompiler.exe (Optional)

### Build Instructions
1. Ensure that the folder that contains the ``addons`` folder is named ``SIA_3DEN_framework``.
2. Setup the project drive (P:\\)
	- Ensure that there is no current drive with the 'P' label
	- Open Arma 3 Tools
	- Click the "Mount the Project Drive" button located in the "Other" section
		- Note that you will have to do this every time you restart your computer.
	- Run the ArmA3p program from [Mikero Tools](https://mikero.bytex.digital/Downloads).  This will also require you to install a few other programs from the same page.  This will copy and de-pbo all of Arma's game files to the project drive, which is required for some other projects.  I don't know if this is required because I do not feel like deleting the files to check.  Note that this can take multiple hours due to how the program extracts PBOs.
3. Setup Mikero Tools PboProject.
	- Like the ArmA3p program, this may require you to install other programs from the same page.  This is required for using the ``make.py`` script.
4. Download the [Arma Script Compiler](https://github.com/dedmen/ArmaScriptCompiler/releases) and move it to the project directory (the same folder as the sqfc.json file).
5. Run the ``setup.py`` script.  Ensure that the detected paths AND the paths above them are correct.
6. Run the ``make.py`` script.  This should build the mod into ``.\release\@SIA_3DEN_framework``.