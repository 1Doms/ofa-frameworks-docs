# 1.1: Core Concepts & How It Works

OFA Target System provides a complete spatial perception and camera lock-on pipeline for Unreal Engine. It allows a locally controlled player to detect nearby actors, evaluate the best candidate in real time using customizable scoring weights, and smoothly lock the camera onto a target.

<video src="images/target-system-demo.mp4" autoplay loop muted playsinline controls width="100%" aria-label="In play: the player walks toward a target, which is detected and highlighted"></video>

#### Two Decoupled Components

The plugin separates perception into two lightweight Scene Components:

1. The Sensor (`UOFATargetSensorComponent`): Attached to your Player Character or Camera, it detects the targets within range for locally controlled player pawns (through `UOFATargetSubsystem`, at a fixed interval), evaluates them, computes priority scores, and drives camera rotation during lock-on.
2. The Target (`UOFATargetComponent`): Attached to enemies, NPCs, interactable props, or specific boss weak spots, it holds a `TargetSlot` referencing a shared `UOFATargetProfile`, manages its own 3D UI Widget, and forwards its lifecycle events to the profile's `Modifiers` (outline, sound, VFX…).

```mermaid
flowchart TD
    Player["<b>PLAYER: UOFATargetSensorComponent</b>"]
    Registry["<b>Active Registry (TargetRegistry)</b><br/>Sensor Tick wakes up automatically!"]
    Check{"<b>2. Geometric Check (CanBeDetected)</b><br/>Range + View Cone (Dot) + Line of Sight<br/>(no line of sight needed within the through-wall range)"}
    Ignored["<b>State: IGNORED</b><br/>Visuals hidden"]
    Detected["<b>State: DETECTED</b><br/>Valid candidate"]
    Targeted["<b>State: TARGETED</b><br/>Primary Focus"]

    Player -->|"1. Target within range (detection pass)"| Registry
    Registry --> Check
    Check -->|"Fails check"| Ignored
    Check -->|"Passes check"| Detected
    Detected -->|"3. Highest Score (BestTarget)<br/>OR Manual Lock-On (LockedTarget)"| Targeted
```

#### The Target State Machine (`EOFATargetState`)

Every `UOFATargetComponent` transitions between three states, set by the sensors that see it. The state is stored once per target, not per sensor: with several sensors (split-screen), the last one to change it wins.

* `Ignored`: The target is closer than its minimum range, beyond its maximum range, outside the required view angle, hidden by a wall (beyond its through-wall range, [`WallDetectionRangeRatio`](designer-guide-no-code/2.1-target-profile-uofatargetprofile.md#1-detection-rules-fofatargetdetectionsettings)), or deactivated.
* `Detected`: The target is physically perceivable (`CanBeDetected` is true), but either another target currently has a higher score or `CanBeAccepted` returned false. With `bTargetOnly` enabled on the sensor, these targets stay `Ignored` instead.
* `Targeted`: The target is the sensor's primary active focus (`CurrentTarget`), either because it won the automatic score evaluation (`BestTarget`) or because the camera is locked onto it (`LockedTarget`).
