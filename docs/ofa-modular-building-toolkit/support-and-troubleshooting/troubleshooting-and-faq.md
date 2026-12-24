# Troubleshooting & FAQ

Look first at the Output Log, category `LogOFAModularBuilding`: ignored meshes and buildings that are too large are named there.

#### Walls

**1. Why is nothing built?**

* The building needs a `Kit`, and the kit needs at least one entry with a Mesh in Walls > Modules.
* Check that Walls is on, and that the walls are not set to `None` in the Segment Walls of the points.
* A spline needs at least two points.

**2. Why do my walls overlap, leave gaps, or stand beside the spline?**

* Check that Fit is `Bounds` on this entry: with `Pivot`, the pivot of the mesh has to be at one precise place.
* If a part of the mesh sticks out of the module, set the real length in Size and Fit to `Pivot`. See [2.2](../designer-guide/2.2-the-kit-and-your-meshes.md#correct-a-mesh-in-the-kit).

**3. Why do I see the back of the walls?**

* With `Inside` or `Outside`, choose the other one: the wall also moves to the other side of the spline.
* With `TwoSides` or `Centered`, use `bFlipSides`.
* If only one mesh is wrong, set the Z of its Rotation to `180` in the kit.

**4. Why do I get a pillar instead of my corner?**

* L-shaped corners need a right angle, two straight walls, a corner mesh in the kit for each face, and walls long enough for their arms. The full list is in [2.1](../designer-guide/2.1-building-settings.md#3-corners).

**5. Why is there a pillar in the middle of my wall?**

* A point is there. Select it and set its Corner to `None`.

**6. Why does my curved wall look like a polygon?**

* The mesh has no edges to bend. Add cuts along its length. See [2.2](../designer-guide/2.2-the-kit-and-your-meshes.md#meshes-for-curved-walls).

**7. Why is my building slow to edit?**

* Curved walls: set Collision Complexity to Use Simple Collision As Complex on their static meshes.
* Very large building: split it. See [4.2](../reference/4.2-performance-and-limits.md#rebuild-time).

**8. Why does light come through my curved walls?**

* Spline meshes have no distance field, and software Lumen uses them. Straight walls do not have this problem.

#### Floors and Ceilings

**9. Why is there no floor or no ceiling?**

* The spline must be a closed loop, and the kit needs a Floor Tile or a Ceiling Tile.
* A tile is kept only if its center is inside the outline: a room smaller than a tile can have none.

**10. Why does the floor go out of the walls, or leave a gap?**

* The outline does not follow the grid of the tiles. Put the points at multiples of the size of a tile, starting from the first point.
* If the tile has a border that goes over the next one, set its real size in Size.

**11. Why do my floor and the ceiling below flicker?**

* They are in the same place. Keep only one of the two. See [2.5](../designer-guide/2.5-recipes.md#a-building-with-several-floors).

#### Openings

**12. Why does my door not open the wall?**

* The box of its cutter must go into the wall by more than 1 cm. Select the cutter to see the box.
* For a floor or a ceiling, turn on `bCutFloor` or `bCutCeiling`.
* If the door appears in game, its Blueprint must call `NotifyBuildings`. See [3.1](../blueprint-and-c++-guide/3.1-change-a-building-in-game.md).

**13. Why does my door remove too much?**

* Its box touches the next modules. Make it narrower than a module, and place the door in the middle of one.
* If the floor above opens too, lower the top of the box.

**14. Can it cut a hole in a mesh?**

* No. It removes whole modules, and the door brings the piece of wall around it. Your walls stay instanced.

#### In Game

**15. Why does my building not move in game?**

* Its root is Static. Set it to Movable in the Blueprint of the building.

**16. Why does the AI not go through a new opening?**

* The navigation is not rebuilt in game by default. In Project Settings > Navigation Mesh, set Runtime Generation to Dynamic.

**17. Why are my walls gray in the packaged game?**

* The material was not saved with Used with Instanced Static Meshes or Used with Spline Meshes. Turn them on in the material and save it.

**18. Does it work in multiplayer?**

* Buildings made in the editor are part of the level, as any mesh. Changes made in game are not replicated: make the same calls on each machine. See [3.1](../blueprint-and-c++-guide/3.1-change-a-building-in-game.md#multiplayer).

#### General

**19. Can I use meshes bought on Fab?**

* Yes, if they are modular. Correct their pivots in the kit, without a new export.

**20. Can I move or delete one module by hand?**

* No: the pieces are made again at each change. Use a cutter to remove one, and place your own mesh there.

**21. Can I use the example kit in my game?**

* The meshes are there to show how a kit is made, and you can use them. Copy them to your own folder first: an update of the plugin replaces its content.

**22. Where can I get help?**

* On the OFA Frameworks Discord: [discord.gg/WcTRpQ5yvz](https://discord.gg/WcTRpQ5yvz).
