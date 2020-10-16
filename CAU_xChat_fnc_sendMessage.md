### [CAU_xChat_fnc_sendMessage](https://github.com/ConnorAU/A3ExtendedChat/blob/master/addon/functions/fn_sendMessage.sqf)
![Arguments: Global](https://community.bistudio.com/wikidata/images/2/25/arguments_global.gif) ![Effect: Local](https://community.bistudio.com/wikidata/images/5/52/effects_local.gif)  

#### **Warning**:
This function is deprecated as of A3 1.99+ and only exists to maintain backwards compatibility. Please use the native chat sqf commands.

#### Definition: 
Replaces sqf commands used for printing messages to chat.  

#### Syntax:
- Command: String - sqf command to perform  
    Supported Commands:
    - [systemChat](https://community.bistudio.com/wiki/systemChat)
    - [globalChat](https://community.bistudio.com/wiki/globalChat)
    - [sideChat](https://community.bistudio.com/wiki/sideChat)
    - [commandChat](https://community.bistudio.com/wiki/commandChat)
    - [groupChat](https://community.bistudio.com/wiki/groupChat)
    - [vehicleChat](https://community.bistudio.com/wiki/vehicleChat)
    - directChat (not an sqf command, but supported in this system)
    - [customChat](https://community.bistudio.com/wiki/customChat)
- Arguments: Array
    - Message: String - Text to print to the message feed
    - Sender: Object (Optional, not required for systemChat)
    - ChannelID: Number (6-15) (Optional, only required for custom channels)

#### Example 1:
```sqf
["systemChat",["This is systemChat"]] call CAU_xChat_fnc_sendMessage;
["globalChat",["This is globalChat",player]] call CAU_xChat_fnc_sendMessage;
["sideChat",["This is sideChat",player]] call CAU_xChat_fnc_sendMessage;
["commandChat",["This is commandChat",player]] call CAU_xChat_fnc_sendMessage;
["groupChat",["This is groupChat",player]] call CAU_xChat_fnc_sendMessage;
["vehicleChat",["This is vehicleChat",player]] call CAU_xChat_fnc_sendMessage;
["directChat",["This is directChat",player]] call CAU_xChat_fnc_sendMessage;
["customChat",["This is customChat",player,6]] call CAU_xChat_fnc_sendMessage;
```

#### Example 2:
```sqf
// remoteExec a systemChat message to everyone
["systemChat",["This is systemChat"]] remoteExecCall ["CAU_xChat_fnc_sendMessage"];
```
