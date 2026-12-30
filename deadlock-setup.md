# Deadlock First Steps

Follow these 5 steps before your first match. **WGG Deadlock External** runs from the shared WardenGG Launcher and **does not require any script folders or manual script files** (hero assets sync automatically on launch).

> **First time using WardenGG on this PC?**
>
> Deadlock uses the same Windows requirements and PC preparations as World of Warcraft and Overwatch 2: Windows 10 Pro (22H2) or Windows 11 Pro (22H2–26H2), TPM 2.0 enabled, Defender/AV off, Vulnerable Driver Blocklist off, HVCI off, and Secure Boot off. Run `SystemChecker.exe` or complete [Preparations](getting-started.md#preparations) first if you have not already done so.

---

## Step 1: Configure Video Settings &amp; Enable Steam Overlay

Unlike WoW and Overwatch 2, **WGG Deadlock External composites its menu and ESP through the Steam DX11 Present hook (`gameoverlayrenderer64.dll`)**. Before starting WGG for the first time:

1. **Keep Steam In-Game Overlay enabled:**
   - Open Steam > **Settings > In Game** and enable **Enable the Steam Overlay while in-game**.
   - In your Steam Library, right-click **Deadlock > Properties > General** and confirm **Enable the Steam Overlay while in-game** is turned **ON**.
   - Keep **other** third-party overlays turned **OFF** (Discord Overlay, Nvidia App/GeForce Overlay, Xbox Game Bar, Medal.tv, RivaTuner/RTSS) so they do not conflict with the DX11 hook.
2. **Verify DirectX 11 &amp; Borderless Window inside Deadlock:**
   - Open Deadlock Video Settings and set:
     - **Renderer / Graphics API:** `DirectX 11 (DX11)` *(remove `-vulkan` from Steam Launch Options if present — Vulkan swapchains are not supported)*
     - **Display Mode:** `Borderless Window`
     - **V-Sync:** `OFF` (recommended for smooth overlay frame pacing)
   - Note your **Deadlock in-game Mouse Sensitivity** value so you can match it in Step 4.
   - Test that `Shift + Tab` opens the Steam Overlay cleanly, then **close Deadlock completely**.

---

## Step 2: Launch WGG, Enter Hideout &amp; Open the Menu

1. Right-click **WardenGG Launcher** and choose **Run as Administrator**.
2. Sign in with your WGG account (`w82435993g232g.cc` dashboard credentials; CN users connect directly through Hong Kong routing with no VPN needed).
3. Select **Deadlock** and click **Launch / Inject**.
4. Wait until the launcher displays **"Waiting for Deadlock window..."**, then start **Deadlock** from Steam.
5. Once loaded, enter **Hideout** or **Hero Sandbox** first (waiting in a live Source 2 map ensures all game modules and the Steam overlay initialize cleanly).
6. By default, **Open Menu On Startup** opens the WGG window automatically. Press **INSERT** anytime to show or hide the 10-tab menu.

> The bottom-left sidebar reminder (`Menu Button = INSERT`) shows the active menu toggle key. When the menu is open, input locks cleanly so you can adjust sliders without spinning your camera in-game.

---

## Step 3: Switch UI Language (Optional) &amp; Pick a Starting Preset

1. To switch language right away, open **Advanced > Appearance** in the bottom-left sidebar and choose **`English`**, **`Deutsch`**, or **`简体中文`**. You can also switch skins (`Cobalt Dark`, `Obsidian Slate`, `Arctic Steel`, `Nocturne Deep`), set custom RGBA accent colors, or adjust menu dimensions (`760–2560` × `520–1440`).
2. Click the **Active Profile** dropdown in the top header (or go to **Advanced > Settings > Configuration Profiles** or **Hero schemes > Heroes &amp; Skills**) and select a starting preset:
   - **`Legit (Base)`**: natural tracking, tight FOV, subtle smoothing, safe timings.
   - **`Semi-Legit (Base)`**: faster target lock, responsive flicks, and balanced Soul Orb Assist.
   - **`Rage (Base)`**: wide FOV, aggressive target switching, minimal smoothing, rapid trigger.

![Advanced Appearance page showing English, Deutsch, and Simplified Chinese switcher plus themes and sizing](assets/deadlock/10-appearance.webp)

---

## Step 4: Calibrate Source 2 Mouse Sensitivity

Open **Global > Behaviour** and scroll to **Mouse Sensitivity &amp; Calibration**:

1. Set **In-Game Sensitivity** to the exact sensitivity configured in Deadlock (`0.05` – `20.00`).
2. Leave **Derive Counts from Sensitivity (`2604.52 / sens`)** enabled so Source 2 counts-per-radian scaling updates automatically (you can verify the calculated readout under **Resolved Calibration**).
3. Review **Sensitivity Multiplier**, **Deadzone (deg)**, and **Max Step Delta (counts/tick)** if tuning overshoot or micro-correction speed.
4. Choose a behavior mode (`Tracking`, `Flick`, `Flick2nd`, `Reacquire`, `MagneticTrigger`) and motion algorithm under **Motion Algorithm Parameters** if you want to customize beyond the base preset.

![Global Behaviour tab with Mouse Sensitivity & Calibration and 11 motion algorithms](assets/deadlock/08-behaviour.webp)

---

## Step 5: Verify Steam Overlay Hook, Streamproof &amp; Save

Open **Advanced > Settings** before queueing a live match:

1. Check **Steam Overlay Hook** status: it should report **`Compositing via Steam DX11 Present`** once in-game. If you toggled Steam Overlay late or resized your monitor setup, click **Attach Steam Overlay Hook Now**.
2. Leave **Streamproof** enabled if recording or sharing screen; optionally toggle **Streamproof Game Window (Black in OBS)** for game-window capture privacy, and configure **VSync (DWM / Waitable)** or **FPS Cap (VSync Off)** (`30–360`).
3. Click **Save** in the top header (or **Save Configuration Now** under **Advanced > Settings**). You can create named custom profiles and use **Export Config (.json)** / **Import Config (.json)** to back up or share configs.

![Advanced Settings tab showing Streamproof, Steam Overlay Hook status, and JSON profile management](assets/deadlock/09-settings.webp)

You are ready to play in Sandbox or live matches. Next, explore:

- [Hero schemes &amp; Auto-Skills](deadlock-hero-schemes.md) — Aimbot ballistics, `Orb & Trigger` Soul Orb Assist, `Target Priority`, 44 meta hero auto-skill rules, and tactical alerts.
- [Visuals, Minimap &amp; Behaviour](deadlock-display.md) — Physics VisCheck ESP, Midtown tactical minimap, 11 motion algorithms, and firing policies.
- [Settings, Appearance &amp; Troubleshooting](deadlock-settings.md) — Profile import/export and Deadlock-specific fixes.
