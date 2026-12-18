# Dual Front TD – Patch Notes

Welcome to **Dual Front TD**! This is a 100% free indie passion project built for tower defense fans who appreciate deep buildcraft, challenging waves, and zero mobile paywalls. No ads, no microtransactions, and all previous APK builds remain preserved and playable on our GitHub releases page.

- **Latest Android APK (`v0.0.1.068`):** [Dual-Front-TD-direct-v0.0.1.068.apk](apk/Dual-Front-TD-direct-v0.0.1.068.apk)
- **Local ADB Companion Runner:** [`apk/Dual-Front-TD-ADB.exe`](apk/Dual-Front-TD-ADB.exe)

---

### 🚀 What's New in Version 0.0.1.068 (Build #89)

- **Singularity Core 5-Point Star & Continuous Rotation:** Replaced the Core's center cross with a crisp 5-point nova star and switched every Core prism layer to smooth, non-reversing continuous rotation with zero reset seams.
- **Elevated 3D Pillar Bases & Head-Shape Max Pulse:** Raised 3D towers atop tapered obelisk, monolith, and fluted cylinder pillars that rotate naturally with screen orientation while keeping turret tops centered, and moved the pulsing Tier-4 gold aura directly onto each 3D turret head's shape.
- **Dual Barn-Door Teleport Beam VFX:** Towers now squeeze smoothly into and unfold out of the warp beam on open pads without opaque tile doors, paired with a pad-to-pad warp laser that pinches and fizzles out.
- **HUD Shrink Onboarding & Clear Range Labels:** Selecting your first glowing pad now queues `"Double-tap the HUD to shrink"` immediately afterward, and all upgrade cards, aura badges, and menus now display `RANGE` consistently instead of `RNG`.

#### Version 0.0.1.067 (Build #88)

- **Tactical Pacing & Difficulty Rebalance:** Faster combat pacing and rebalanced difficulty durations across Easy (15–25 min, 0–1 Collapse), Medium (25–35 min, 2–3 Singularity Collapses), and Hard (~1h endgame gauntlet, 4–6 Collapses).
- **Centered 3D Turrets, 3D Auras & Cyber-Prism Core:** Centered 3D turrets across all screen rotations, added full 2D-parity animated 3D aura rings, and introduced a vibrant Cyber-Prism Singularity Core.
- **Teleport Previews, Auto-Close & Shutter VFX:** Blank-tile selection now previews dotted twin-pad teleport links, clicking Teleport auto-closes the upgrade squircle, and paired mechanical barn-door shutters animate every warp.
- **Unified Upgrade Badges & Smart High-Scrap Alerts:** Consolidated maxed-tower duplicate indicators into a single badge on upgrade cards and updated high-scrap reminders to trigger above 2x your highest unlocked tower cost with per-wave and cooldown caps.
- **Instant Callsign Sync & Analytics Timing:** Post-round scoreboard callsign saves now update completed runs immediately, and the Run Analytics Dashboard tracks per-round combat time, active play time, and Pause-Menu game speed increases.

#### Version 0.0.1.066 (Build #87)

- **Clean Dialog Priority & Menu Routing:** Enforced single top-level dialog exclusivity and mutually exclusive developer drawers so overlapping popups no longer stack unexpectedly, alongside unified header rows across dialogs.
- **Steadier Mid-Wave Restore & Rendering:** Bounded mid-wave restore capacity and cached enemy blueprint and cryo shatter geometry for smoother late-wave simulation and resume reliability.
- **Layout, Contrast & Control Polish:** Shared UI kit primitives and refined spacing eliminate overflow and clipping across the Pause Menu, Asset Vault, Run Summary, Leaderboard, and Customization previews.

#### Version 0.0.1.065 (Build #86)

- **Lossless Mid-Wave Save & Resume:** Closing or backgrounding mid-wave or during auto-wave now preserves live enemies, remaining spawns, builds, and upgrades without round rollback, resuming safely paused.
- **Persistent Twin-Pad Links & Affinity Badges:** Dashed teleporter links stay visible across deselection and auto-close (and show free twin pads for maxed towers); tower and enemy cards now label affinities as **Offense**, **Defense**, and **Support**.
- **Sleeker Top HUD & Gold Coin Icon:** Slimmed the floating top HUD bar while keeping full tap accessibility, added a crisp circular Gold Coin icon, and spaced compact-HUD tips across Waves 4, 8, and 14.
- **Pause Menu, Music Playlist & 4-Class Preview:** Placed quick Patch Notes access in the Pause header, centered simulation speed labels, cleared temporary dislike highlights when tracks cycle back, and unified the Live-Fire preview to the 4 tower classes.

#### Version 0.0.1.064 (Build #85)

- **Smoother 60/120 FPS Battle Rendering:** Reduced per-frame memory churn in the battlefield canvas renderer for steadier frame pacing during dense late-game waves.
- **Refined Menu & Studio Layouts:** Modularized the pause menu, audio/visual customization hub, asset vault, and generator studio with responsive, cleaner layouts.
- **Reliability & Sync Hardening:** Strengthened leaderboard networking, offline save resilience, and error handling across release variants.
