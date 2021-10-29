# Nav Locker Tool
Navlocks is the thing that allows your zombies to become "aware" of doors or areas they can't pass which would otherwise have a navmesh they could. It allows permanent locking of navmeshes to prevent them from going certain areas without deleting parts of a navmesh that might be used in another gamemode, or they can be linked to doors only preventing zombies from passing if that door's link is not open. The tool requires Advanced Mode to appear in the tool list. It does not come with any options.


![](http://i.imgur.com/XV3t11H.png)

_A permanently locked navmesh._

### Tool and Controls

- Left Click: Click on a door with a link, then on a navmesh to lock that navmesh to that door.
- Right Click: Permanently lock a navmesh or remove existing locks.

### Tips and Tricks

- Zombies unable to navigate out of locked navmeshes, but _can_ navigate into them.
- Navlocks are best applied to small navmeshes, or it can potentially disrupt navigation when near.
- Use permanent Navlocks to cut off entire areas or connections that you placed props in, without having to delete the navmesh.
- To be able to see navmeshes that are navlocked, you will _need_ to set convar `developer 1` and be the host of the server.
- Door-linked navlocks are green, permanently locked ones are red.
- Navlocks only appear when looking directly at the navmesh with the tool out.

### Gallery
![](http://i.imgur.com/O3VPAej.png)

_A poorly made Navlock._

![](http://i.imgur.com/duKrXU9.png)

_A well made Navlock._