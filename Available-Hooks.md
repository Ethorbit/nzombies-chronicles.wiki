### Overview
_This page is directed at developers who want to utilize and build mods around nZombies' system_.
This page contains a list of hooks that is run from nZombies. They are run in addition to all normal Garry's Mod hooks, so be sure you also check the official [Garry's Mod Wiki](http://wiki.garrysmod.com/page/Main_Page) for those. If you feel any hook is missing and should be added, open an issue in the Issues tab.

![](https://maurits.tv/data/garrysmod/wiki/wiki.garrysmod.com/images/0/0d/NewerShared.png) Shared

![](https://maurits.tv/data/garrysmod/wiki/wiki.garrysmod.com/images/9/9f/NewerServer.png) Server

![](https://maurits.tv/data/garrysmod/wiki/wiki.garrysmod.com/images/9/90/NewerClient.png) Client

***

### Categories
- [Round](https://github.com/Zet0rz/nzombies/wiki/Available-Hooks#round)
- [Doors](https://github.com/Zet0rz/nzombies/wiki/Available-Hooks#doors)

***

### Round

***

- ![](https://maurits.tv/data/garrysmod/wiki/wiki.garrysmod.com/images/0/0d/NewerShared.png) **OnRoundWaiting**

Called when the round enters _Waiting State_. This is the base state where no game is currently going on, and players need to load a config and ready up to begin. _Note: Not called when exiting Creative Mode._ For any time the round should change to ROUND_WAITING state, see _OnRoundChangeState_.

***

- ![](https://maurits.tv/data/garrysmod/wiki/wiki.garrysmod.com/images/0/0d/NewerShared.png) **OnRoundInit**

Called when the game initializes. This happens when all players have readied up, and the 5 second countdown to the game begins.

***

- ![](https://maurits.tv/data/garrysmod/wiki/wiki.garrysmod.com/images/0/0d/NewerShared.png) **OnRoundPreparation** ([number](http://wiki.garrysmod.com/page/Category:number) round)

Called when the round enters _Prepare State_. This is when a round ends and the players get a little time to prepare for the next round.

***

- ![](https://maurits.tv/data/garrysmod/wiki/wiki.garrysmod.com/images/0/0d/NewerShared.png) **OnRoundStart** ([number](http://wiki.garrysmod.com/page/Category:number) round)

Called when the round enters begins.

***

- ![](https://maurits.tv/data/garrysmod/wiki/wiki.garrysmod.com/images/9/9f/NewerServer.png) **OnRoundThink**

Called every 0.1 seconds while a round is currently going.

***

- ![](https://maurits.tv/data/garrysmod/wiki/wiki.garrysmod.com/images/0/0d/NewerShared.png) **OnRoundEnd**

Called when all players have died and the game has ended. For when a round has ended after all zombies have been killed, see _OnRoundPreparation_.

***

- ![](https://maurits.tv/data/garrysmod/wiki/wiki.garrysmod.com/images/0/0d/NewerShared.png) **OnRoundCreative**

Called when the game enters Creative Mode. Not called when exited Creative Mode, for that see _OnRoundChangeState_.

***

- ![](https://maurits.tv/data/garrysmod/wiki/wiki.garrysmod.com/images/0/0d/NewerShared.png) **OnRoundChangeState** ([number](http://wiki.garrysmod.com/page/Category:number) newstate, [number](http://wiki.garrysmod.com/page/Category:number) oldstate)

Called whenever the round changes state. States are ROUND_WAITING, ROUND_INIT, ROUND_PROG, ROUND_GO, ROUND_CREATE.

***

### Doors

***

- ![](https://maurits.tv/data/garrysmod/wiki/wiki.garrysmod.com/images/9/9f/NewerServer.png) **OnDoorUnlocked** ([Entity](http://wiki.garrysmod.com/page/Category:Entity) door, [string](http://wiki.garrysmod.com/page/Category:string) link, [boolean](http://wiki.garrysmod.com/page/Category:boolean) rebuyable, [Player](http://wiki.garrysmod.com/page/Category:Player) ply)

Called when a door is unlocked. This is only called if the door is registered with the Door system (has been marked with the Door Locker tool).

***

- ![](https://maurits.tv/data/garrysmod/wiki/wiki.garrysmod.com/images/9/9f/NewerServer.png) **OnAllDoorsLocked**

Called when all doors have been locked. This typically happens at the start of a new game where the game resets itself.

***

- ![](https://maurits.tv/data/garrysmod/wiki/wiki.garrysmod.com/images/9/9f/NewerServer.png) **OnMapDoorLinkCreated** ([Entity](http://wiki.garrysmod.com/page/Category:Entity) door, [table](http://wiki.garrysmod.com/page/Category:table) data, [number](http://wiki.garrysmod.com/page/Category:number) map creation ID)

Called when a new door link has been created on a map door (*prop_door_rotating etc*). This is not called when a non-map door has been created, for that see _OnPropDoorLinkCreated_.

***

- ![](https://maurits.tv/data/garrysmod/wiki/wiki.garrysmod.com/images/9/9f/NewerServer.png) **OnMapDoorLinkCreated** ([Entity](http://wiki.garrysmod.com/page/Category:Entity) door, [table](http://wiki.garrysmod.com/page/Category:table) data)

Called when a new door link has been created on a non-map door (*props etc*). This is not called when a map door has been created, for that see _OnMapDoorLinkCreated_.

***

- ![](https://maurits.tv/data/garrysmod/wiki/wiki.garrysmod.com/images/9/9f/NewerServer.png) **OnMapDoorLinkRemoved** ([Entity](http://wiki.garrysmod.com/page/Category:Entity) door, [number](http://wiki.garrysmod.com/page/Category:number) map creation ID)

Called when a door link has been removed on a map door (*prop_door_rotating etc*). This is not called when a non-map door has been removed, for that see _OnPropDoorLinkRemoved_.

***

- ![](https://maurits.tv/data/garrysmod/wiki/wiki.garrysmod.com/images/9/9f/NewerServer.png) **OnPropDoorLinkRemoved** ([Entity](http://wiki.garrysmod.com/page/Category:Entity) door)

Called when a door link has been removed on a non-map door (*props etc*). This is not called when a map door has been removed, for that see _OnMapDoorLinkRemoved_.

***

