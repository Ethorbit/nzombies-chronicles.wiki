# Template Project
Download the [template project](https://github.com/Ethorbit/nZombies-Tool-Addon-Template)
<br></br>
This is all you need, read the comments in the files and adjust accordingly to fit your custom tool needs. 
<br></br>
<br></br>
Proceed down below if you want to create everything manually.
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
# Setting up the files
* ## The tool entity
In nZombies, tools typically create and remove an entity that has its own settings. These save into configs.

Inside lua/entities, create the entity file. I've called mine `template_tool_entity.lua`
<br></br>
Add this code inside:
```lua
AddCSLuaFile()

-- This is our entity that our tool creates

ENT.Type = "anim"
ENT.PrintName = "Template Entity"
ENT.Author = "YOU"
ENT.Spawnable = false

function ENT:SetupDataTables()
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

* ## The tool files
Inside the lua/template_tool add 3 files, (you can name them whatever, but the prefixes must stay)
   * `sh_cmenu.lua`
   * `sh_tool.lua`
   * `sv_save-load.lua`

Inside sh_tool.lua, add the following custom tool code (which will allow people to create and remove an entity by left or right clicking):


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

* ## The initialization file
Inside the lua/autorun directory, create a tool initialization .lua file, I'll be placing mine here: `garrysmod/addons/custom-tools/lua/autorun/load_template_tool_files.lua`

Add the initialization code inside (If you used your own filenames (which is recommended to avoid conflicts), **MAKE SURE TO HAVE THEM MATCH HERE**):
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