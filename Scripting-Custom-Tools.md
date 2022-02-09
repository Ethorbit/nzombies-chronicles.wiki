# Setting up the directory structure
* Create your addon directory, I will be placing mine here: `garrysmod/addons/custom-tools`
* Create a `lua` directory inside
* Create 3 sub-directories inside that lua folder:
   * `autorun`
   * `entities`
   * `template_tool`

<br></br>
# Setting up the files
* ## The tool files
Inside the lua/template_tool add 3 files, (you can name them whatever, but the prefixes must stay)
   * `sh_cmenu.lua`
   * `sh_tool.lua`
   * `sv_save-load.lua`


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