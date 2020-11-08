### [CAU_xChat_fnc_role](https://github.com/ConnorAU/A3ExtendedChat/blob/master/addon/functions/fn_role.sqf)
![Arguments: Global](https://community.bistudio.com/wikidata/images/2/25/arguments_global.gif) ![Effect: Global](https://community.bistudio.com/wikidata/images/f/f7/effects_global.gif)

#### Definition: 
Contains all code required for the role system to work.  

#### Syntax:
- Command: String - keyword used to call the command  
	Supported Commands:  
	- `create`  
		Argument:  
			0 : STRING - Name of the role  
			1 : ARRAY or STRING - RGBA color array or hex code (Optional, default: mention color defined in settings)  
			2 : ARRAY - Array of unit owner ids to add to the role on creation (Optional, default: [])  
		Return: NUMBER - New role id, -1 if a role with that name already exists  
	- `delete`  
		Argument: NUMBER - Role ID  
		Return: BOOL - true if role was successfully deleted  
	- `add`  
		Argument:  
			0 : NUMBER - Role ID  
			1 : NUMBER or ARRAY - Owner ID of unit(s) to add to role  
		Return: BOOL - true if IDs were successfully added  
	- `remove`  
		Argument:  
			0 : NUMBER - Role ID  
			1 : NUMBER or ARRAY - Owner ID of unit(s) to remove from role  
		Return: BOOL - true if IDs were successfully removed  
	- `getAllRoles`  
		Argument: NOTHING  
		Return: ARRAY - All roles in role data format `[role id,name,color,owner ids]`  
	- `getRole`  
		Argument: NUMBER - Role ID  
		Return: ARRAY - Role data format  
	- `getUnitRoles`  
		Argument: OBJECT - Unit to get roles of  
		Return: ARRAY - All roles unit is part of in role data format  
	- `getOwnerIDRoles`  
		Argument: NUMBER - Owner ID to get roles of  
		Return: ARRAY - All roles owner id is part of in role data format  

#### Example 1:
```sqf
["create",["My Role",[0,1,0,1],[clientOwner]]] call CAU_xChat_fnc_role;
// 0
```

#### Example 2:
```sqf
["delete",0] call CAU_xChat_fnc_role;
// true/false
```

#### Example 3:
```sqf
["add",[0,clientOwner]] call CAU_xChat_fnc_role;
["add",[0,[3,4,5]]] call CAU_xChat_fnc_role;
// true/false
```

#### Example 4:
```sqf
["remove",[0,clientOwner]] call CAU_xChat_fnc_role;
["remove",[0,[3,4,5]]] call CAU_xChat_fnc_role;
// true/false
```

#### Example 5:
```sqf
["getAllRoles"] call CAU_xChat_fnc_role;
// [[0,"My Role","#FF00FF00",[3]],...]
```

#### Example 6:
```sqf
["getRole",0] call CAU_xChat_fnc_role;
// [0,"My Role","#FF00FF00",[3]]
```

#### Example 7:
```sqf
["getUnitRoles",player] call CAU_xChat_fnc_role;
// [[0,"My Role","#FF00FF00",[3]],...]
```

#### Example 8:
```sqf
["getOwnerIDRoles",clientOwner] call CAU_xChat_fnc_role;
// [[0,"My Role","#FF00FF00",[3]],...]
```
