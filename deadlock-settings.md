# Settings, Appearance &amp; Troubleshooting

The **Advanced** sidebar group holds **Settings** and **Appearance**, plus a Deadlock-specific checklist when overlays, menus, or sensitivity do not behave as expected.

## Advanced &gt; Settings

- **Overlay &amp; Streamproof:**
  - **Open Menu On Startup:** opens the WGG menu automatically when Deadlock finishes attaching (`INSERT` toggles it afterward).
  - **Streamproof:** hides the WGG menu and ESP overlay from OBS and screen-capture tools.
  - **Streamproof Game Window (Black in OBS):** additional capture privacy protection for the game window itself.
  - **VSync (DWM / Waitable)** and **FPS Cap (VSync Off)** (`30–360` FPS): tune overlay refresh rate independently of game frame rate.
  - **Steam Overlay Hook:** shows live Steam DX11 hook state (`Compositing via Steam DX11 Present`). Click **Attach Steam Overlay Hook Now** if Steam Overlay was toggled after launch or after resizing monitors.
- **Actions &amp; Configuration Profiles:**
  - **Save Configuration Now** (or top-bar **Save**) writes settings to disk.
  - Switch between `Legit (Base)`, `Semi-Legit (Base)`, `Rage (Base)`, or your own custom named profiles (`Create` / `Load` / `Delete`).
  - Use **Export Config (.json)** and **Import Config (.json)** to back up or share setups in **#dl-configs** on Discord.

![Advanced Settings page with Streamproof controls, Steam Overlay Hook check, and JSON profile tools](assets/deadlock/09-settings.webp)

## Advanced &gt; Appearance

- **Language:** switch immediately between **`English`**, **`Deutsch`**, and **`简体中文`**.
- **Theme Skin &amp; Accent:** choose between `Cobalt Dark`, `Obsidian Slate`, `Arctic Steel`, and `Nocturne Deep`, or pick any RGBA custom accent color (with hex preview). Toggle **Reduced Motion** or **Ambient Background Layers** anytime.
- **Window Dimensions:** set menu **Width (`760–2560`)** and **Height (`520–1440`)** to match 1080p, 1440p, or ultrawide displays immediately.

![Advanced Appearance page showing language selector, 4 skins, RGBA color picker, and window size sliders](assets/deadlock/10-appearance.webp)

---

## Deadlock Troubleshooting Checklist

| Symptom | Cause &amp; First Check |
| --- | --- |
| Overlay / ESP not showing (`Waiting gameoverlayrenderer64.dll`) | Confirm **Enable the Steam Overlay while in-game** is **ON** in both Steam > Settings > In Game and Deadlock > Properties > General. Verify `Shift + Tab` opens Steam Overlay, then click **Attach Steam Overlay Hook Now** in **Advanced > Settings**. |
| Hook fails or says swapchain is not DX11 | WGG Deadlock requires **DirectX 11 (DX11)**. Open Deadlock Video Settings and select **DX11**, and remove `-vulkan` from Steam Launch Options. Restart Deadlock after switching. |
| Menu does not toggle or won't appear | Press **INSERT** (`Menu Button = INSERT`). Confirm Deadlock is in **Borderless Window** and disable conflicting third-party overlays (Discord Overlay, Nvidia Overlay, Xbox Game Bar, RTSS, Medal.tv). |
| Launcher stuck on `Waiting for Deadlock window...` or Error `463` | Make sure **WardenGG Launcher** is running as **Administrator**, press **Launch** in the launcher first (or while Deadlock is opening), wait for the visible Deadlock window in DX11 Borderless Window, and ensure AV/Defender is disabled per [Getting Started](getting-started.md#preparations). |
| Aim overshoots or undershoots | Open **Global > Behaviour > Mouse Sensitivity &amp; Calibration** and make sure **In-Game Sensitivity** matches your actual Deadlock sensitivity with **Derive Counts from Sensitivity** enabled. |
| ESP / Driver disconnect (`Process Lost` or Pipe disconnected) | Open **Global > Driver &amp; Output** and check `deadlock.exe` PID and **Connect WGG_Driver Pipe**. If Windows Defender/HVCI re-enabled after a Windows Update, run `SystemChecker.exe` and the steps in [Launcher Troubleshooting](troubleshooting.md#error-264). |

Still stuck? Open a ticket in **#support** on Discord (or in **CN Hub** on `https://w82435993g232g.cc/`). Include `Deadlock`, your `winver` output, what **Steam Overlay Hook** says, and cropped screenshots without private account details.
