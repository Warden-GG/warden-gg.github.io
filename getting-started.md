# Getting Started

This guide covers shared Windows setup and launching **WardenGG** across **World of Warcraft**, **Overwatch 2**, and **Deadlock**. System requirements and PC preparations (TPM 2.0, Defender/AV, Vulnerable Driver Blocklist, HVCI, and Secure Boot) are identical for all three games up through starting the WardenGG Launcher.

## Requirements

> **TPM 2.0 is required for WoW, Overwatch 2, and Deadlock**
>
> You cannot run WardenGG without TPM 2.0 enabled. Follow [Enable TPM 2.0](enable-tpm.md) to verify your PC and find the BIOS setting for your motherboard brand.

Before you begin, make sure your PC meets all of the following:

- **Windows 10 Pro (22H2)** or **Windows 11 Pro (22H2 to 26H2)**. Windows Home and other editions are not supported.
- **TPM 2.0** enabled in BIOS/UEFI.
- **World of Warcraft** (Retail, Classic MoP, or WoW Forever Beta), **Overwatch 2**, and/or **Deadlock** (via Steam with Steam Overlay enabled &amp; DirectX 11).
- **WardenGG Launcher** downloaded from your User Dashboard.
- Run the launcher as **Administrator**.

## Preparations

Complete every step below **before** launching World of Warcraft, Overwatch 2, or Deadlock with WardenGG. These steps are the same for all three games.

