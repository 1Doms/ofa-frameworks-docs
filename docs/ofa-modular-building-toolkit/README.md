# 1.1: Core Concepts & How It Works

OFA Modular Building Toolkit builds walls, floors and ceilings along a spline, from your own modular meshes. Move the points of the spline, and the building follows. Place a door on a wall, and the wall opens. Move the door, and the wall closes behind it.

There is no new editor mode and no new window: one actor, its spline and the Details panel.

![The demo level: a two-floor keep with battlements, a round hall, attached houses and a yard wall](images/demo-overview.jpg)

#### Three Pieces

| Piece | Its role | Where it lives |
| --- | --- | --- |
| Kit (`UOFAModularBuildingKit`) | Lists your meshes: wall modules, corners, pillar, floor tile, ceiling tile | A Data Asset, shared by all the buildings of a style |
| Building (`AOFAModularBuilding`) | Follows its spline and places the meshes of its kit | An actor in the level, usually a Blueprint child with its kit |
| Cutter (`UOFAModularBuildingCutterComponent`) | A box that opens the buildings it goes into | A component in the Blueprint of your door, window or ladder |

```mermaid
flowchart LR
    Kit["<b>Kit</b><br/>your meshes"] --> Building["<b>Building</b><br/>walls, floor, ceiling"]
    Spline["<b>Spline</b><br/>points of the outline"] --> Building
    Cutter["<b>Cutter</b><br/>box in a door, a window, a ladder"] -->|"removes the pieces it goes into"| Building
```

#### How a Wall Is Built

A segment is the part of the spline between two points. For each segment, the building:

1. picks wall modules at random in the kit, from its `Seed`: the same seed always gives the same building;
2. adds modules as long as one more brings the wall closer to the length of the segment;
3. stretches or shrinks them all a little, so they fill the segment exactly;
4. places a pillar or a corner on the points, if you ask for it;
5. removes the pieces that a cutter goes into.

A straight segment uses instances of your meshes. A curved segment bends the same meshes along the curve. Both have the collision of your static meshes.

#### In the Editor and in Game

* In the editor, the building is rebuilt on each change: a setting, a point, a door that moves, an undo. The pieces are made by the building, so do not edit them one by one: change the kit, the spline or the settings.
* The pieces are saved with the level. A packaged game loads them like any other mesh.
* In game, nothing is rebuilt alone. Your Blueprint calls `Rebuild` or `NotifyBuildings` when something changes. See [3.1: Change a Building in Game](blueprint-and-c++-guide/3.1-change-a-building-in-game.md).

#### What You Need

* Unreal Engine 5.7, 5.8 or 5.9, on Windows. No other plugin.
* Modular meshes, yours or from Fab. Walls, pillars and tiles are placed by their box, wherever their pivot is, and the kit can correct a mesh. See [2.2: The Kit & Your Meshes](designer-guide/2.2-the-kit-and-your-meshes.md).

The plugin comes with an example kit made of plain blocks with the engine's grid: 20 meshes, 3 kits, 6 Blueprints and two demo levels. Replace them with your own meshes.

#### Good to Know Before You Start

* An opening removes whole modules. The Blueprint of your door brings the piece of wall around it.
* Clean corners are right angles. A pillar hides the other angles.
* Floors and ceilings are tiles on a grid: they are clean when the outline follows the grid.
* Walls stay level: they do not follow the terrain.

The full list is in [4.2: Performance & Limits](reference/4.2-performance-and-limits.md).
