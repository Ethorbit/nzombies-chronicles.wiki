## Why should you set one up?

While playing with your friends using Steam's free P2P networking is possible, the poor machine that would be handling both Singleplayer and Multiplayer code as well as background tasks like Windows Defender, Steam, Discord, etc would progressively struggle to keep up as the rounds get higher, causing everyone to lag immensely.

Before proceeding, understand that there is no such thing as "running nZombies lag-free" (or any gamemode for that matter). Garry's Mod is very old, the engine it uses is even older and nZombies is resource intensive.

However, unlike P2P or Singleplayer; a dedicated server focuses its resources on only one thing: Running the server.

## Getting the addons 
Here's a list of addons that you will very likely need, listed from important to least important:
* [Gamemode (duh)](https://github.com/Ethorbit/nZombies-Chronicles)
* [NZC maps, weapons and more](https://github.com/Ethorbit/nZombies-Chronicles/releases)
* [Content pack #1](https://steamcommunity.com/sharedfiles/filedetails/?id=675138912)
* [Content pack #2](https://steamcommunity.com/workshop/filedetails/?id=777195612)
* [TFA Base](https://steamcommunity.com/sharedfiles/filedetails/?id=415143062&searchtext=TFA+base)
* [ULX](https://steamcommunity.com/sharedfiles/filedetails/?id=557962280&searchtext=ulx)
* [Ulib](https://steamcommunity.com/workshop/filedetails/?id=557962238)

You'll want to save these to your computer using something like [Steam Workshop Downloader](https://steamworkshopdownloader.io/), so that you can upload them to your server when it's set up.

## Game server or VPS/VDS?

Before continuing, you need to decide what's important to you. Do you want/need full control of the machine that the server runs on? Or do you want a server that is quick to deploy and "just works"?

* A VPS/VDS is a full remotely accessible system that you'll install the servers on. You can do anything on this like you can with your own PC.

* A game server is automatically set up and has a control panel web page you log into with all the basic stuff you need to control the server including things like Console, Command Line, FTP, MySQL, etc

## Setting up a rented game server

Here are some great providers that the official nZombies Chronicles servers have been hosted on in the past, all with great performance and support:
* NFO Servers
* Hexane Networks
* HostHavoc

If you're picking a different provider, make sure to find one that allows lower than 33 tickrate, you're gonna need it.

## Setting up a VPS/VDS
First, you need to know the difference between VPS and VDS, because although they seem pretty much identical, the performance potential can be very different.

A VPS (Virtual Private Server) is usually cheaper than a VDS and "shared", meaning its CPU and RAM is shared with other customers. This can cause random lag spikes and can at times feel just like Singleplayer or P2P. This isn't the end of the world, a lot of the game servers do this too, but something you should consider.

A VDS (Virtual Dedicated Server) is a virtual machine (just like a VPS), except its resources are allocated to ONLY you. With this, your only limitation is the hardware.

### Picking a provider with good hardware
Garry's Mod only runs on one core, so a: 
* 1 vCPU (with the highest gigahertz possible, 3ghz or more is fine)
* 1500MB+ RAM 
* 20GB+ HDD/SSD 
* 1TB+ bandwidth or unmetered 100 MB/s+

plan should be fine. However, you might want to do a little more than just run a server, like set up a FastDL, FTP, database or something else, in which case you'll want 2 vCPUs and extra bandwidth (4TB+) so that there is headroom for that.

Here are some example providers:
* NFO Servers (used by the offical nZombies Chronicles)
* OVH
* Digital Ocean

This section is not finished yet. Check back later.

## Optimizing your server
This section is not finished yet. Check back later.
