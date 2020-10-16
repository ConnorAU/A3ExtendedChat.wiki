### [CAU_xChat_fnc_radioChannelCustom](https://github.com/ConnorAU/A3ExtendedChat/blob/master/addon/functions/fn_radioChannelCustom.sqf)
![Server Execution Only](https://community.bistudio.com/wikidata/images/9/9f/Exec_Server.gif) ![Arguments: Global](https://community.bistudio.com/wikidata/images/2/25/arguments_global.gif) ![Effect: Global](https://community.bistudio.com/wikidata/images/f/f7/effects_global.gif)  

#### **Warning**:
This function is deprecated as of A3 1.99+ and only exists to maintain backwards compatibility. Please use the native radioChannel sqf commands.

#### Definition: 
Replaces sqf commands for custom radio channels. Must be executed by the server, regardless of the command.

#### Syntax:   
- Command: String - sqf command to perform   
    Supported Commands:
    - [radioChannelCreate](https://community.bistudio.com/wiki/radioChannelCreate)
    - [radioChannelAdd](https://community.bistudio.com/wiki/radioChannelAdd)
    - [radioChannelRemove](https://community.bistudio.com/wiki/radioChannelRemove)
    - [radioChannelSetLabel](https://community.bistudio.com/wiki/radioChannelSetLabel)
    - [radioChannelSetCallSign](https://community.bistudio.com/wiki/radioChannelSetCallSign)
- Arguments: Array - Varies by command, read the command BIWiki page for arguments

#### Example:  
```sqf
private _channelID = ["radioChannelCreate",[[1,0,0,1],"New Channel","%UNIT_NAME",[unit_1]]] call CAU_xChat_fnc_radioChannelCustom;

["radioChannelAdd",[_channelID,[unit_2,unit_3]]] call CAU_xChat_fnc_radioChannelCustom;

["radioChannelRemove",[_channelID,[unit_1]]] call CAU_xChat_fnc_radioChannelCustom;

["radioChannelSetLabel",[_channelID,"New Channel Label"]] call CAU_xChat_fnc_radioChannelCustom;

["radioChannelSetCallSign",[_channelID,"%UNIT_RANK. %UNIT_NAME"]] call CAU_xChat_fnc_radioChannelCustom;
```
