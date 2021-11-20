# Zombie Spawn Creator
The Zombie Spawn tool is one of the most essential tools available in nZombies. Any map without one will not play and cause the system to fire "[nZ] Cannot ready you up because no zombie/player spawns have been set!". The Zombie Spawnpoints created by this tool mark the positions zombies will spawn when playing the config.



![The tool's interface](http://i.imgur.com/Cbc8ooV.png)

_The tool's interface._

### Interface and Options

The Zombie Spawn Creator tool has 2 options. It gets no extra options from Advanced Mode.
- __Spawner Type__

Select what type of zombie spawner you intend to place

- __Spawn Near Players?__


Sometimes you don't want your spawner to spawn zombies too close to players. Usually this is a good thing as it makes camping the area more difficult but for some layouts this can make the game impossible, in this case you'd want to untick this.

- __Enable Flag?__


When enabled, the spawnpoint will only spawn zombies when doors linked with the same flag as set in option 2 has been opened. When disabled, the spawnpoint will always spawn zombies if players are close enough. It is required for the second option to have any effect.

- __Flag__

When set, the spawnpoint will not spawn any zombies until doors with the same flag has been opened. It is very essential for configs to do this, as this is what prevents zombies from spawning in rooms that have not yet been opened. This is the link you use to link it with doors. It will not be set if __Enable Flag?__ has not been set.

### Tool and Controls

- Left Click: Create a Zombie Spawnpoint with the settings set in the interface.
- Right Click: Remove the Zombie Spawnpoint you're looking at.
- Reload: Update the settings on the Zombie Spawnpoint you're looking at to what you set in the interface.

### The Spawner Types
- __Normal Spawn.__

![The Zombie Spawnpoint entity](http://i.imgur.com/XugUTOe.png)

This spawns your typical nazi zombies, there's nothing special about it.

- __Special Spawn.__

![The Special Spawnpoint entity](http://i.imgur.com/xmoVRf9.png)

The Special Spawner is what dogs, nova crawlers, bosses and Who's Who uses if you have not placed any of their respective spawners in the map. If you don't feel like placing many things then this is what you want combined with Normal Spawners.