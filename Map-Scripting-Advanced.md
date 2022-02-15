This page contains guides on how to use the various nZombies-specific scripting features and entities. For quick reference and templates, see [Reference/Copy-paste Snippets](https://github.com/Zet0rz/nzombies/wiki/Map-Script-Reference-Snippets). For guide on how to setup the map script itself, see [Map Scripting](https://github.com/Zet0rz/nzombies/wiki/Map-Scripting).

***
# Table of Contents

- [Item Carry System](https://github.com/Ethorbit/nZombies-Chronicles/Map-Scripting-Advanced#item-carry-system)
- [Buildables](https://github.com/Ethorbit/nZombies-Chronicles/wiki/Map-Scripting-Advanced#buildables)
- [Step-based Easter Eggs](https://github.com/Ethorbit/nZombies-Chronicles/wiki/Map-Scripting-Advanced#item-carry-system)
- [Round](https://github.com/https://github.com/Ethorbit/nZombies-Chronicles/Map-Scripting-Advanced#item-carry-system)

***

## Item Carry System
### Deprecated!
Chronicles has added its own Workbench Item system written from scratch, available in the Creative Mode Menu. You can continue to script them yourselves if you're more comfortable with that, but it may or may not work anymore.
<br></br>
<br></br>

The Item Carry System is the system that handles inventory, similar to objects found in many of the later Zombies Maps that are used for Easter Eggs. It enables you to create objects that act as an item, with icon, text, functions, and registration of items.

### Creation

An ItemCarry object is created with this constructor:
```Lua
local item = nzItemCarry:CreateCategory("id")
```
_Provide a unique ID for each item that needs to be treated seperately._

The object can then be manipulated with a set of functions _(See [Reference/ItemCarry](https://github.com/Zet0rz/nzombies/wiki/Map-Script-Reference-Snippets#ItemCarry))_. After setting all desired variables, call this function to network it:
```Lua
item:Update()
```
This will network all changed variables that are needed by the client, such as text and icon. You also need to call this every time you change any of these, if you so choose to do that.

### Spawning Items

Any item can be registered to the object, meaning these items will display the text that was set in the object, and will, when picked up with E _(Unless overwritten with [ItemCarry/SetPickupFunction]())_, disappear and give the player the item into his inventory.

An item can be registered like this:
```Lua
prop = ents.Create("nz_script_prop")
prop:Spawn()
item:RegisterEntity( prop )
```

It is recommended to do this in [ItemCarry/SetResetFunction]() which gets called whenever a player carrying the item leaves and the item is not set to drop. If you spawn the prop in this function, you can trigger it on game begin like this:
```Lua
function mapscript.OnGameBegin()
	item:Reset()
end
```

***

## Buildables

### Deprecated!
Chronicles has added Workbench & Buildables to the Creative Mode menu which was meant to deprecate all of this. It uses its own system written from scratch. You can continue to script them yourselves if you're more comfortable with that, but it may or may not work anymore.
<br></br>
<br></br>

Buildables ties into the Item Carry System a lot, as each part is defined as a unique ItemCarry object (by ID). It is required to have created those ItemCarry objects as well, if you wish for the buildable to be possible to make.

### Creating a Buildable

A buildable is defined by a table which contains a model, a position relative to its own table, an angle relative to the table, and a list of parts. It can also contain functions used to define what the item itself does. This is how it looks:
```Lua
{
	model = "model/of/finished/item.mdl",
	pos = Vector(), -- (Relative to tables own pos)
	ang = Angle(), -- (Relative too)
	parts = {
		[id1] = {submaterials}, -- Submaterials to "unhide" when this part is added
		[id2] = {submaterials}, -- id's are ItemCarry object IDs
		[id3] = {submaterials},
		-- You can have as many as you want
	},
	partadded = function(table, id, ply) -- When a part is added (optional)
	
	end,
	finishfunc = function(table) -- When all parts have been added (optional)
		
	end,
	usefunc = function(table, ply) -- When it's completed and a player presses E (optional)
		
	end,
	text = "string" -- Text to display when player is looking (after finished) (optional)
}
```
It creates a prop by the model defined in the _model_ field, but sets all submaterials to invisible. Then, as a part from the _parts_ subtable is added, the submaterials of the IDs listed in that table gets reset to become visible again. This means you "build" the prop texture-by-texture.