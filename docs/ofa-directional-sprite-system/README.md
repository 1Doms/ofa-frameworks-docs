# 1.1: Core Concepts & How It Works

OFA Directional Sprite System puts characters drawn in 2D into a 3D world, as in classic first-person shooters. The sprite always faces the camera, and the drawing changes with the side you look at: front, side, back. You ask for a state (Idle, Walk, Sit) or play an action (Attack, Hurt), and the sprite shows the right drawing from every side.

#### Who Does What

| Piece | Its role | What it does not do |
| --- | --- | --- |
| Sprite Data (`UOFADirectionalSpriteData`) | Holds the drawings of one character, by name: states that loop, actions that play once, one flipbook per direction | No logic: no transitions, no speeds |
| Sprite component (`UOFADirectionalSpriteComponent`) | Shows what it is asked for: chooses the view, mirrors it, runs the animation, sends events | Decides nothing |
| Your game: a Blueprint, a StateTree, an AI | Says which state to show and which action to play | Knows nothing about drawings or views |

```mermaid
flowchart LR
    Game["<b>Your game</b><br/>Blueprint, StateTree, AI"] -->|"SetState, PlayActionByTag"| Sprite["<b>Sprite component</b><br/>view, mirror, clock"]
    Data["<b>Sprite Data</b><br/>flipbooks by tag and by view"] --> Sprite
    Camera["Camera"] -->|"angle"| Sprite
    Sprite -->|"OnStateEntered, OnActionFinished, OnFrameEvent"| Game
```

#### States and Actions

* A state lasts: it loops until you ask for another one (`State.Idle`, `State.Walk`, `State.Dead`). Asking for the state already shown changes nothing.
* An action plays once over the state, then the state comes back (`Action.Attack`, `Action.Hurt`). It is never a state: if the character starts to walk during an attack, the walk is shown when the attack ends.
* The sprite always plays the last action asked for. What may stop what (no attack while hurt) is decided by your game, for example by the transitions of a StateTree.

States and actions are Gameplay Tags. Use any tag you like: the plugin does not impose a list. The demo and this documentation use `State.`, `Action.` and `Event.`.

#### Views

The angle between the owner's forward and the camera chooses the view. View 0 is the front.

* Symmetric: the views go from front to back on one side, and the other side is their mirror. 5 views give 8 directions.
* Full Circle: every direction has its own drawing. For a character that holds a weapon in one hand.

When the camera turns around the character, only the view changes: the animation goes on at the same drawing. See [2.1: Sprite Data](designer-guide/2.1-sprite-data.md).

#### What You Need

* Unreal Engine 5.8 or 5.9, on Windows, with the engine plugins Paper2D, StateTree and GameplayStateTree (enabled with this plugin).
* Drawings: one image per animation, one row per direction, one column per drawing. See [2.2: Import a Sheet](designer-guide/2.2-import-a-sheet.md).

#### Limits

* One camera: the sprite faces the camera of the first local player. Split screen and scene captures are not supported.
* Nothing is replicated: each machine shows the state that your game replicates. See [Multiplayer](support-and-troubleshooting/troubleshooting-and-faq.md).
