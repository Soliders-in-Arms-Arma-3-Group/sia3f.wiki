# Development Standards

All standards for writing functions, scripts, configs, macros, documentation, etc. are defined here.  Many of these standards are inspired by [ACE 3's Coding Guidelines](https://ace3.acemod.org/wiki/development/coding-guidelines.html).


## 1. [Variables](https://community.bistudio.com/wiki/Variables)

### 1.1 [Private Variables](https://community.bistudio.com/wiki/Variables#Local_Variables_Scope)
Private variables should be used instead of public variables whenever possible.  They MUST be prefixed with an underscore.

### 1.2 [Public Variables](https://community.bistudio.com/wiki/Variables#Global_Scope)
Public (or global) variable names MUST use the following format: ``sia3f_COMPONENT_varName``.  the ``varName`` portion MUST NOT begin with ``fnc_``.  They should only be used to save a value that will be used later at an unknown time or place.  Passing values through parameters is always preferrable.  The ``GVAR`` macro family should always be used to define and access public variables.

### 1.3 Naming Variables
All variables MUST be named in a way that is sufficiently descriptive in the context of the scope that they are used in; Single character names should NEVER be used.  Most variable names should be at least 3 characters long; However, there may be exceptions to this.  For public variables, the naming convention specifies the context as the component, meaning that the variable name only needs to explain what the variable's purpose is in relation to the rest of the component.  For a private variable, the scope is the [control structure](https://community.bistudio.com/wiki/Control_Structures) it is initialized in, so the name only needs to explain the variable's purpose in relation to the control structure.  See [Local Variables Scope](https://community.bistudio.com/wiki/Variables#Local_Variables_Scope) and [this example](https://community.bistudio.com/wiki/Code_Optimisation#Optimise_then) (look at the fourth point under "Optimise then").


## 2 [Functions](https://community.bistudio.com/wiki/Function)
All callable code should be defined in its own function.  Code defined in a private variable is allowed, but strongly discouraged.

### 2.1 Function Names
All function names MUST use the following format: ``sia3f_COMPONENT_fnc_functionName``.  The ``PREP`` macro should always be used to do this.

### 2.2 Function Files
All functions MUST be put in their own ``.sqf`` files.  The file's name MUST use the following format: ``fnc_functionName.sqf``.  The file MUST be located within the ``COMPONENT\functions\`` subdirectory.

### 2.3 Function Format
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
Example function (core\functions\fnc_getObjPosATL.sqf):
```sqf
#include "script_component.hpp"
#include "some_file.hpp"

#define SOME_CONSTANT value

/*
 * Author: Siege
 * Returns the object's position in ATL format.
 *
 * Arguments:
 * 0: Player <OBJECT>
 *
 * Return Value:
 * The player's position in ATL format <ARRAY>
 *
 * Example:
 * [player] call ace_common_fnc_getObjPosATL
 * [player] call EFUNC(core, getObjPosATL)
 */

params [
  ["_object", objNull, [objNull]]
];

getPosATL _object
```


## 3. [Macros](https://community.bistudio.com/wiki/PreProcessor_Commands#Macros)
This section will define the ``GVAR`` and ``FUNC`` macro families as well as any custom macros.  To see a more complete list of available macros, see [ACE 3's Coding Guidelines](https://ace3.acemod.org/wiki/development/coding-guidelines.html#2-macro-usage) or the [CBA_A3 Documentation](https://cbateam.github.io/CBA_A3/docs/index/Macros.html).  Note that since sia3f does not make use of a stringtable, the STRING family macros do not apply.  No macros are required, but those defined below are recommended.

### 3.1 GVAR Family
The ``GVAR`` macro family enables easy access of global variables from the current or other modules.  It is strongly recommended to use these in order to prevent duplicate variable names in different modules.  The macro family expands as follows, for the example of the module 'balls':

|Macros|Description|Expands to|
|------|-----------|----------|
|GVAR(face)|Gets the ``face`` global variable from the current module.|``sia3f_balls_face``|
|QGVAR(face)|Gets the ``face`` global variable from the current module as a string.|``"sia3f_balls_face"``|
|QQGVAR(face)|Gets the ``face`` global variable from the current module with double quotations.  Used inside ``QUOTE`` macros or other strings where double quotation is required.|``""sia3f_balls_face""``|
|EGVAR(leg, face)|Gets the ``face`` global variable from the ``leg`` module.|``sia3f_leg_face``|
|QEGVAR(leg, face)|Gets the ``face`` global variable from the ``leg`` module as a string.|``"sia3f_leg_face"``|
|QQEGVAR(leg, face)|Gets the ``face`` global variable from the ``leg`` module with double quotations.  Used inside ``QUOTE`` macros or other strings where double quotation is required.|``""sia3f_leg_face""``|

### 3.2 FUNC Family
The ``FUNC`` macro family enables easy access of functions from the current or other modules.  Use of these macros is recommended in order to ensure the proper naming convention is used when attempting to run macros.  The macro family expands as follows, for the example of the module 'balls':
|Macros|Description|Expands to|
|------|-----------|----------|
|FUNC(face)|Gets the ``face`` function from the current module.|``sia3f_balls_fnc_face``|
|QFUNC(face)|Gets the ``face`` function from the current module as a string.|``"sia3f_balls_fnc_face"``|
|EFUNC(leg, face)|Gets the ``face`` function from the ``leg`` module.|``sia3f_leg_fnc_face``|
|QEFUNC(leg, face)|Gets the ``face`` function from the ``leg`` module as a string.|``"sia3f_leg_fnc_face"``|

### 3.3 Custom Macros
This section will define the most useful custom macros in sia3f.  To see a full list of ALL macros, visit the individual module's README.  These macros will only be available in the module they are defined in or if they are imported in ``script_component.hpp``.  Each section will define any other modules it imports from directly; To determine ALL of the modules it imports from, go to the imported modules and see what those import from.  Unless specified, all modules import from the ``main`` module.  This section will be organized alphabetically, except for the main module, which will be first.  If a module is not present, one can safely assume that it only imports from ``main`` and does not define any custom macros.

#### 3.3.1 [main](https://github.com/Soliders-in-Arms-Arma-3-Group/sia3f/tree/main/addons/main#custom-macro-definitions)
Imports CBA macros.
|Macros|Description|Expands to|
|------|-----------|----------|
|GUI_THEME_COLOR|Gets an array of the user defined GUI colors. Intended for use in .hpp files when defining colors for a GUI.|``{0.13,0.54,0.21,0.8}`` (by default)|


# 4. Code Style
sia3f's style is identical to [ACE3's Code Style](https://ace3.acemod.org/wiki/development/coding-guidelines.html#5-code-style).


# 5. Code Standards
This section will define standards for how code will be written.  The difference between this section and section 4. Code Style is that while code style does not affect how a program is executed, code standards do.  Some standards are defined elsewhere, notably variable naming conventions and usage.

## 5.1 General Standards

### 5.1.1 Error Testing
All functions must be tested.  If one returns an error or does not function properly, it must be fixed before being merged/committed into the main branch.

### 5.1.2 Unreachable Code
There shall be no unreachable code.  For example, the following code is prohibited:
```sqf
if (false) then {
  // this code is unreachable
};
```
or
```sqf
while { true } do {
  if (some condition) then {
    break;
    systemChat "this code will never be executed";
  };
};
```

### 5.1.3 Always true/false conditions
No conditions that are always true or false shall exist.  For example, the following code is prohibited:
```sqf
if (1 == 1) then {
  // this if statement is superfluous since the code within will always be executed.
};
```

### 5.1.4 Function complexity
A function should only perform one core task.  If an operation (such as getting a value) is sufficiently complex, it may be necessary to move it to a new function.  A good rule of thumb is to ensure functions do not surpass 250 lines of code, excluding function headers and includes.  This point is largely subjective, so use your best judgement (although if a function is 1000 lines long, it's almost certainly too complex).

### 5.1.5 Return values
If a function is intended to fetch a value, then it MUST always return a value of some sort, even if an error is encountered.  If a function is intended to perform a task, no return value is required.  However, it is highly recommended to provide a boolean return value to indicate if the function was executed properly.

### 5.1.6 Proper use of code parameters in commands
In commands such as ``for`` and ``while``, where it is possible to execute code in areas intended for specific actions, no actions other than the intended ones are allowed.  For example:
Good:
```sqf
for [{ private _i = 0 }, { _i < 10 }, { _i = _i + 1 }] do {
  systemChat str _i;
};
```

Bad:
```sqf
while { someObject setPos (getPos player); true } do {};
```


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
1. Ensure that the folder that contains the ``addons`` folder is named ``sia3f``.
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
6. Run the ``make.py`` script.  This should build the mod into ``.\release\@sia3f``.