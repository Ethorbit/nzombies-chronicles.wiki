## Why should you set one up?

While playing with your friends using Steam's free P2P networking is possible, the poor machine that would be handling both Singleplayer and Multiplayer code as well as background tasks like Windows Defender, Steam, Discord, etc would progressively struggle to keep up as the rounds get higher, causing everyone to lag immensely.

Before proceeding, understand that there is no such thing as "running nZombies lag-free" (or any gamemode for that matter). Garry's Mod is very old, the engine it uses is even older and nZombies is CPU intensive.

However, unlike P2P or Singleplayer; a dedicated server focuses its resources on only one thing: Running the server.

# Getting the addons 
Here's a list of addons that you will very likely need, listed from important to least important:
* [Gamemode (duh)](https://github.com/Ethorbit/nZombies-Chronicles)
* [NZC maps, weapons and more](https://github.com/Ethorbit/nZombies-Chronicles/releases)
* [Content pack #1](https://steamcommunity.com/sharedfiles/filedetails/?id=675138912)
* [Content pack #2](https://steamcommunity.com/workshop/filedetails/?id=777195612)
* [TFA Base](https://steamcommunity.com/sharedfiles/filedetails/?id=415143062&searchtext=TFA+base)
* [ULX](https://steamcommunity.com/sharedfiles/filedetails/?id=557962280&searchtext=ulx)
* [Ulib](https://steamcommunity.com/workshop/filedetails/?id=557962238)

You'll want to save these to your computer using something like [Steam Workshop Downloader](https://steamworkshopdownloader.io/), so that you can upload them to your server when it's set up.

# Setting up a server
### Game server or VPS/VDS?

Before continuing, you need to decide what's important to you. Do you want/need full control of the machine that the server runs on? Or do you want a server that is quick to deploy and "just works"?

* A VPS/VDS is a full remotely accessible system that you'll install the servers on. You can do anything on this like you can with your own PC.

* A game server is automatically set up and has a control panel web page you log into with all the basic stuff you need to control the server including things like Console, Command Line, FTP, MySQL, etc

Sometimes a VPS provider will offer "premium VPS" or "dedicated VPS" which you can consider to be a VDS. If you're not sure, ask your provider whether the virtual cores are shared with other customers or not.

## Option A: Setting up a rented game server

Here are some great providers that the official nZombies Chronicles servers have been hosted on in the past, all with great performance and support:
* NFO Servers
* Hexane Networks
* HostHavoc

If you're picking a different provider, make sure to find one that allows 33 or lower tickrate.

## Option B: Setting up a VPS/VDS
First, you need to know the difference between VPS and VDS, because although they seem pretty much identical, the performance potential can be very different.

A VPS (Virtual Private Server) is usually cheaper than a VDS and "shared", meaning its CPU and RAM is shared with other customers. This can cause random lag spikes and can at times feel just like Singleplayer or P2P. This isn't the end of the world, a lot of the game servers do this too, but something you should consider.

A VDS (Virtual Dedicated Server) is a virtual machine (just like a VPS), except its resources are allocated to ONLY you. With this, your only limitation is the hardware.

### Picking a provider with good hardware
Garry's Mod only runs on one core, so a: 
* 1 vCPU (with the highest gigahertz possible, 3ghz or more is fine)
* 1500MB+ RAM 
* 20GB+ HDD/SSD 
* 1TB+ bandwidth / month or unmetered 100 MB/s+

plan should be fine. However, you might want to do a little more than just run a server, like set up a FastDL, FTP, database or something else, in which case you'll want 2 vCPUs and extra bandwidth allowed (4TB+ / month) so that there is headroom for that.

Here are some example providers:
* NFO Servers (used by the offical nZombies Chronicles)
* OVH
* Digital Ocean

### Setting up a Firewall
This section is not finished yet. Check back later.

### Installing and setting up SRCDS
This section is not finished yet. Check back later.

### Auto starting the SRCDS server
This section is not finished yet. Check back later.

### Setting up SFTP for easy remote file access
This section is not finished yet. Check back later.

### Setting up a basic game panel
This section is not finished yet. Check back later.
____
# Setting up downloads
Downloads are not automatic and must be set up to prevent people from missing content.

There are 2 ways your server can handle downloads:

* [Workshop DL](https://wiki.facepunch.com/gmod/Workshop_for_Dedicated_Servers)
* Fast DL

### The pros/cons of Workshop DL 
* It's simple to set up, you just need to copy paste workshop IDs into a lua file
* Clients that cap their Steam download speed will also have their the Workshop DL speeds capped
* Addons can easily get taken down through abusive reports (This has happened to Official Chronicles by angry weapon porters who think they own the copyrights to COD assets)
* Files are not compressed, download times can be long

### The pros/cons of Fast DL
* Files are compressed which can cut download size in half or more
* You have complete control over the files' existence, since they are hosted on your own web server
* You actually need a web server for this (Most game servers come with Fast DL)
* You have to compress each file individually as .bz2, files that aren't bz2 will not download. There are [tools to automate this](https://github.com/Ethorbit/FastDL-Generator) and game servers usually come with their own.
* Filenames with squiggly lines (~) will not download.

It is recommended you use Workshop DL for the addons that have been around for a while and Fast DL for new addons or ones that you own that may go against [Gmod's strict Workshop rules](https://wiki.facepunch.com/gmod/Steam_Workshop_Rules).


## Adding content with Workshop DL
This section is not finished yet. Check back later.

## Adding content with Fast DL
This section is not finished yet. Check back later.

____
# Optimizing your server
This section is not finished yet. Check back later.
