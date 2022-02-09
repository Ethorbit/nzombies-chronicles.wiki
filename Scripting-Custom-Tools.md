# Template Project
Download the [template project](https://github.com/Ethorbit/nZombies-Tool-Addon-Template)
<br></br>
This is all you need, read the comments in the files and adjust accordingly to fit your custom tool needs. 
<br></br>
<br></br>
Proceed down below if you want to follow an informative step by step.
<br></br>
# Setting up the directory structure
* Create your addon directory, I will be placing mine here: `garrysmod/addons/custom-tools`
* Create a `lua` directory inside
* Create 3 sub-directories inside that lua folder:
   * `autorun`
   * `entities`
   * `template_tool`

<br></br>
It should look like this:
* myaddonname
    * lua
      * autorun
      * entities
      * template_tool

<br></br>
## Setting up the file inside /entities
* ### The tool entity
In nZombies, tools typically create and remove an entity that has its own settings. These save into configs.

Inside lua/entities, create the entity file. I've called mine `template_tool_entity.lua`
<br></br>
For the sake of this tutorial, I've made simple code for it:
```lua
AddCSLuaFile()

-- This is our entity that our tool creates

ENT.Type = "anim"
ENT.PrintName = "Template Entity"
ENT.Author = "YOU"
ENT.Spawnable = false

function ENT:SetupDataTables() -- Settings can go here
    self:NetworkVar("Float", 1, "Scale")

    if SERVER then
        self:SetScale(1.0)
    end
end

function ENT:Initialize()
    if SERVER then
        self:SetModel("models/Kleiner.mdl")
        self:SetColor(Color(255, 255, 0))
        self:PhysicsInit(SOLID_VPHYSICS)
    end

    self:SetModelScale(self:GetScale())
end
```

## Setting up the files inside /template_tool
* ### The tool files
Inside the lua/template_tool add 3 files, (you can name them whatever, but the prefixes must stay)
   * `sh_cmenu.lua`
   * `sh_tool.lua`
   * `sv_save-load.lua`

Inside sh_tool.lua, add the following custom tool code (which will be discoverable in the Creative Mode menu and allow people to create and remove an entity by left or right clicking with it):
```lua
-- This is your tool that will be selectable in the Q-Menu in Creative Mode
-- players will be able to click it in the list which will then set their toolgun to
-- to this

nzTools:CreateTool("template_tool", {
	displayname = "Template Entity Placer",
	desc = "LMB: Place Template Entity with Given Parameters, RMB: Remove Template Entity",
	condition = function(wep, ply)
		return true
	end,

    -- Explanation of the function paramaters:
    -- wep is the toolgun itself, 
    -- ply is the dude using this tool, 
    -- tr is a trace table (See the properties of it here: https://wiki.facepunch.com/gmod/Structures/TraceResult)
    -- data is what our tool saves and what the config sends our tool and what you'd want to send to your save/load modules

	PrimaryAttack = function(wep, ply, tr, data) -- When user left-clicks with the tool, usually where you want to create the entity.
		if (IsValid(tr.Entity) and tr.Entity:GetClass() == "template_tool_entity") then -- We're editing an existing entity
			data.pos = tr.Entity:GetPos()		
			data.entity = tr.Entity
		else 
			data.pos = tr.HitPos
			data.ply = ply
		end

                nzMapping:TemplateEntity(data)
	end,
	SecondaryAttack = function(wep, ply, tr, data) -- When user right-clicks with the tool, usually where you want to delete the entity.
		if IsValid(tr.Entity) and tr.Entity:GetClass() == "template_tool_entity" then
			tr.Entity:Remove()
		end
	end,
	Reload = function(wep, ply, tr, data)

	end,
	OnEquip = function(wep, ply, data)

	end,
	OnHolster = function(wep, ply, data)

	end
}, {
	displayname = "Template Entity Placer",
	desc = "LMB: Place Template Entity with Given Parameters, RMB: Remove Template Entity",
	icon = "icon16/asterisk_yellow.png", -- You can either use a .png shipped with your addon, OR (preferrably) go to your GarrysMod/garrysmod/garrysmod_dir.vpk (open with a program like GCFScape) and into materials/icon_16/
	weight = 10, -- The more weight, the lower this tool appears in the tool list.
	condition = function(wep, ply) -- Return true for the tool to be visible, false to hide.
		return nzTools.Advanced -- This will make it so "Advanced" mode has to be checked to see this
	end,

    -- The interface, the frame is the tool selection's panel. We want to build off of that for our tool. 
    -- This is called from the tool menu and also from the C-menu panel (if you set one up).
	interface = function(frame, data) 
        local valz = {}
                -- Assign valz to data values 
		valz["ModelScale"] = data.modelscale

		local DProperties = vgui.Create( "DProperties", frame )
		DProperties:SetSize( 400, 450 )
		DProperties:SetPos( 10, 10 )
		DProperties:Dock(FILL) 
		
		function DProperties.CompileData() -- Example: if a user were to change our float panel's value to 420.0, this function adds that value to the data that will save into configs soon.
			data.modelscale = valz["ModelScale"]
			return data
		end
		
		function DProperties.UpdateData(data)
			nzTools:SendData(data, "template_tool")
		end
		
		local ModelScale_Row = DProperties:CreateRow("Model Settings", "Scale" )
		ModelScale_Row:Setup("Float", {min = 0.0, max = 20.0})
		ModelScale_Row:SetValue(valz["ModelScale"])
		ModelScale_Row.DataChanged = function( _, val ) valz["ModelScale"] = val DProperties.UpdateData(DProperties.CompileData()) end
		ModelScale_Row:SetToolTip("You dummy, this changes the scale of the model!")

		return DProperties	
	end,

        -- Default values, ALWAYS set one. Make sure it matches the data table's variable name, the one we assign our valz table's key to
	defaultdata = { 
		modelscale = 1.0
	}
})
```

Inside sh_cmenu.lua, add the following context menu code (which will allow people to interact with your tool-created-entity by holding C and right-clicking it to, for example, modify settings):
```lua
-- Creates a helpful option in the Context Menu when you right-click the entity, 
-- which gives players a menu to continue editing it AFTER it has already been placed.

properties.Add( "Template Entity Settings", {
	MenuLabel = "Edit...",
	Order = 9001,
	PrependSpacer = true,
	MenuIcon = "icon16/pencil.png",
	Filter = function( self, ent, ply ) -- Return true to show this menu for the entity (For example, if you only have return true in this, every single entity will have this property menu)
		
        if (!IsValid(ent) or !IsValid(ply)) then return false end -- Entity is not valid, we return now so our below checks don't trigger lua errors
        if (ent:GetClass() != "template_tool_entity") then return false end -- Important, change the classname to your entity's class

        -- You almost always want this property to only exist in Creative Mode
	if !nzRound:InState( ROUND_CREATE ) then return false end 
	if (!ply:IsInCreative()) then return false end

		return true 

	end,

	Action = function( self, ent ) -- When the user opens the context menu assigned to the entity (THIS RUNS CLIENTSIDE ONLY)
		local frame = vgui.Create("DFrame")
		frame:SetPos( 100, 100 )
		frame:SetSize( 300, 280 )
		frame:SetTitle( "Edit..." )
		frame:SetVisible( true )
		frame:SetDraggable( true )
		frame:ShowCloseButton( true )
		frame:MakePopup()
		frame:Center()
		
		local data = {}
		data.modelscale = ent:GetScale()

		local panel = nzTools.ToolData["template_tool"].interface(frame, data)
		panel:SetPos(10, 40)
		
		local data2 = panel.CompileData()
		panel.UpdateData = function(data)
			data2 = data
		end

		local submit = vgui.Create("DButton", frame)
		submit:SetText("Submit")
		submit:SetPos(50, 245)
		submit:SetSize(200, 25)
		submit.DoClick = function(self2)
			self:MsgStart()
				net.WriteEntity( ent )
				net.WriteTable( data2 )
			self:MsgEnd()
		end
	end,
	Receive = function( self, length, ply ) -- When the user presses the Submit button, it networks the data over to this function (THIS RUNS SERVERSIDE ONLY)
		local ent = net.ReadEntity()
		local data = net.ReadTable()

		if ( !self:Filter( ent, ply ) ) then return false end
		
		nzTools.ToolData["template_tool"].PrimaryAttack(nil, ply, {Entity = ent}, data)
	end
} )
```
Inside sv_save-load.lua, add the following code that will make nZombies find all instances of our custom tool-created-entity and save or load them from configs:
```lua
-- This is where you create the config Saver, Loader and Entity creation functionality

function nzMapping:TemplateEntity(data) -- This is both called when the config loads, and (usually) when the entity is created with the tool
	local ent = data.entity or ents.Create("template_tool_entity")

    -- Configure your entity here using the params
	if data.pos then
		ent:SetPos(data.pos)
	end

	if data.modelscale then
		ent:SetScale(data.modelscale)
	end

	ent:Spawn()

    if data.ply then -- The ply param may or may not exist, and it should only ever exist when called from where the tool calls us
        -- This is what the user sees when they undo (like from pressing Z) the entity
		undo.Create("Template Entity")
			undo.SetPlayer( data.ply )
			undo.AddEntity( ent )
		undo.Finish()
	end

	return ent
end

nzMapping:AddSaveModule("TemplateEntities", { -- This is what controls saving and loading from configs, arguably the most important thing to get right. MAKE SURE TO TEST SAVE AND LOAD your entity in a config.
	savefunc = function()
		local template_entities = {}

        -- Grabs all entities of our class and saves their properties into the config (our save module is isolated and won't conflict with other saved stuff, as long as the AddSaveModule key is unique)
		for _,v in pairs(ents.FindByClass("template_tool_entity")) do
			table.insert(template_entities, {
                pos = v:GetPos(),
                modelscale = v:GetScale()
			})
		end

		return template_entities
	end,
	loadfunc = function(data) -- Called for all the TemplateEntities from a saved config file, and returns their data
		for _,template_data in pairs(data) do
			nzMapping:TemplateEntity(template_data)
		end
	end,
	cleanents = {"template_tool_entity"},
})
```

## Setting up the file inside /autorun
* ### The initialization file
Because we are using a custom directory structure, our .lua files won't run automatically. We will create a file to do this for us.
<br></br>
<br></br>
Inside the lua/autorun directory, create a tool initialization .lua file, I'll be placing mine here: `garrysmod/addons/custom-tools/lua/autorun/load_template_tool_files.lua`

Add the initialization code inside (If you used your own filenames (which is recommended to avoid conflicts), **MAKE SURE TO REPLACE INSIDE WITH YOUR'S**):
```lua
-- Since this is a thirdparty addon, it loads inconsistently with nZombies
-- We will use this file to run our tool files AFTER the gamemode loads

if SERVER then 
    AddCSLuaFile("template_tool/sh_tool.lua")
    AddCSLuaFile("template_tool/sh_cmenu.lua")

    hook.Add("Initialize", "ToolTemplate_Initialize", function() -- Wait until the gamemode loads first.
        include("template_tool/sh_tool.lua")
        include("template_tool/sh_cmenu.lua")
        include("template_tool/sv_save-load.lua")
    end)
end

if CLIENT then
    hook.Add("InitPostEntity", "ToolTemplate_Initialize", function() -- Wait
        include("template_tool/sh_tool.lua")
        include("template_tool/sh_cmenu.lua")
    end)
end
```

# Finished!
You've just created your first custom tool with its own entity that has its own modifiable settings.
<br></br>
<br></br>
Make sure to restart the game/server and open an empty config and test the save/loading to see if it works correctly - You **don't** want to create any configs until you know everything works.