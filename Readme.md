# Dual Front TD – Patch Notes

Welcome to **Dual Front TD**! This is a 100% free indie passion project built for tower defense fans who appreciate deep buildcraft, challenging waves, and zero mobile paywalls. No ads, no microtransactions, and all previous APK builds remain preserved and playable on our GitHub releases page.

- **Latest Android APK (`v0.0.1.065`):** [Dual-Front-TD-direct-v0.0.1.065.apk](apk/Dual-Front-TD-direct-v0.0.1.065.apk)
- **Local ADB Companion Runner:** [`apk/Dual-Front-TD-ADB.exe`](apk/Dual-Front-TD-ADB.exe)

---

### 🚀 What's New in Version 0.0.1.065 (Build #86)

- **Lossless Mid-Wave Save & Resume:** Closing or backgrounding mid-wave or during auto-wave now preserves live enemies, remaining spawns, builds, and upgrades without round rollback, resuming safely paused.
- **Persistent Twin-Pad Links & Affinity Badges:** Dashed teleporter links stay visible across deselection and auto-close (and show free twin pads for maxed towers); tower and enemy cards now label affinities as **Offense**, **Defense**, and **Support**.
- **Sleeker Top HUD & Gold Coin Icon:** Slimmed the floating top HUD bar while keeping full tap accessibility, added a crisp circular Gold Coin icon, and spaced compact-HUD tips across Waves 4, 8, and 14.
- **Pause Menu, Music Playlist & 4-Class Preview:** Placed quick Patch Notes access in the Pause header, centered simulation speed labels, cleared temporary dislike highlights when tracks cycle back, and unified the Live-Fire preview to the 4 tower classes.

#### Version 0.0.1.064 (Build #85)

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
