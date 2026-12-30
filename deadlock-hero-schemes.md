# Hero Schemes &amp; Auto-Skills

The **Hero schemes** group in the sidebar covers **Aim**, **Target Priority**, **Orb &amp; Trigger**, **Heroes &amp; Skills**, and **Alert**. Every tab supports the top-bar search filter across all 10 production tabs.

## Aim

**Hero schemes > Aim** handles target acquisition, weapon ballistics, and recoil control:

- **Speed, FOV &amp; Range:** configure per-slot activation, base tracking speed, fixed vs dynamic FOV, and engagement distance bounds.
- **Bone Targeting:** 23 bone options including dynamic closest-bone selection so shots adjust cleanly as targets move behind cover.
- **Prediction &amp; Ballistics:** automatic hero weapon projectile velocity and gravity ballistics compensation with optional per-hero manual overrides.
- **Anti-Recoil (RCS):** standalone vertical/horizontal recoil compensation calibrated to your **Global > Behaviour** sensitivity.

![Deadlock Aim menu showing Speed, FOV, bone targeting, prediction ballistics, and anti-recoil](assets/deadlock/01-aim.webp)

## Target Priority

**Hero schemes > Target Priority** decides *who* the aimbot locks when multiple enemies, troopers, or objectives overlap:

- **Base Filters:** select **Target Team**, toggle **Target Heroes** and **Target Lane Troopers**, enable **Hero Priority Over Troopers**, and pick a **Priority Algorithm** (including weighted angle, distance, and health scoring).
- **Target Distance &amp; Health Filters:** exclude dormant entities and enforce minimum/maximum range (`m`) and HP thresholds.
- **Smart Target Rules:** stack conditional rules from **Quick Rule Preset** choices or build custom condition rules to prioritize specific heroes, low-HP finishes, or objectives.

![Target Priority tab with base filters, distance/HP thresholds, and Smart Target Rules](assets/deadlock/02-target-priority.webp)

## Orb &amp; Trigger (Soul Orb Assist)

**Hero schemes > Orb &amp; Trigger** separates laning Soul Orb mechanics from hero target triggerbot:

- **Soul Orb Assist:**
  - **Prioritize Enemy Soul Denies:** secures contested souls against enemy heroes before friendly secures.
  - **Orb Physics VisCheck Gate:** avoids snapping toward orbs occluded behind walls or props.
  - **Auto-Aim Toward Soul Orbs** &amp; **Auto-Click Centered Orbs:** independent **Orb Hotkey**, **Orb FOV (deg)**, **Max Orb Distance (m)**, **Orb Smoothing**, **Trigger Radius (deg)**, **Click Hold (ms)**, and **Shot Cooldown (ms)**.
- **Target Triggerbot (Heroes &amp; Troopers):** automatic fire timing gated by hold/toggle key, hit window, and VisCheck.

![Orb & Trigger tab showing Soul Orb Assist and Target Triggerbot controls](assets/deadlock/03-orb-trigger.webp)

## Heroes &amp; Skills (44 Meta Auto-Skill Profiles)

**Hero schemes > Heroes &amp; Skills** combines per-hero overrides with the **Auto-Skill Execution Engine**:

- **Hero Selector &amp; Global Presets:** apply `Legit`, `Semi-Legit`, or `Rage` presets to a single selected hero (**Apply to Selected Hero**) or across all heroes (**Apply to ALL Heroes**).
- **Per-Hero Combat / Recoil Overrides:** customize weapon speed/recoil behavior independently for any Deadlock hero while keeping global defaults intact.
- **Auto-Skill Execution Engine:** 44 curated top-player meta hero profiles with configurable per-slot keybinds (`Skill Slot 1–4 Keybind`), global cooldown, targeting cone FOV, VisCheck requirement, **Default Execute HP Threshold**, **Emergency Self-Save HP Threshold**, and trigger rules (*Auto Meta Default*, *Manual Only*, *Auto-Execute Low HP*, *Emergency Self-Save*, *Interrupt Channel*, *Combat Buff On Fire*, *Locked Target*).
- **Live Match Ultimate Tracker:** real-time ultimate readiness and cooldown overview per match player.

![Heroes & Skills menu showing Auto-Skill Execution Engine and per-hero configuration](assets/deadlock/04-heroes-skills.webp)

## Alert

**Hero schemes > Alert** displays HUD tactical alert banners during a match:

- **Mid-Boss Respawn &amp; Live Alerts** with configurable **Mid-Boss Warning Lead (s)**.
- **Rejuvenator &amp; Rebirth Holders** tracking.
- **Enemy Ultimate Ready Banner** and live ready count.
- **Close Visible Enemy Threat** distance warning with adjustable **Close Threat Distance (m)**, **HUD Banner Scale**, and **Max Visible Banners**.

![Alert configuration tab showing Mid-Boss, Rejuvenator, Enemy Ultimate, and close threat banners](assets/deadlock/05-alerts.webp)
