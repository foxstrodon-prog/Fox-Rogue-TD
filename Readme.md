# Dual Front TD – Patch Notes

Welcome to **Dual Front TD**! This is a 100% free indie passion project built for tower defense fans who appreciate deep buildcraft, challenging waves, and zero mobile paywalls. No ads, no microtransactions, and all previous APK builds remain preserved and playable on our GitHub releases page.

- **Latest Android APK (`v0.0.1.064`):** [Dual-Front-TD-direct-v0.0.1.064.apk](apk/Dual-Front-TD-direct-v0.0.1.064.apk)
- **Local ADB Companion Runner:** [`apk/Dual-Front-TD-ADB.exe`](apk/Dual-Front-TD-ADB.exe)

---

### 🚀 What's New in Version 0.0.1.064 (Build #85)

- **Smoother 60/120 FPS Battle Rendering:** Reduced per-frame memory churn in the battlefield canvas renderer for steadier frame pacing during dense late-game waves.
- **Refined Menu & Studio Layouts:** Modularized the pause menu, audio/visual customization hub, asset vault, and generator studio with responsive, cleaner layouts.
- **Reliability & Sync Hardening:** Strengthened leaderboard networking, offline save resilience, and error handling across release variants.

#### Version 0.0.1.063 (Build #84)

- Added an in-app Patch Notes panel inside the pause menu.
- Bundled offline release history so version notes open without internet access.
- Improved pause menu layout with quick access to recent version changes.

#### Version 0.0.1.062 (Build #83)

📊 **Balance & Telemetry Updates**
- **Run Reports:** at the end of every run the game saves a short summary (towers, waves, buffs, game speed, and the maps you skipped before the run) and sends it the next time you're online, so we can balance towers, maps and global buffs. No personal info is included.
- **Pre-Combat Map Re-Roll Tracking:** Maps you re-roll before starting a run are now counted in that run's report, so we can tune how maps are generated.

---

### 📦 Recent Patch History

#### Version 0.0.1.061 (Build #82)

🎯 **Compact HUD Gestures, Upper Tip Slot, Twin Pad Links & Milestone Tips**
- **Compact HUD Stack, Slide & Clock Shortcuts:**
  - Enlarged the HUD clock touch target for reliable single-tap Pause/Settings access, and added double-tap on the clock to shrink the top HUD (double-tap the credits/health row to expand it back).
  - Reorganized the compact HUD with the wave control pill stacked above side-by-side credits and Core HP capsules, and enabled vertical sliding while keeping clear of the teleport edge tabs.
- **Unified Upper Tip Slot & Queued Coaching:**
  - Moved all tactical tips and the surplus credits reminder to the upper quarter of the screen across every rotation and orientation, automatically stepping clear of HUDs, cards, banners, and edge tabs.
  - Tapping any tip—including the surplus credits reminder—dismisses it cleanly, while back-to-back milestone tips queue in order instead of getting dropped.
- **Tier-3 Milestone & Round 4 Tips:**
  - Added dedicated tips when reaching your 1st, 2nd, and 3rd max-level towers (**Heavy** unlocked, gold pulse & synergy links, and **Stellar** unlocked) plus a Round 4 tip introducing the compact HUD double-tap shortcut.
- **Linked Teleport Pad Preview & Core Card Polish:**
  - Selecting a non-max tower on a teleport pad now draws a dashed line and ring to its matching twin pad so you can preview teleport swaps before tapping.
  - Updated **Singularity Core** incoming enemy rows to display across two lines cleanly with scrollable overflow in compact landscape layouts.

---

#### Version 0.0.1.060 (Build #81)

🌀 **Singularity Core Card, Adaptive Wave HUD, Tower Info Cards & Early-Game Coach Marks**
- **Singularity Core Card & Open Portal Visuals:**
  - Restyled the lane-end **Singularity Core** in both 2D and 3D modes as an open crimson prism portal with inward-flowing approach chevrons.
  - Tap the Singularity Core to inspect live Core HP, upcoming wave enemies with shape weaknesses, the `x1.2` / `x0.5` shape multiplier rule, and rotating tactical tips without blocking adjacent tower or pad taps.
- **Maxed Tower Info Card & Larger Upgrade Squircles:**
  - Selecting any Tier-3, Final Form, or **Synergy Conduit** tower displays a compact inspection card showing class, shape, and element strengths, weaknesses, active aura counts, and a direct button to open the **Synergies Menu**.
  - Enlarged build and upgrade squircles for easier tapping and moved **Target Priority** and **Sell** controls into a cleaner vertical action column.
- **Single Adaptive Wave Button & Compact Top HUD:**
  - Unified the Wave Launch and `AUTO` controls into a single adaptive wave pill, and added a compact HUD collapse/expand toggle (`-` / `+`) that trims the top bar down to wave state, pause gear, and Synergy Conduit status.
  - Opening the **Synergies Menu** now pauses the battlefield cleanly and remains accessible even while the top HUD is collapsed.
- **Smart Early-Game Coach Marks:**
  - Added context-aware, non-intrusive tips highlighting a clear pair of teleport pads before Wave 1, pointing to the edge teleport tabs after placing your first tower, reminding you to warp idle towers across fronts, and explaining Heavy/Stellar unlock milestones at 6 and 8 towers.
- **Visual Clarity & Bug Fixes:**
  - Updated user-visible capstone terminology to **Synergy Conduit** and **Synergies Menu**, slowed synergy link pulse dots for clearer readability, and fixed floating damage text lingering when paused or between waves.
