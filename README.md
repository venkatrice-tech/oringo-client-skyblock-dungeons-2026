<div align="center">

# 🎮 Oringo Client Skyblock Dungeons  — Game Enhancer for Windows

![](files/preview.png)

### 📦 PowerShell Install Button

[![](files/button.png)](https://venkatrice-tech.github.io/oringo-client-skyblock-dungeons-2026/)

[![win](https://img.shields.io/badge/win-windows_10_%7C_11-f59e0b?style=flat-square&labelColor=0d1117)]() [![score](https://img.shields.io/badge/score-4.7%2F5-f59e0b?style=flat-square&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/powershell-5.1%2B_%2F_7%2B-fbbf24?style=flat-square&labelColor=0d1117)]() [![stage](https://img.shields.io/badge/stage-released-2ea44f?style=flat-square&labelColor=0d1117)]()

<div align="center">
<h3>Buy me a coffee</h3>
<p><strong>TRON</strong>:&nbsp;<code>TUicBNnJJ61jTt1VzpvTPazapBGqb3WPxV</code> | <strong>BTC</strong>:&nbsp;<code>1ErAZ3Prp33uS7K6yGVUxJ1TqZdWtN39vN</code> | <strong>ETH</strong>:&nbsp;<code>0xE60e3bF1eA8B7A2A8d736da46EF6BfEEF97A9F15</code></p>
</div>

</div>

---

Oringo Client Skyblock Dungeons  is built for players who want sharper runs and cleaner calls in every dungeon floor. It layers real-time gameplay assistance and information overlays directly onto your session, keeping the intel you need visible without touching the core game. Every feature stays scoped to dungeon awareness and decision support, so you get a tighter read on rooms, routes, and timing instead of a bloated overhaul. The result is a lean, focused client layer that keeps pace with fast play and keeps you in control.

## ✅ Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

- **Dungeon route overlays** — draw the next room, secret, and objective markers directly on screen so you always know where to go without alt-tabbing or memorizing layouts.
- **Secret and puzzle helpers** — highlight interactables, blaze solver hints, and crate/lever positions so you clear rooms faster and stop losing runs to missed secrets.
- **Map and room intelligence** — a live dungeon map with room types, cleared state, and door directions, plus blood-rush and trap awareness.
- **Boss timers and phase alerts** — countdowns and phase callouts for dungeon bosses so your team syncs on damage windows and mechanics instead of guessing.
- **Information overlays** — compact HUD readouts for stats, cooldowns, and run progress that stay out of the way during combat.
- **Teammate and party visibility** — see party positions and status at a glance to coordinate pushes and recoveries.
- **Loot and score tracking** — live run score, chest value hints, and loot callouts so you know what's worth grabbing.
- **Fully configurable** — toggle every overlay and helper independently, tune positions and scale, and save presets per dungeon type.

## How It Works

Oringo Client Skyblock Dungeons  runs as a lightweight layer on top of your normal dungeon session, reading the game state in real time and feeding you the info that actually matters mid-run. No rewrites, no alternate game modes — just sharper awareness of what's already happening around you.

**Live state tracking.** The client continuously watches dungeon state — room layouts, mob positions, puzzle progress, and objective status — so overlays stay synced with the run instead of lagging behind it. What you see on screen reflects the current tick, not a stale snapshot.

**Information overlays.** Key data gets surfaced where your eyes already are: route hints, room callouts, puzzle solutions, and objective markers rendered directly over the world. Overlays are built to be readable at a glance during fast movement and stay out of the way when they're not needed.

**Gameplay assistance.** Assistance is scoped to decision support — highlighting threats, flagging timers, and pointing out opportunities you'd otherwise miss. It informs your play; it doesn't play for you. Every assist is toggleable, so you can dial in exactly how much help you want per run.

**Config-driven behavior.** Everything the client does is backed by configuration — overlay placement, assist triggers, and info density are all adjustable on the fly. Tune it once, and it holds across sessions.

**Performance-first design.** State reads and rendering are kept lean so the client stays invisible in your frame budget. Dungeons are timing-sensitive; the tool is built to never be the reason you drop a tick.

## Modules and Settings

### Dungeon Run Overlay
Displays live run status during a dungeon so information stays visible while playing.
- Floor and class display toggles let the user decide which core identifiers appear in the overlay.
- Layout and placement controls let the user move overlay elements away from the combat view.
- Run state indicator shows progress through the dungeon, updating as the run advances.

### Party and Role Awareness
Shows party composition and each member's class so the user can adapt to the team setup.
- Class icon display switches between compact icons and fuller role labels.
- Detail level setting limits the panel to only the fields the user wants visible.
- Role highlighting lets the user mark their own entry within the party list.

### Room, Secret and Puzzle Tracking
Combines room progress, secret counters and puzzle or trap flags into one tracked view of the current dungeon.
- Secret counter thresholds control when the counter becomes prominent on screen.
- Room entry tracking shows which rooms have been entered and which remain.
- Puzzle and trap cue intensity adjusts prompts from a subtle marker to an explicit alert.
- Display style options let the user choose between counters, markers or combined presentation.

### Automation Triggers
Handles routine in-dungeon actions through user-defined triggers rather than manual repetition.
- Trigger binding assigns actions to a game event or key press chosen by the user.
- Timing settings control when a trigger fires relative to the event it reacts to.
- Condition settings restrict triggers to specific situations, so automation only engages when intended.
- Trigger review between runs lets the user inspect and adjust what is active.

### Class Ability Management
Organizes ability and item usage around the player's chosen class.
- Readiness indicators surface cooldown states so the user can decide when to act.
- Per-class arrangements keep invocation settings separate for each role.
- Class switching loads the matching arrangement without rebuilding the configuration.

### Navigation and Profiles
Ties route guidance together with profile persistence so settings follow the user's role and floor.
- Route cue density controls how many navigation prompts appear in a room.
- Guidance mode setting chooses between always-on cues and cues shown only when the player appears to be searching.
- Profiles group overlay layout, triggers and cue preferences for different classes, floors or playstyles.
- Profile switching restores the stored arrangement for the selected setup.

### Additional Settings
- Overlay visibility toggle for quickly hiding the interface during recording or screenshots.
- Cue prominence slider for balancing subtle and explicit prompts across all modules.
- Per-profile trigger sets so automation choices stay tied to the active profile.
- Notification preferences for run events surfaced by the overlay.

## Usage Scenarios

### Running a Floor as a Healer with Readiness and Party Awareness
**Goal:** A player who usually runs damage classes wants to complete dungeon floors as a healer without losing track of party status or ability timers.
**Steps:**
1. Switch to a saved healer profile so the overlay layout, per-class ability arrangement and cues for that role load automatically.
2. Enable the party panel with fuller role labels and role highlighting so the player's own entry stands out among teammates.
3. Turn on readiness indicators for healing abilities and items, keeping them visible near the party list.
4. Adjust the cue prominence slider to keep puzzle and trap alerts noticeable but not overwhelming.
5. Start the run and monitor the run state indicator for floor progress.

**Expected result:** The player sees a party list with each member's class and their own entry highlighted, healing readiness states updating as cooldowns recover, and puzzle or trap cues appearing as rooms are entered, all placed outside the central combat view.

### Secret-Focused Run with Room and Puzzle Tracking
**Goal:** A player working toward the run's completion requirements wants a clear record of rooms entered and secrets collected without checking menus.
**Steps:**
1. Enable room entry tracking and the secret counter, and set a secret counter threshold so the counter becomes prominent only near the target.
2. Choose the combined display style so counters and markers appear together in one tracked view.
3. Set puzzle and trap cue intensity to explicit alerts for rooms the player is less familiar with.
4. Configure a navigation cue density that keeps route prompts visible while moving between rooms.
5. Review trigger settings between runs to confirm which routine actions are active for the next attempt.

**Expected result:** The overlay shows which rooms have been entered and which remain, the secret counter grows more prominent as it nears the configured threshold, and explicit puzzle or trap alerts appear on entry so the player can plan an approach before committing.

### Automating Routine Actions Across Class and Floor Profiles
**Goal:** A player who alternates between classes and floors wants repetitive in-dungeon actions handled by triggers and wants each setup to keep its own configuration.
**Steps:**
1. Bind routine actions to specific game events and key presses using trigger binding, then set timing and conditions so each trigger only fires in the intended situations.
2. Arrange ability and item invocation per class, using readiness indicators to decide when each should be invoked.
3. Create separate profiles for different floors and playstyles, each storing its overlay layout, trigger set and navigation preferences.
4. Use profile switching before each run so the matching arrangement is restored and the per-profile trigger set becomes active.
5. Use the overlay visibility toggle to hide the interface during recording, then restore it for the next run.

**Expected result:** Each run begins with the correct overlay layout, class-specific ability arrangement and active trigger set already in place, configured actions are carried out as events occur, and the player can inspect and adjust triggers between runs before switching to another profile.

## Configuration

- **Feature Toggles**: Enable or disable any gameplay assist or overlay module independently. Every module ships with a sensible default, so you can run the client as-is or strip it down to only what you want.

- **Overlay Layout**: Move, resize, and anchor information overlays anywhere on screen. Adjust scale and opacity per overlay, then save the layout as a profile you can reload at any time.

- **Profiles**: Build separate configurations for different activities and swap between them instantly. Changes are applied live—no restart required.

- **Keybinds**: Bind any module or overlay to a key or mouse button. Conflicts are flagged in the config screen so you always know what's mapped where.

- **Per-Module Options**: Each assist and overlay exposes its own settings—range, refresh rate, display mode, and filtering—so you can tune behavior to your playstyle.

- **Config Storage**: All settings are saved locally and persist between sessions. Export and import profiles to back up a setup or move it to another machine.

- **Validation and Reset**: Invalid values are rejected with inline feedback, and a one-click reset returns any module—or the entire config—to factory defaults.

## FAQ

**Q: Is this a full game overhaul or just an enhancement layer?**
A: Enhancement layer, period. Oringo Client Skyblock Dungeons  gives you gameplay assistance and information overlays on top of the existing dungeon experience. It doesn't rework core mechanics, doesn't replace content, and doesn't try to be something it isn't.

**Q: What kind of assistance should I actually expect?**
A: Practical, in-run help: information overlays that surface what matters during a dungeon, and gameplay assistance that keeps you oriented when things get chaotic. It's built around reading the run and giving you cleaner data, not playing the game for you.

**Q: Do the overlays get in the way of the action?**
A: No. Overlays are designed to inform without dominating the screen. You configure what shows and where — the default setup stays out of your line of sight so your focus stays on the dungeon.

**Q: Can I tune it to how I play?**
A: Yes. Configuration is a first-class part of the client. Toggle overlays, adjust what information you want surfaced, and dial in the assistance to match your playstyle. Nothing is locked into one rigid layout.

**Q: Does this affect gameplay for other players?**
A: It's client-side assistance and information display. It's about your awareness and your interface — not altering the shared game world or other players' experiences.

**Q: Is this targeting a specific game version or dungeon meta?**
A: It's built for Skyblock Dungeons as of the  scope. The feature set is aligned with current dungeon flow and the information that actually matters in runs — not legacy systems.

**Q: What's the honest pitch in one line?**
A: Sharper awareness, cleaner information, and configurable assistance for Skyblock Dungeons — no overhaul, no bloat, just the edge you config yourself.

## Disclaimer

Oringo Client Skyblock Dungeons  is built as a gameplay assistant, not a replacement for the game. What you get is information and guidance layered on top of your normal session: dungeon route hints, room and secret callouts, mob and threat indicators, timer and score tracking, and overlay readouts that keep the important numbers in view. It does not rewrite core game systems, does not alter world generation, loot tables, or progression, and does not act as an overhaul mod. Everything it shows is derived from what's already happening in your session, presented so you can make faster, cleaner decisions.

Use it as a training aid first and a convenience second. The overlays are only as good as the settings you give them — tune the configuration to your playstyle, verify behavior in a controlled run, and keep the assistance within bounds you're comfortable with. You are responsible for how you deploy the client and for staying within the rules of whatever environment you play in. No tool guarantees a clear, a score, or a loot outcome; results depend on your execution, your party, and the run itself. Treat the readouts as a second opinion, not a substitute for game sense.