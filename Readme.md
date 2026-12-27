# Dual Front TD – Patch Notes

Welcome to **Dual Front TD**! This is a 100% free indie passion project built for tower defense fans who appreciate deep buildcraft, challenging waves, and zero mobile paywalls. No ads, no microtransactions, and all previous APK builds remain preserved and playable on our GitHub releases page.

- **Latest Android APK (`v0.0.1.071`):** [Dual-Front-TD-direct-v0.0.1.071.apk](apk/Dual-Front-TD-direct-v0.0.1.071.apk)
- **Local ADB Companion Runner:** [`apk/Dual-Front-TD-ADB.exe`](apk/Dual-Front-TD-ADB.exe)

---

### What's New in Version 0.0.1.071 (Build #92)

- **Reduced Effects Switch:** Added a Comfort section in the Pause Menu's Volume Mixer with a `Reduced Effects` switch that turns off screen shake and softens full-screen flashes during heavy impacts and singularity collapses.
- **Haptic Feedback:** Added a `Haptic Feedback` switch in the Volume Mixer with tactile pulses for placing towers, upgrading towers, and core-damage alerts, following your device's touch feedback setting.
- **Improved Leaderboard Security:** Improved leaderboard security.

#### Version 0.0.1.070 (Build #91)

- **Background Sync Upgrade Resilience:** Added seamless compatibility handling for pending leaderboard and run-summary background jobs across app upgrades so offline queues finish cleanly without interruption.
- **Companion Launcher & Packaging Cleanup:** Corrected the Windows companion launcher target package identifier, unified the Android app theme and project naming, and aligned environment leaderboard defaults with backend rules.
- **Updated Security & Maintainer Guides:** Refreshed `SECURITY.md`, `CODE_OF_CONDUCT.md`, Firebase setup notes, contributor commands, and `README.md` with accurate Dual Front TD workflows and private reporting links.

#### Version 0.0.1.069 (Build #90)

- **Calming Lane Flow, Static Battery Bolt & Seamless `BEGIN` Glow:** Slowed ambient lane flow dots to a relaxed pace, replaced battery charging animation loops with a compact static lightning bolt beside the percentage, and smoothed the `BEGIN` button into a subtle, seamless breathing glow.
- **First-`BEGIN` Auto-Compact HUD & Resize Tip:** Pressing `BEGIN` for the first time automatically compacts the top HUD and shows `"Double-tap the HUD to change its size"` so combat starts cleanly without early pre-wave popups.
- **Centered Pause Menu & Crisp Narrow-Phone Header:** Centered the Pause Menu safely within viewport bounds with internal scrolling on compact mobile screens and kept `"GAME PAUSED"` crisp on a single line across narrow phones and tablets.
- **Arcade Callsign Prompt & Auto-Lock:** Ending a scored run to generate a new map now saves the score immediately and prompts for a pass-and-play callsign, automatically locking in your typed name or active default if you close the menu or exit the app.

#### Version 0.0.1.068 (Build #89)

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
