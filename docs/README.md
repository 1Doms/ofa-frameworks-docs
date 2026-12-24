# 1.1: Welcome to OFA Frameworks

OFA Frameworks is a collection of modular gameplay plugins for Unreal Engine built around a simple conviction: taking the time to carefully design and architect systems on paper before writing code leads to tools that are intuitive to use, easy to maintain, and ready to scale.

> Built for Solo Developers and Studios Alike
>
> Whether you are an independent creator prototyping your game alone or a studio engineering team managing hundreds of active entities, each plugin is crafted to fit naturally into your workflow without forcing a rigid project structure.

**The "Puzzle Piece" Philosophy**

Developing a game requires combining many distinct mechanics: spatial targeting, contextual interactions, characters, quests, level building, and audio. Rather than bundling everything into a single monolithic template, OFA Frameworks breaks these mechanics down into focused building blocks:

* Every Plugin Stands Alone: no OFA plugin needs another plugin to compile or run, so you install only the pieces your project requires. A plugin built on another one carries that one's module inside its own package.
* One Foundation, Reused: plugins that share a need share the code instead of each rewriting it. OFA Interaction System is built on OFA Target System: its components extend Target's, and it ships its own copy of the Target module. Interactions therefore use the same detection and scoring, with no extra raycasts or overlap volumes. Install one or the other, never both in the same project.

THE "PUZZLE PIECE" ECOSYSTEM

```mermaid
flowchart TD
    Target["<b>OFA TARGET SYSTEM</b><br/>(Perception, Scoring & Camera Lock-On)"]
    Interaction["<b>OFA INTERACTION SYSTEM</b><br/>(Includes the Target module, adds interactions)"]
    Suite["<b>OFA DIRECTIONAL SPRITE / QUEST / MODULAR BUILDING / SOUND</b><br/>(Standalone domain tools)"]

    Target -->|Same code, shipped inside| Interaction
    Target -.->|Combinable| Suite
    Interaction -.->|Combinable| Suite
```

**Suite Overview & Roadmap**

Release order: OFA Target System first, then OFA Directional Sprite System, OFA Interaction System and OFA Quest System. OFA Modular Building Toolkit and OFA Sound System are not scheduled yet.

| **Plugin** | **Primary Role** | **Availability** | **License** | **Fab Link** | **Versions** | **Dependency** |
| --- | --- | --- | --- | --- | --- | --- |
| [OFA Target System](ofa-target-system/README.md) | Spatial detection, priority scoring, and camera lock-on | Q4 2026 | **Freemium** | | 5.8 | None |
| [OFA Directional Sprite System](ofa-directional-sprite-system/README.md) | 2D sprite characters in 3D worlds that face the camera and switch views (front, side, back) | TBA | Premium | | 5.8 – 5.9 | None |
| OFA Interaction System | Contextual interactions driven by target perception | TBA | **Freemium** | | 5.8 | None (includes the OFA Target System module: do not install both) |
| OFA Quest System | Quests and objectives | TBA | Premium | | 5.8 | None |
| [OFA Modular Building Toolkit](ofa-modular-building-toolkit/README.md) | Editor tool: walls, floors and ceilings along a spline, opened automatically around doors | TBA | Premium | | 5.7 – 5.9 | None |
| OFA Sound System | | TBA | Freemium | | 5.8 | None |
