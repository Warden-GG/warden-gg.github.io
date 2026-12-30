<div class="docs-hero">
  <span class="docs-hero__kicker">WardenGG · Official Docs</span>
  <h1>WardenGG Documentation</h1>
  <p>Shared PC setup, WardenGG Launcher guides, game configurations, and troubleshooting for World of Warcraft, Overwatch 2, and Deadlock.</p>
  <div class="docs-hero__actions">
    <a class="docs-btn docs-btn--primary" href="#/getting-started">PC Setup &amp; Launcher</a>
    <a class="docs-btn docs-btn--ghost" href="#/overwatch-setup">Overwatch 2 First Steps</a>
    <a class="docs-btn docs-btn--ghost" href="#/deadlock-setup">Deadlock First Steps</a>
    <a class="docs-btn docs-btn--ghost" href="#/troubleshooting">Launcher Troubleshooting</a>
  </div>
</div>

<div class="product-directory">
  <section class="product-card product-card--wow">
    <span class="product-card__tag">External · Retail &amp; Classic</span>
    <h2><a href="wow.md">World of Warcraft</a></h2>
    <p>Configure your script folder, manage <code>.wgg</code> and <code>.lua</code> files, launch WGG External through Battle.net, and resolve WoW-specific errors.</p>
    <div class="product-card__links">
      <a href="wow-scripts.md">Scripts &amp; management</a>
      <a href="wow-launch.md">Launching WoW</a>
      <a href="wow-troubleshooting.md">WoW troubleshooting</a>
    </div>
  </section>
  <section class="product-card product-card--ow">
    <span class="product-card__tag">External · Open Beta</span>
    <h2><a href="overwatch.md">Overwatch 2</a></h2>
    <p>Uses the same Windows setup and launcher as WoW (no script files needed). Configure presets, mouse calibration, hero schemes, and combos.</p>
    <div class="product-card__links">
      <a href="overwatch-setup.md">First steps &amp; calibration</a>
      <a href="overwatch-combos.md">Combos &amp; alerts</a>
      <a href="overwatch-settings.md">Settings &amp; profiles</a>
    </div>
  </section>
  <section class="product-card product-card--dl">
    <span class="product-card__tag">External · Full Release</span>
    <h2><a href="deadlock.md">Deadlock</a></h2>
    <p>Uses the same launcher and Windows prerequisites (requires Steam Overlay enabled &amp; DX11 Borderless Window, no script files). Tune Source 2 sensitivity and Auto-Skills.</p>
    <div class="product-card__links">
      <a href="deadlock-setup.md">First steps &amp; calibration</a>
      <a href="deadlock-hero-schemes.md">Hero schemes &amp; orbs</a>
      <a href="deadlock-settings.md">Settings &amp; troubleshooting</a>
    </div>
  </section>
</div>

## Shared Launcher & PC Setup

World of Warcraft, Overwatch 2, and Deadlock use the same **WardenGG Launcher** and share identical Windows prerequisites (Windows 10 Pro 22H2 or Windows 11 Pro 22H2 to 26H2, TPM 2.0 enabled, Defender/AV disabled, Vulnerable Driver Blocklist and HVCI off, Secure Boot off).

- [Getting Started & Preparations](getting-started.md): required Windows settings and launcher installation for both games.
- [Before Redemption](before-redemption.md): hardware checks, `SystemChecker.exe`, and HWID reset policy.
- [Enable TPM 2.0](enable-tpm.md): check `tpm.msc` and enable PTT / fTPM by motherboard brand.
- [Launcher Troubleshooting](troubleshooting.md): launcher-wide fixes for Error 264, Driver Loading Failed, and connection issues.

## Support

If a guide does not resolve your issue, open a ticket in **#support** on Discord. Include the game (`WoW`, `Overwatch 2`, or `Deadlock`), your Windows version, and the exact error or screenshot you are seeing.