> **Recommended Fast Path:** Download and run [**`SystemChecker.exe`**](https://w82435993g232g.cc/api/downloads/system-checker) as **Administrator** (also available in Discord `#wow-setup` / `#setup-新手必读指南`). It automatically checks and fixes Defender, Vulnerable Driver Blocklist, and HVCI so you only need to uninstall third-party antivirus software and verify **TPM 2.0 ON / Secure Boot OFF** in BIOS.

### Step 1 - Download Defender Control

Download **Sordum Defender Control** from [sordum.org](https://www.sordum.org/9480/defender-control-v2-1/).

### Step 2 - Disable Windows Defender

Open Defender Control and turn off Windows Defender completely.

### Step 3 - Uninstall All Other Antivirus Software

Fully uninstall any third-party antivirus programs, restart your PC, and continue.

### Step 4 - Disable the Vulnerable Driver Blocklist

Run this command in an elevated CMD or PowerShell:

```powershell
reg add HKLM\SYSTEM\CurrentControlSet\Control\CI\Config /v "VulnerableDriverBlocklistEnable" /t REG_DWORD /d 0 /f
```

### Step 5 - Disable Core Isolation / Memory Integrity (HVCI)

Run this command in an elevated CMD or PowerShell:

```powershell
reg add HKLM\SYSTEM\CurrentControlSet\Control\DeviceGuard\Scenarios\HypervisorEnforcedCodeIntegrity /v "Enabled" /t REG_DWORD /d 0 /f
```

### Step 6 - Enable Hyper-V Dependencies (Non-VM Builds Only)

Run [`SystemChecker.exe`](https://w82435993g232g.cc/api/downloads/system-checker) as Administrator (or the Hyper-V script from Discord).

> **Skip this step** if you use **VM Compliant** (including all **CN region** builds — CN uses VM Compliant by default and does not need any Hyper-V script).

### Step 7 - Reboot & Disable Secure Boot

1. Reboot your PC.
2. Enter your UEFI/BIOS settings.
3. Locate and disable **Secure Boot**.

> Disable third-party overlays before launching (Nvidia Overlay, Xbox Game Bar, Discord Overlay, Medal.tv, RTSS). If playing **Deadlock**, keep **Steam In-Game Overlay enabled**.

Once all preparation steps above are complete, continue to installation and launch below.

---

## Install and Launch

> **Playing Overwatch 2 or Deadlock?**
>
> Script folders and `.wgg` / `.lua` script files are for **World of Warcraft only**. Overwatch 2 and Deadlock do not use manual script files. Download the launcher in **Step 2**, skip Steps 1 and 3, and continue directly at **Step 4**.

### Step 1 - Set Your Script Location (World of Warcraft Only)

*Skip this step if you play Overwatch 2 or Deadlock only.*

Go to **User Dashboard > Settings > Script Location**, enter your local script folder path using forward slashes only (for example `C:/Users/Alex/Documents/Scripts`), and click **Save**. Full rules and script toggling instructions are in [Scripts & Management](wow-scripts.md).

### Step 2 - Download the Launcher

Go to **User Dashboard > Downloads** and download:

- **WardenGG Launcher** (required for WoW, Overwatch 2, and Deadlock)
- Your script archive *(World of Warcraft only)*

### Step 3 - Place Script Files (World of Warcraft Only)

*Skip this step if you play Overwatch 2 or Deadlock only.*

- Save the **WardenGG Launcher** anywhere on your PC.
- Extract your WoW scripts into your Step 1 script folder so files starting with an underscore (`_your-script.wgg`) sit directly inside it. See [Scripts & Management](wow-scripts.md) for `_` prefix rules, `.wggBAK` disabling, and `F3` reloads.

### Step 4 - Run the WardenGG Launcher (WoW, Overwatch 2 &amp; Deadlock)

1. Right-click the **WardenGG Launcher** and select **Run as Administrator**.
2. Sign in with your registered WGG account.
3. Select **World of Warcraft**, **Overwatch 2**, or **Deadlock** in the launcher and press **Launch / Inject**.

### Step 5 - Launch Your Game

#### World of Warcraft

1. Wait until the launcher reads **"Waiting for WoW..."**, then start World of Warcraft via Battle.net.
2. The launcher attaches automatically and closes; in-game chat prints `[+] WGG-Core Ready!` and loads your active scripts.
3. Press **F3** after any `/reload` to reload scripts.

Full WoW launch checklist: [Launching WoW](wow-launch.md).

#### Overwatch 2

1. Before launching with WGG the first time, open Overwatch 2, set **V-Sync** to **OFF** and **Display Mode** to **Fullscreen (Windowed)**, save, and **close Overwatch 2 completely**.
2. In the WardenGG Launcher, select **Overwatch 2**, press **Launch**, wait for **"Waiting for Overwatch"**, then start Overwatch 2.
3. Enter **Practice Range**, pick a hero, and press **Home** (`Pos1` on German/ISO keyboards) to open the menu.
4. Pick a top-bar preset (`Legit`, `Semi-Legit`, or `Rage`), open **Advanced > Settings > Mouse & Sensitivity**, keep **Auto-Read from Game** turned **OFF**, click **Read**, then click **Calibrate**.

Illustrated walkthrough with screenshots: [Overwatch 2 First Steps](overwatch-setup.md).

#### Deadlock

1. Before launching with WGG the first time, confirm **Enable the Steam Overlay while in-game** is turned **ON** (Steam > Settings > In Game AND Deadlock Properties > General). Set Deadlock Video Settings to **DirectX 11 (DX11)** (remove `-vulkan` if used), **Display Mode: Borderless Window**, and **V-Sync: OFF**, note your in-game sensitivity, then **close Deadlock completely**.
2. In the WardenGG Launcher, select **Deadlock**, press **Launch**, wait for **"Waiting for Deadlock window..."**, then start Deadlock from Steam.
3. Enter **Hideout** or **Hero Sandbox**, and press **INSERT** (`Menu Button = INSERT`) to open or hide the menu.
4. Pick a preset (`Legit (Base)`, `Semi-Legit (Base)`, or `Rage (Base)`), optionally switch UI language under **Advanced > Appearance** (`English`, `Deutsch`, or `简体中文`), and match **In-Game Sensitivity** under **Global > Behaviour > Mouse Sensitivity &amp; Calibration**.

Illustrated walkthrough with screenshots: [Deadlock First Steps](deadlock-setup.md).

---

## Need Help?

- Launcher-wide errors (Error 264, Driver Loading Failed, server connection): [Launcher Troubleshooting](troubleshooting.md).
- World of Warcraft errors (Error 430, `wow.exe`, rotations, client versions): [WoW Troubleshooting](wow-troubleshooting.md).
- Deadlock errors (Steam Overlay, DX11, sensitivity scaling): [Deadlock Settings &amp; Troubleshooting](deadlock-settings.md#deadlock-troubleshooting-checklist).
- Still stuck? Open a ticket in **#support** on Discord with your game, Windows version, and exact error message.
