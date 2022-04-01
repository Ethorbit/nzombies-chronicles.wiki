Chronicles already saves data for things like Maps, Record System, Logs and more to the SQLite database (sv.db)

However, you may want to save all this data to a MySQL database instead if you have multiple servers or want to display it on a website. Thanks to NZC's SQL hooks, this is pretty easy.


First, [install mysqloo](https://github.com/FredyH/MySQLOO) if you haven't already.

Create an addon structure:
* addons/
   * nzombies-mysql-saver/
       * lua/ 
          * autorun/
             * server/
                * nz-mysql-saver.lua

Inside nz-mysql-saver.lua:
```lua
require("mysqloo")

local dbHost = "host-example.com"
local dbUser = "username"
local dbPass = "password"
local dbName = "database_name"
local dbPort = 3306

local dbConnected = false
local db = mysqloo.connect(dbHost, dbUser, dbPass, dbName, dbPort)

function db:onConnected()
    dbConnected = true
    print("Your nZombies MySQL plugin successfully connected to the database.")
end 

function db:onConnectionFailed(err)
    ServerLog("Your nZombies MySQL plugin failed to connect to the database!", err)
end 

db:connect()
-------------------------------------
-- We need to create our MySQL tables for storing the data


-------------------------------------
-- Now we will start saving NZC data

-- Save map data:
hook.Add("nzSQL.MapUpdated", "MySQLPlugin_SavingNZCMapData", function(map_data) 
    if !dbConnected then return end
end)

-------------------------------------
-- Lastly, we need to add Load hooks so NZC will load from YOUR database instead of SQLite.

-- Get a map's data:
hook.Add("nzSQL.GetMapData", "MySQLPlugin_GetMapDataFromName", function(map_name)

end)
```

Restart and check the server console for related errors.