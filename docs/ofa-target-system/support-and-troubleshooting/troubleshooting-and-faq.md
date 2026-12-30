# Troubleshooting & FAQ

**1. Why is my target never detected when I walk up to it?**

* Check the Profile Slot: Ensure a valid `UOFATargetProfile` Data Asset is assigned to `TargetSlot.Profile` on the target's `UOFATargetComponent`. If missing, the component uses `DefaultTargetProfile` (Project Settings > OFA Target System); without one, it prints a red error naming the actor on screen and in the Output Log (development builds, even with debug off) and refuses to activate.
* Check the Target Range: A target is registered only within its `MaxDetectionRange` (times `LockRangeMultiplier` if locking is allowed), measured between the sensor component and the target component. Detection runs every `ScanInterval` seconds (Project Settings > OFA Target System, default `0.05`), so registration can lag by up to that delay.
* Check Local Control: The sensor only works on a locally controlled player. A sensor on an AI-controlled pawn or on a remote player's copy stays dormant.

**2. Why does the Line-Of-Sight trace fail on my target?**

* Enable `bShowSensorTraces` in Project Settings > OFA Target System.
* If the debug line turns red before reaching the target, another mesh (such as a glass window, bush, or trigger volume) is blocking the trace. Either set that obstacle to ignore `Visibility`, change `VisibilityTraceChannel` on the sensor, or set a non-zero `WallDetectionRangeRatio` in your `UOFATargetProfile`.

**3. Why does my 3D Widget not appear when the target is `Targeted`?**

* Ensure the target's profile (or its `ModifiersOverride`) contains a widget modifier, and that this modifier is enabled (`bEnabled`, or not turned off with `SetModifierEnabled`).
* Verify that the widget modifier calls `SetWidgetClass` with a valid class and relays `NotifyTargetStateChanged`, and that the widget shows itself with `Set Visibility` on Self (not a `Visibility` binding): the widget component stays hidden while the widget is `Collapsed` or `Hidden`. See [Page 3.3](../blueprint-and-ui-guide/3.3-3d-widgets-umg-and-sub-mesh-outlines.md#1-implementing-iofatargetwidgetinterface-in-umg).
* A target shows one widget: if the profile holds two widget modifiers, the last one to call `SetWidgetClass` wins.

**4. Why is my target not outlined?**

* Outlines are applied by modifiers, not by the target component. Check that an outline modifier (for example `BP_OFA_OutlineOnState`) is in the profile's `Modifiers` array and that its `bEnabled` is checked.
* If the target uses `bOverrideModifiers`, the profile's modifiers are replaced by `ModifiersOverride` on that instance.

**5. Why can't I release the camera lock?**

* Something called `SetDisableUnlock(true)` without a matching `false` call. Check `CanUnlock()`, or call `ResetDisableUnlock()`.

**6. Why does `SendCurrentTargetToServer` log an error?**

* Enable **Component Replicates** on the sensor component. See [Page 5.2](../multiplayer-and-networking/5.2-blueprint-multiplayer-workflow-and-server-validation.md#option-a-built-in-rpc-sendcurrenttargettoserver).

**7. Why do I see `PROFILING WITH AI LOGGING ON!` in red when running `stat OFATarget`?**

* Unreal Engine's Visual Logger is recording AI data in the background, which adds artificial CPU overhead to your profiling numbers. Go to Edit > Project Settings > Engine > AI System and uncheck Enable Visual Log Recording On Start.
