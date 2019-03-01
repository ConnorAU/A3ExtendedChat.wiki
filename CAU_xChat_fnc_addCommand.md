### [CAU_xChat_fnc_addCommand](https://github.com/ConnorAU/A3ExtendedChat/blob/master/addon/functions/fn_addCommand.sqf)
![Effect: Local](https://community.bistudio.com/wikidata/images/5/52/effects_local.gif)
#### Definition: 
Add new command keyword and associated action. When the command is called in chat, any additional text written after the keyword will be provided as an argument to the action.

#### Syntax:
* Command: String - keyword used to call the command
* Action: Code - The code to be executed when the command is called
* Permanent: Bool - Prevent the command code from being overwritten (Optional, default: true)

#### Example:
```sqf
["myCommand",{
    hint format["Command executed with the following arguments: %1",_this];
}] call CAU_xChat_fnc_addCommand;
```