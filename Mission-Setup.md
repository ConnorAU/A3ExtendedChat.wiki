1. Add the following properties to the `description.ext` of your mission and configure them to your liking.
```cpp
// Enables the extended chat mod
CAU_xChat_enabled = 1; // 0 - disabled, 1 - enabled

// Enables the use of emojis in chat. Automatically disabled if no emojis are found on the client
CAU_xChat_emojis = 1; // 0 - disabled, 1 - enabled

// Toggle "<Name> connected" logs when a player loads into mission
CAU_xChat_connectMessages = 1; // 0 - disabled, 1 - enabled

// Toggle "<Name> disconnected" logs when a player leaves the mission
CAU_xChat_disconnectMessages = 1; // 0 - disabled, 1 - enabled

// Toggle "<Name1> was killed by <Name2>" and "<Name> was killed" when a player dies
CAU_xChat_deathMessages = 1; // 0 - disabled, 1 - enabled

// System logs printed to chat when the player loads into the mission
CAU_xChat_MOTD[]={
//  {delay before printing,message}
    {0,"This message printed immediately"},
    {2,"This message printed after a 2 second delay"}
};
```
2. If using function whitelisting in `CfgRemoteExec`, add the following lines
```cpp
class CAU_xChat_fnc_sendMessage {allowedTargets=0;};
class CAU_xChat_fnc_log {allowedTargets=2;};
class CAU_xChat_fnc_radioChannelCustom {allowedTargets=2;};
```

### Additional Setup (Script version only)
1. Download the script version of this mod from the [releases](https://github.com/ConnorAU/A3ExtendedChat/releases) page
2. Drag and drop the `cau` folder into your mission root
3. Open your `description.ext`
4. Add the following line inside class `CfgFunctions`
```cpp
#include "cau\extendedchat\CfgFunctions.cpp"
```
5. Add the following line inside class `RscTitles`
```cpp
#include "cau\extendedchat\RscTitles.cpp"
```
6. Merge the `stringtable.xml` from the script release with your mission `stringtable.xml`, ensuring the `CAU_xChat` package is inside the `<Project></Project>` tags
7. Install dependencies: https://github.com/ConnorAU/A3UserInputMenus/wiki/Mission-Setup  


An example `description.ext` can be found inside the script release files if you are confused by any of the instructions above.
