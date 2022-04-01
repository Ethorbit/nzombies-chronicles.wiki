Chronicles already saves data for things like Maps, Record System, Logs and more to the SQLite database (sv.db)

However, you may want to save all this data to a MySQL database instead if you have multiple servers or want to display it on a website. Thanks to NZC's SQL hooks, this is pretty easy with the only downside being the Load hooks must return a table with specific variable names.


First, [install mysqloo](https://github.com/FredyH/MySQLOO) if you haven't already.

Create the server addon structure:
* addons/
   * nzombies-mysql-saver/
       * lua/ 
          * autorun/
             * server/
                * nzc-mysql.lua
                * nzc-mysql-tables.lua
                * nzc-save-to-mysql-tables.lua
                * nzc-load-from-mysql-tables.lua

Inside nzc-mysql.lua:
```lua
require("mysqloo")

local dbHost = "host-example.com"
local dbUser = "username"
local dbPass = "password"
local dbName = "database_name"
local dbPort = 3306

NZC_MySQL = NZC_MySQL or {}
NZC_MySQL.DBConnected = false
NZC_MySQL.DB = mysqloo.connect(dbHost, dbUser, dbPass, dbName, dbPort)

function db:onConnected()
    NZC_MySQL.DBConnected = true
    print("Your nZombies MySQL plugin successfully connected to the database.")
end 

function db:onConnectionFailed(err)
    ServerLog("Your nZombies MySQL plugin failed to connect to the database!", err)
end 

db:connect()
```

Inside nzc-mysql-tables.lua:
```lua

```

Inside nzc-save-to-mysql-tables.lua:
```lua
-- Save map data:
hook.Add("nzSQL.MapUpdated", "MySQLPlugin_SavingNZCMapData", function(map_data) 
    if !NZC_MySQL.DBConnected then return end
end) 
```

Inside nzc-load-from-mysql-tables.lua:
```lua
-- Get a map's data:
hook.Add("nzSQL.GetMapData", "MySQLPlugin_GetMapDataFromName", function(map_name)

end)
```

Restart and check the server console for related errors.