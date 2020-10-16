### [CAU_xChat_fnc_emoji](https://github.com/ConnorAU/A3ExtendedChat/blob/master/addon/functions/fn_emoji.sqf)

#### Definition: 
Contains all code required for the emoji system to work.  

#### Syntax:
- Command: String - keyword used to call the command  
	Supported Commands:
	- `getList`  
		Argument: Bool - `true` return all emojis, `false` return only those where the condition passes  
		Return: Array of Arrays - `[displayName,icon,keyword,shortcut,isMissionEmoji,condition]`  
	- `getItem`  
		Arguments:  
			1 : String - emoji keyword  
			2 : Bool - `true` ignore condition, `false` return only if the condition passes  
		Return: Array - `[displayName,icon,keyword,shortcut,isMissionEmoji,condition]` 
	- `getImage`  
		Argument: String - Emoji keyword (without surrounding : characters)  
		Return: String - Returns the emoji image path string wrapped with &lt;img&gt; tags   
	- `isAvailable`  
		Argument: Bool - `true` ignore conditions, `false` evaluate conditions  
		Return: Bool - `true` if there is at least one emoji available to use  

#### Example 1:
```sqf
["getList",false] call CAU_xChat_fnc_emoji;
// [["Angry","cau\extendedchat\emojipack\twemoji\images\angry.paa","angry",">:(",true,"true"],...]
```

#### Example 2:
```sqf
["getItem",["+1",true]] call CAU_xChat_fnc_emoji;
// ["Thumb Up","cau\extendedchat\emojipack\twemoji\images\thumb_up.paa","+1",""]
```

#### Example 3:
```sqf
["getImage","clap"] call CAU_xChat_fnc_emoji; 
// "<img color='#FFFFFF' image='cau\extendedchat\emojipack\twemoji\images\clap.paa'/>"
```

#### Example 4:
```sqf
["isAvailable",true] call CAU_xChat_fnc_emoji;
// true/false
```
