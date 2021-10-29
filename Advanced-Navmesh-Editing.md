## Attributes

There are several attributes that can be applied to single nav areas, that will have impact on the zombies behaviour.
While there are many attributes you can set on nav areas the following sections will only list those that have impact on zombies.

### Jumping

While zombies have a build in jumping logic, that enables them to do basic jumping. This logic can fail sometimes especially on difficult(very high jumps).
You can improve this behavior by setting the `NAV_MESH_JUMP` attribute on a navmesh area. To do that look at the mesh in nav edit mode and use the `nav_jump` command. If you want to remove the attribute you can use the `nav_no_jump` command.

Zombies that enter a nav area with the jump attribute set will jump immediately on entering.

**Example:**

![Example](http://i.imgur.com/AU5n3Zy.jpg?1)

A Zombie entering the crossed area from the ground would jump on top of the boat. A zombie entering the navmesh from on top of the boat would **not** jump down. That means those jumps only work in one direction(up) unless the area is not on flat ground (height change is 0). So if you want a zombie to jump all directions the navmesh must be placed on flat ground, so that every adjacent mesh is on the same level.