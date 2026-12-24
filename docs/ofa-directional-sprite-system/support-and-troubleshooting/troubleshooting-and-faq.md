# Troubleshooting & FAQ

**1. Why do I see nothing?**

* The component needs a Sprite Data, and the Sprite Data needs a Default State, or a call to `SetState`.
* Save the Sprite Data, or right-click it and choose Validate Assets: the messages name the state and the view that cannot be shown.
* Look at the Output Log, category `LogOFADirectionalSprite`: a state or an action that is not in the Sprite Data is named there.

**2. Why does my character float, or sink into the ground?**

* The pivot of the drawings is at the feet, but the component is at the center of the capsule. Set its Location Z to minus the half height of the capsule.
* If your drawings have empty space under the feet, raise the Pivot when you import the sheet. See [2.2](../designer-guide/2.2-import-a-sheet.md#settings).

**3. Why do I see the left side when I should see the right side?**

* Symmetric: change Drawn Side in the View Settings.
* Full Circle: your sheet turns toward the character's left. Import it again with Rows Turn Left.

**4. Why does the weapon change hands when I walk around the character?**

* In Symmetric mode, one side is the mirror of the other. Use Full Circle for this action, with 8 views. See [2.1](../designer-guide/2.1-sprite-data.md#view-settings).

**5. Why does my action not play?**

* `PlayActionByTag` returns false when the Sprite Data does not have the action. The Output Log names it.
* Another action was asked for just after: the last one always takes the place.
* With a StateTree, the state where the character is has no transition for your event (no attack while sitting in `ST_OFA_Humanoid`).

**6. Why does the character flash between two states?**

* Two systems call `SetState` with different states. With a StateTree, let the tree be the only one.
* A speed near the limit between Idle and Walk: use two limits, one to start walking and a lower one to stop, as `ST_OFA_Humanoid` does (10 and 5).

**7. Why does `GetComponentRotation` not face the camera?**

* The component keeps the rotation and the scale you gave it. Only the drawing turns: use `GetPlaneTransform`. What you attach to the sprite follows the drawing.

**8. Does it work in multiplayer?**

* The plugin only shows things: it replicates nothing. Replicate the state in your own code, and call `SetState` on every machine, for example in a RepNotify. Because asking for the state already shown does nothing, calling it again is safe.
* For a player who joins late, call `SetState` without a transition animation: the character is already sitting, it does not sit down again.
* On a dedicated server there is no camera, but the animation and its frame events run: you can apply damage on `Event.Hit` there.

**9. Does it work with split screen?**

* No. The sprite faces one camera, the one of the first local player.

**10. Do I have to use StateTree?**

* No. The sprite works with `SetState` and `PlayActionByTag` from any Blueprint, Behavior Tree or C++ code. The StateTree nodes are in a module of their own.

**11. How many characters can I have?**

* The sprites are cheap. All of them on screen, with a camera that turns around them, they add this to the game thread of each frame: 0.3 ms for 50, 1.4 ms for 200, 2.8 ms for 500 (Ryzen 7 9700X, game run from the editor, Unreal 5.8).
* The characters that carry them cost more. 200 Unreal Characters that walk around take about 15 ms, and their movement is the largest part. For a big crowd, put the sprite on a simple actor that you move yourself.
* `L_OFASpriteCrowd` (`Content/Demo/Maps`) has 50 characters that walk on their own. Measure in your own project with `stat unit` and Unreal Insights.
