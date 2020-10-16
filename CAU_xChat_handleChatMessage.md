### `CAU_xChat_handleChatMessage`: Scripted Eventhandler

#### Definition:
Scripted event handler that fires inside the main HandleChatMessage event. Allows overriding default behaviour.

#### Arguments:   
[As per HandleChatMessage mission eventhandler](https://community.bistudio.com/wiki/Arma_3:_Event_Handlers/addMissionEventHandler#HandleChatMessage)

#### Return overrides:
Only the last added event with a return is used to override default behaviour. 
- BOOL : `true` to block message from printing to chat, `false` to use default behaviour
- STRING : Replaces the message content
- ARRAY of STRING : `[_from,_message]` replaces the sender name and message content
- ARRAY of BOOL : `[_blockPrintToChat,_blockAddToHistory]` return `true` to block a behaviour, false to allow

#### Example:
```sqf
[missionNamespace,"CAU_xChat_handleChatMessage",{
	params ["_channel"];
	[false,_channel == 0] // Disable adding global chat messages to history
}] call BIS_fnc_addScriptedEventhandler;
```
