### [CAU_xChat_fnc_emoji](https://github.com/ConnorAU/A3ExtendedChat/blob/master/addon/functions/fn_emoji.sqf)

#### Definition: 
Contains all code required for the emoji system to work.  

#### Syntax:
- Command: String - keyword used to call the command  
    Supported Commands:
    - `getImage`  
        Argument: String - Emoji keyword (without surrounding : characters)  
        Return: String - Returns the emoji image path string wrapped with &lt;img&gt; tags  
    - `getList`  
        Argument: Bool - `true` return all emojis, `false` return only those where the condition passes  
        Return: Array of Arrays - `[displayName,icon,keyword,shortcut,isMissionEmoji,condition]`  

#### Example 1:
```sqf
["getImage","clap"] call CAU_xChat_fnc_emoji; 
// "<img color='#FFFFFF' image='cau\extendedchat\emojipack\twemoji\images\clap.paa'/>"
```

#### Example 2:
```sqf
["getList",false] call CAU_xChat_fnc_emoji;
// [["Angry","cau\extendedchat\emojipack\twemoji\images\angry.paa","angry",">:(",true,"true"],...]
```
