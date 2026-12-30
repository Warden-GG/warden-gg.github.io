# Visuals, Minimap &amp; Behaviour

The **Display** and **Global** sidebar groups manage on-screen ESP overlays, the Midtown tactical minimap, motion curves, and driver transport status.

## Display &gt; Visuals

**Display > Visuals** controls physics-aware ESP rendering over Steam DX11 Present:

- **Player &amp; General ESP:** **Master ESP Overlay**, **Physics VisCheck (Blue/Red Boxes)**, **Show Dormant Entities**, **Player Bounding Boxes**, **Use Corner Box Style**, **Entity Skeletons (Players &amp; Troopers)**, **Hero &amp; Player Labels**, **Hero Portraits** (56 hero icons), **Vertical Health Bars**, and **Ability Cooldown Strip**.
- **World Units &amp; Troopers:** toggle **Bosses &amp; Guardians**, **Neutral Camps**, **Soul Orbs**, **Soul &amp; Rune Pickups**, **Lane Troopers**, and **Allied Troopers (Green Boxes)**.
- **Distances &amp; Stroke Geometry:** adjust **Max Player Distance (m)**, **Max World Unit Distance (m)**, box/skeleton stroke thickness, label font size (`px`), and full RGBA palette swatches per entity state (visible, occluded, active target, ally, world unit, boss).

![Deadlock Visuals tab with VisCheck ESP, portraits, skeletons, and color palette](assets/deadlock/06-visuals.webp)

## Display &gt; World (Tactical Minimap)

**Display > World** renders a standalone Midtown tactical minimap overlay:

- **Tactical Minimap Layout:** anchor in any of 4 screen corners (`Top Left`, `Top Right`, `Bottom Left`, `Bottom Right`), **Minimap Size (px)** (`140` – `520`), X/Y screen margins, **Background Opacity**, and **Hero Marker Size (px)**.
- **Minimap Layers &amp; Timers:** **Render Midtown Map Texture**, **Show Hero Minimap Icons**, **Hero Health Rings**, **Neutral Camp Timers**, **Mid-Boss &amp; Rejuv Strip**, **Guardians &amp; Neutral Markers**, and **Match State &amp; Souls Header** (Amber vs Sapphire totals and match clock).

![Deadlock World & Tactical Minimap settings](assets/deadlock/07-world.webp)

## Global &gt; Behaviour

**Global > Behaviour** configures how aim deltas are computed and smoothed after target selection:

- **Behavior Profiles:** 5 built-in behavior slots (`Tracking`, `Flick`, `Flick2nd`, `Reacquire`, `MagneticTrigger`) plus custom profiles.
- **11 Motion Algorithms:** `Linear`, `PID`, `Bezier`, `Piecewise`, `Accel Limited`, `Constant`, `Hybrid PID`, `Shuwu`, `Error response curve`, `Koi proportional`, and `Advanced Human Algorithm`.
- **6 Firing Policies:** `Manual`, `Hold Tracking`, `Tap Hit Window`, `Release Delay`, `Timed Burst`, and `Charge Release`.
- **Mouse Sensitivity &amp; Calibration:** enter **In-Game Sensitivity** to match Deadlock and keep **Derive Counts from Sensitivity (`2604.52 / sens`)** enabled so pitch/yaw movement counts scale accurately across all heroes.

![Global Behaviour tab with sensitivity calibration, 5 behavior presets, and 11 motion algorithms](assets/deadlock/08-behaviour.webp)

## Global &gt; Driver &amp; Output

**Global > Driver &amp; Output** shows the **`WGG_Driver Named-Pipe Transport`** connection and target process status (`deadlock.exe` PID detection). Use **Connect WGG_Driver Pipe** if troubleshooting an interrupted session without closing the game.
