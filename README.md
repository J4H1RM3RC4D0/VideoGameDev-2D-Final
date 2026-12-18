# Ashes of Fairglen

*The last knight of a burned town. One candle left to light.*

Ashes of Fairglen is a top-down 2D action-adventure game set in a dark medieval fantasy world. Built in Unity 6 (URP 2D) as the final project for the Video Game Development course.

[![Ashes of Fairglen gameplay video](images/oswin-drain.jpg)](images/Recording%202026-12-17%20101837.mp4)

[Watch the full gameplay video](images/Recording%202026-12-17%20101837.mp4) (4:07). It covers a full run from the menu through Act I and the Gravewarden, then Act II, the ambush and Brother Oswin, and ends with the Azure Flame being lit and the epilogue. The chapters are listed in [section 2](#gameplay-video).

For more detail, [Game Design](GameDesign.md) covers the story, characters, relics, enemies and free assets, and [Systems Reference](Systems.md) explains how each level, character and system is built, script by script.

## Table of contents
1. [About the game](#1-about-the-game)
2. [Screenshots and video](#2-screenshots-and-video)
3. [Story](#3-story)
4. [How to play](#4-how-to-play)
5. [Getting started (running the project)](#5-getting-started-running-the-project)
6. [Gameplay systems](#6-gameplay-systems)
7. [Enemies and bosses](#7-enemies-and-bosses)
8. [Technical overview](#8-technical-overview)
9. [Performance](#9-performance)
10. [Project structure](#10-project-structure)
11. [Editor tools](#11-editor-tools)
12. [Scope changes](#12-scope-changes)
13. [Known limitations and future work](#13-known-limitations-and-future-work)
14. [Credits and licenses](#14-credits-and-licenses)

## 1. About the game

Sir Aldric Vane comes home after ten years at war and finds his town, Fairglen, overrun by monsters. Someone has put out the chapel's sacred Vigil Candle, which kept the demon realm of the Underdark sealed away. To cleanse the town, Aldric has to recover the Vigil Candle and the Ember Lantern, defeat the corrupted priest who betrayed Fairglen, and relight the Azure Flame, the cold blue fire that holds back the dark.

| | |
|---|---|
| Genre | Top-down 2D action-adventure |
| Engine | Unity 6 (6000.5.10f1), Universal Render Pipeline 2D with 2D lights |
| Platform | Windows (`.exe` build). The editor project targets Windows/Mac/Linux. |
| Art style | 16x16 pixel art, 16 pixels per unit, 320x180 pixel-perfect camera |
| Input | Keyboard and mouse, or gamepad (Unity Input System) |
| Length | 2 acts and 2 boss fights, then an epilogue and credits |
| Scenes | `MainMenu` → `Act1_RuinedTown` → `Act2_DrownedCatacombs` → `Ending` |

### Features
- Two hand-built levels: the burned town of Fairglen at dusk, and the flooded catacombs under its chapel.
- 8-direction movement, a dodge roll with invulnerability frames, and buffered sword combos with knockback, hit-stop and screen shake.
- Two boss fights with telegraphed attacks and a second phase below 50% health. The Gravewarden slams the ground, charges (and gets dazed if it hits a wall), and raises zombies. Brother Oswin throws soul bolts you can hit back at him, blinks around the room, fires a nova ring, and heals himself with *Drain the Pyre* unless you interrupt him.
- Six enemy types run on one configurable AI with wander, chase, windup, lunge, recover and stunned states. The Bog Ooze splits in two when it dies.
- Oswin never speaks. You learn his story from the torn journal pages he left behind.
- URP 2D lights, flickering fire, bloom and vignette, drifting embers and dust, and a dissolve shader when enemies die.
- A main menu, options, controls and credits screens, a pause menu, checkpoints, a JSON save with Continue, and an epilogue.
- Object pooling, async scene loading, sprite atlases, and an in-game performance overlay on F3.

## 2. Screenshots and video

### Gameplay video

<video src="images/Recording%202026-12-17%20101837.mp4" controls width="100%" poster="images/oswin-drain.jpg">
  Your viewer can't play embedded video. <a href="images/Recording%202026-12-17%20101837.mp4">Download the gameplay video (MP4)</a>.
</video>

[Open the video file](images/Recording%202026-12-17%20101837.mp4) (`images/Recording 2026-12-17 101837.mp4`: 4 min 7 s, 1918×920, 30 fps, H.264 with AAC audio, 234 MB). We recorded it on 17 December 2026 in the Unity editor's Game view, with the F3 overlay on at the start.

Approximate timestamps:

| Time | Section |
|---|---|
| 0:00 | Options menu: the volume sliders, Fullscreen, VSync and the Show FPS toggle, with the F3 overlay visible |
| 0:20 | Main menu, then New Game |
| 0:40 | Act I, the South Gate: the Old Signpost explains moving and dodge rolling |
| 0:50 | The streets: the Weathered Sign and the first skeletons and zombies |
| 1:00 | The chapel square: reading Oswin's journal page |
| 1:20 | The Gravewarden: *"Those are the town guards... all of them, stitched together into one. I'm sorry, my friends. Let me give you rest."* Then the slam circles and its defeat |
| 1:40 | Act II, the Landing and the Flooded Hall: *"The Drowned Catacombs..."* |
| 2:00 | The Candle Crypt: taking the Vigil Candle and surviving the two-wave ambush, which ends with *"That's the last of them. The way to the Keepers' Tombs is open."* |
| 2:30 | The Keepers' Tombs: the second journal page and the Ember Lantern |
| 2:50 | Brother Oswin: *"Brother Oswin... it's me. It's Aldric. Step away from the Pyre. Please."* Soul bolts, reflected bolts and blinks |
| 3:10 | Phase two and Drain the Pyre: *"That red fire... that's Malgreth's."* and *"He's drinking the Pyre's fire! I have to stop him, now!"* |
| 3:40 | The cold Pyre: Aldric relights the Azure Flame with the Vigil Candle |
| 4:00 | Epilogue and credits |

> GitHub rejects files over 100 MB, so this 234 MB recording can't be pushed as it is. To put the README on GitHub, compress the video below 100 MB or upload it to YouTube as Unlisted, and change the video links in this README to point there.

### Screenshots

| | |
|---|---|
| ![Main menu](images/main-menu.jpg) | ![Act I town](images/act1-town.jpg) |
| The main menu, with New Game, Options, Controls, Credits and Quit under an animated Azure Flame. | The chapel square in Act I at dusk. Oswin's journal page glows by the chapel doors, embers drift past, and a vignette darkens the edges. |
| ![The Gravewarden](images/gravewarden.jpg) | ![Oswin draining the Pyre](images/oswin-drain.jpg) |
| The Gravewarden's red slam circle around Aldric, with the boss health bar above and the ring of green grave-fire sealing the square. | Brother Oswin draining the Pyre, drinking the blue fire to heal. Two hits break the spell. |
| ![The cold Pyre](images/pyre-dark.jpg) | ![Azure burst](images/azure-burst.jpg) |
| Oswin has fallen and the Pyre is cold. The prompt to light the Azure Flame with the Vigil Candle appears. | Blue particles burst out as the Azure Flame catches. |
| ![The Azure Flame relit](images/azure-relit.jpg) | ![Ending](images/ending.jpg) |
| The Flame burns again, and Aldric's light turns blue as he speaks his final line. | The epilogue screen, before the credits roll. |

### Performance captures

| | |
|---|---|
| ![Unity Profiler](images/profiler.jpg) | ![F3 overlay](images/perf-overlay.jpg) |
| The Unity Profiler (CPU Usage) recording Act I in the editor, with the F3 overlay running in the game. | A close-up of the F3 overlay: FPS, frame times, pool stats, the last load time and memory. |
| ![Build after Continue](images/build-continue.jpg) | ![Build during the Oswin fight](images/build-oswin-fps.jpg) |
| The Windows build after pressing Continue. Act II loaded at the boss checkpoint in 0.17 s. | The Windows build during the Oswin fight, holding 60 FPS with a worst frame of 16.7 ms and 138 MB of total memory. |

### Act I walkthrough (development screenshots, 7 December 2026)

| | |
|---|---|
| ![Old Signpost tutorial](images/Screenshot%202026-12-07%20122932.png) | ![Weathered Sign tutorial](images/Screenshot%202026-12-07%20122943.png) |
| The Old Signpost at the South Gate is the first tutorial sign. It covers moving (Arrow Keys / WASD, left stick) and dodge rolling (Space, A / Cross). | The Weathered Sign reads *"The dead walk the road ahead."* It teaches the sword swing (Left Click / Enter, X / Square), and skeletons wait further up the road. |
| ![Sword swing](images/Screenshot%202026-12-07%20123121.png) | ![Town crossroads](images/Screenshot%202026-12-07%20123406.png) |
| Aldric swinging Oathkeeper at a skeleton on the east-west street. | Skeletons patrolling the crossroads, with the 5-heart health HUD in the corner. |
| ![Journal prompt](images/Screenshot%202026-12-07%20123233.png) | ![Oswin's journal, early draft](images/Screenshot%202026-12-07%20123300.png) |
| In the chapel square, a prompt to read the glowing torn page. | An early draft of Brother Oswin's journal. It still sends Aldric to the Pale Pyre *"atop Greyspire Mountain"* and the Ember Lantern *"lost in the Ashwood"*, which was the story before the acts were merged (see [Scope changes](#12-scope-changes)). In the final text, shown in the video, both are in the catacombs. |

### Building the levels (Unity editor)

| | |
|---|---|
| ![Act I layout in the Scene view](images/Screenshot%202026-12-07%20122854.png) | ![Act II layout in the Scene view](images/Screenshot%202026-12-17%20090434.png) |
| Act I from above in the Scene view: the whole town of Fairglen as the town builder generates it. The road from the south gate runs north to the east-west street and the chapel square, past burned houses and fire lights, with a ring of trees around the edge. | Act II from above in the Scene view (17 December 2026). The Drowned Catacombs are a chain of rooms running north: the Landing, the Flooded Hall, the Candle Crypt, the Keepers' Tombs, and the Shrine of the Pale Pyre at the top. |
| ![Player test room](images/Screenshot%202026-12-07%20121059.png) | |
| An early player test scene (`Main Camera`, `Test Room`, `SirAldric`) made with Set Up Player Test Scene, with the Tile Palette open for painting walls. | |

The `.jpg` screenshots come from the Unity editor's Game view (Play Maximized) or the Windows build. The `Screenshot …png` files are development captures from the Unity editor. [`images/README.md`](images/README.md) explains how to retake them.

## 3. Story

### Setting
The Kingdom of Varrowen is a cold northern realm of pine forests, stone villages and old churches. For centuries the Order of the Vigil has kept sacred candles burning in every town, and their light keeps the Underdark sealed away. Demons, undead and twisted things wait in the Underdark, a realm beneath the world. Fairglen, a small lakeside town at the edge of the Ashwood Forest, holds the oldest Vigil Candle in the kingdom.

### Characters
| Character | Role |
|---|---|
| Sir Aldric Vane, *the Knight* | The player character and the only one who speaks. He is a war-worn knight coming home with his father's sword, Oathkeeper. |
| Brother Oswin, *the Hollow Priest* | Once the head Keeper of Fairglen's chapel and Aldric's mentor when he was a boy. A demon's whispers corrupted him, and he snuffed out the Vigil Candle himself. He never speaks; his journal pages tell the story of his fall. He is the final boss of this version. |
| Malgreth, the Ash Sovereign | The ancient demon who corrupted Oswin. He wants Fairglen as a foothold for invading Varrowen. Planned for the sequel act. |
| The Lantern Wisp | A friendly spirit of the old candle's light. In the design, it follows Aldric and lights dark areas. |
| Old Tamsin | Fairglen's dwarf blacksmith. In the design, her forge is the upgrade station. |

### The relics
- The Vigil Candle is the chapel's sacred candle. The monsters carried it off and chained it deep in the Drowned Catacombs.
- The first Keepers left the Ember Lantern in their tombs. The old rite says the Vigil Candle has to be carried inside it.
- The Azure Flame is a cold blue fire said to come from the first star that fell on Varrowen. It burns on the Pale Pyre in the deepest crypt, and the chapel was built directly above it. If it ever dies, only the Vigil Candle, carried in the Ember Lantern, can light it again.

### Act I: The Ruined Town (tutorial)
Aldric rides into Fairglen at dusk. The gate is smashed, the houses are burned, and zombies, imps and skeletons fill the streets. Tutorial signs teach movement, dodging and the sword. In the chapel square he reads Oswin's first journal page, a confession that explains the whole plot. Then the Gravewarden, a giant zombie made from the town's fallen guards, claws its way out of the ground. Once it's beaten, glowing stairs appear leading down into the catacombs.

> *"Oswin... what have you done? The candle is down in the catacombs, and the only fire that can light it burns beneath them. If Oswin means to put it out, I have to reach the Pyre first."*

### Act II: The Drowned Catacombs
Aldric goes down through the flooded crypts, deeper with each room:
1. The Flooded Hall has knee-deep water that slows him down, along with skeletons and Bog Oozes.
2. In the Candle Crypt, taking the Vigil Candle slams the door shut and starts a two-wave ambush.
3. The Keepers' Tombs hold Oswin's second journal page and the cold Ember Lantern on the first Keeper's tomb. Taking the lantern opens the sealed shrine door.
4. In the Shrine of the Pale Pyre, Brother Oswin waits by the Azure Flame. When he falls, the Pyre he drained goes dark with him.

### The ending
Aldric walks up to the cold Pyre with both relics and presses E. Blue fire bursts from the stone, the shrine's light comes back, and his own light turns blue:

> *"The Azure Flame burns again. Cold and blue and alive... Fairglen's light is coming home."*

In the epilogue, the Flame's light reaches the chapel above and the dark draws back from Fairglen. Somewhere beyond the ruins, though, the Ash Sovereign felt it too. *The Final Vigil is still to come.* The credits roll after the epilogue.

### Themes
- Home and belonging: coming back to a place that no longer exists the way you remember it.
- Light against darkness, with faith, hope and memory as the weapons.
- Corruption: Oswin's fall, told entirely through what he left behind.

## 4. How to play

### Controls
| Action | Keyboard / Mouse | Gamepad |
|---|---|---|
| Move | WASD / Arrow keys | Left stick / D-pad |
| Dodge roll | Space | South button (A / Cross) |
| Sword attack | Left mouse / Enter | West button (X / Square) |
| Interact / read / take | E | North button (Y / Triangle) |
| Close a journal page | E / Esc | North or East button |
| Pause | Esc | Start |
| Performance stats overlay | F3 | n/a |

### Tips
- Aldric has 10 health (5 hearts). Oathkeeper deals 2 damage, so every regular enemy dies in two hits or fewer.
- A dodge roll avoids all damage, and after taking a hit Aldric can't be hurt again for 1 second.
- Enemies stop and squash down before they lunge. That's your moment to strike or roll.
- Red circles and red lanes show where the Gravewarden is about to slam or charge. If it charges into a wall, it's dazed for about 2 seconds.
- Hit Oswin's soul bolts with your sword. They fly back gold and faster and deal 2 damage to him.
- When Oswin drains the Pyre, hit him twice to break the spell and stun him.
- If Aldric falls, he gets back up at the last checkpoint after 2.5 seconds. Enemies you've killed stay dead.

## 5. Getting started (running the project)

### Requirements
- Unity 6000.5.10f1 (Unity 6), installed through Unity Hub
- The Universal Render Pipeline (URP) 2D, Input System, Cinemachine and Timeline packages, which come with the project

### Open in the editor
1. In Unity Hub, choose **Add → Add project from disk** and select the project folder.
2. Open `Assets/Scenes/MainMenu` and press **Play**.

### Build for Windows
Choose **Ashes of Fairglen → Build Windows Game (.exe)**. It builds every enabled scene to `Builds/Windows/Ashes of Fairglen.exe`, logs the build time and size, and opens the folder.

### Rebuild the scenes from scratch
An editor tool generates every scene, so you can rebuild any of them at any time:
- **Ashes of Fairglen → Build Act 1 - Ruined Town**
- **Ashes of Fairglen → Build Act 2 - Drowned Catacombs**
- **Ashes of Fairglen → Build Main Menu and Ending** (this also sets the build order)

### Playtest shortcuts
**Ashes of Fairglen → Playtest** jumps straight to a moment in the game: Go To Boss Arena, Boss to Half Health, Defeat Boss, or Give All Relics.

## 6. Gameplay systems

### Player (Sir Aldric)
| Script | What it does |
|---|---|
| `PlayerController` | 8-direction movement with acceleration, and a dodge roll with brief invulnerability and a cooldown |
| `PlayerSpriteAnimator` | Idle and run flipbook animation. It flips left and right and spins during a roll. |
| `PlayerSwordAttack` | Alternating sword arcs with knockback, hit-stop and screen shake. Button presses are buffered, and a roll cancels a swing. |
| `Health` / `Damage` | Hit points, a red hit flash, knockback, sounds, and `Damaged`/`Died` events for anything `IDamageable` |
| `PlayerRespawn` | Falling, respawning at the checkpoint, and bringing Aldric back if he leaves the level bounds |
| `PlayerHealthHUD` | Heart display with half hearts and a pop animation |

### World and progression
| Script | What it does |
|---|---|
| `TutorialSign` | On-screen hints while Aldric stands near a sign |
| `JournalPage` | Full-screen journal pages that pause the game while you read |
| `RelicPickup`, `GameProgress`, `RelicHUD` | Relic pickups, tracked across scenes and shown as icons under the hearts |
| `AmbushEncounter` | Locks a room, sends waves of enemies, and resets if Aldric falls |
| `Gate` | Doors that open and close, including ones that open once Aldric carries a relic |
| `ShallowWater` | Water that slows Aldric; the slowdown stacks with the one from swinging |
| `StoryTrigger` | One-time lines when Aldric enters an area. It can also set a checkpoint. |
| `BossEncounter` | Starts, resets and ends any boss fight, handling the barrier, checkpoint, music, health bar, lines and rewards |
| `AzureFlameAltar`, `GameEnding` | The cold Pyre, relighting it, and the move to the Ending scene |
| `SceneExit` | The chapel stairs between Act I and Act II |

### Menus and UI
`UIBuilder` builds every screen in code at runtime with the Kenney Pixel font and fantasy panel frame, so all the menus look the same.

| Script | What it does |
|---|---|
| `MainMenu` | New Game, Continue (shown only when a save exists), Options, Controls, Credits and Quit. Works with mouse, keyboard and gamepad. |
| `PauseMenu` | Esc / Start stops time, pauses sound and blocks input. The buttons are Resume, Restart Level, Options, Main Menu and Quit. |
| `OptionsPanel`, `GameSettings` | Master, Music and Effects volume, Fullscreen, VSync and Show FPS, saved with `PlayerPrefs` |
| `GameMessageUI` | The dialogue box and journal reader |
| `BossHealthBar` | The boss name and health bar, with a pale trail showing how much each hit took |
| `EndingScreen`, `GameCredits` | The epilogue and the scrolling credits |

Restart Level reloads the scene and gives back exactly the relics Aldric had when the level began.

### Saving
`SaveGame` writes a JSON save to `persistentDataPath/save.json` with the level, the last checkpoint and the relics. It saves at every level start and checkpoint, writing to a temp file first and then swapping it in, and every read and write is wrapped in try/catch. Continue restores the relics, loads the level and puts Aldric at the checkpoint. New Game and lighting the Azure Flame both delete the save.

## 7. Enemies and bosses

### Enemies
All enemies share one configurable brain, `EnemyAI`. It cycles through Wander, Chase, Windup, Lunge and Recover, and a sword hit stuns it. Their stats are ScriptableObject assets in `Assets/Data/Enemies/`.

| Enemy | Sprite | Health | Behavior |
|---|---|---|---|
| Skeleton | `skelet` | 3 | Steady, with a quick lunge and a readable windup |
| Zombie | `tiny_zombie` | 2 | A slow shambler that hurts on touch |
| Imp | `imp` | 1 | Fast and fragile, and leaps from further away |
| Bog Ooze (Act II) | `swampy` | 3 | Slow, hurts on touch, and splits into 2 Ooze Spawn when it dies |
| Ooze Spawn (Act II) | `muddy` | 1 | Small and quick |
| Lesser Demon (Act II) | `chort` | 3 | Waits at a distance, then charges a long way |

### Boss: The Gravewarden (Act I, 24 HP)
- Ground Slam: it rises over a red circle and slams down for 2 damage and a big knockback.
- Charge: a red lane tracks Aldric, then locks in, and the boss barrels down it for 2 damage. If it hits a wall, it's dazed for about 2 seconds.
- Below 50% health it glows red, attacks faster, and raises 2 zombies about every 11 seconds, with at most 3 alive at once.
- When it's beaten, it crumbles into the ground and glowing stairs appear at the chapel door.

### Boss: Brother Oswin, the Hollow Priest (Act II, 30 HP)
- The intro is a Timeline cutscene. The camera glides from the doorway up to Oswin as he fades in from the Pyre's light.
- Soul Bolts: blue aim lines show where a fan of 3 pale fireballs will fly before he throws them. Strike a bolt to send it back at him for 2 damage.
- Blink: if Aldric gets close, Oswin teleports across the shrine. A blue circle marks where he'll reappear.
- Drain the Pyre, about every 16 seconds: the shrine darkens and he heals 1 HP every 0.6 seconds. Two hits break the spell and stun him for 2.6 seconds.
- Below 50% health ("Malgreth's gift") he casts faster, throws fans of 5 bolts, fires a Nova ring of 14 bolts, and raises 2 skeletons.
- When he falls, the Pyre goes dark, and Aldric relights it to end the game.

Boss tuning is in `Assets/Data/Bosses/Gravewarden.asset` and `Brother Oswin.asset`.

## 8. Technical overview

- All code is C# in the `AshesOfFairglen` namespace, split into runtime and editor assembly definitions (`AshesOfFairglen.asmdef` and `Editor/AshesOfFairglen.Editor.asmdef`).
- Every enemy (`EnemyStats`) and boss (`BossStats` → `GravewardenStats`, `OswinStats`) is tuned through ScriptableObject stats.
- `BossBase` gives every boss `Awaken()`, `ResetBoss()`, `Defeated` and `Enraged`, which lets `BossEncounter` run any boss fight.
- The camera is a Cinemachine follow camera with Position Composer, `CinemachinePixelPerfect`, and Impulse screen shake. The shake runs in real time, so it still works during hit-stop. URP's Pixel Perfect Camera is set to 320x180.
- Oswin's intro is a Unity Timeline (`OswinIntro.playable`) with Activation, Animation and Signal tracks. The Signal track fires a rumble impulse at 1.4 s.
- A custom shader, `SpriteDissolve.shader`, burns dying enemies away using a random threshold for each texel and a glowing HDR edge, set through a `MaterialPropertyBlock`.
- Visual effects include pooled particle bursts (`HitSparks`, `DeathPuff`, `AzureBurst`, `Sparkle`), ambient embers and dust, flickering 2D lights, and a Global Volume with Bloom (threshold 0.85) and Vignette (0.32).
- 2D gravity is set to 0, sprites sort along the Y axis, and pixel-art import settings are applied automatically (16 PPU, point filter, no compression, no mipmaps).
- If Aldric or a boss ends up out of bounds, the game puts them back, and `Validation.Require` warns in the editor about missing references.

## 9. Performance

| System | What it does |
|---|---|
| Object pooling (`PrefabPool`) | Built on Unity's `ObjectPool<T>`. Ambush waves, raised zombies and skeletons, soul bolts, ooze splits and particles are reused rather than created and destroyed each time. Pools are prewarmed when a level starts. |
| Async scene loading (`SceneLoader`) | Fades out, runs `LoadSceneAsync` with a loading bar, then fades in. A scene that isn't in the build is refused instead of crashing the game. |
| Sprite atlases | Sprite Atlas V2 (`Dungeon` and `GameArt`) with pixel-art-safe settings, so sprites batch into fewer draw calls |
| No per-frame lookups | `Find`, `GetComponent` and similar calls run only in `Awake`/`Start` or on events |
| F3 overlay (`PerformanceOverlay`) | FPS, average and worst frame time, pool stats, last load time and memory, updated twice a second |
| Streaming music | Music tracks stream from disk instead of loading into memory |

Measured results:

| Where | FPS | Worst frame | Memory | Scene load |
|---|---|---|---|---|
| Unity editor, Act I | 177 | 70.4 ms | 3078 MB total (editor) | Act I in 0.34 s |
| Windows build, Act II (Continue) | 60 (VSync) | 16.7 ms | 134 MB total | Act II in 0.17 s |
| Windows build, Oswin fight | 60 (VSync) | 16.7 ms | 138 MB total | n/a (34 pooled objects created, 12 reused) |

## 10. Project structure

```
Assets/
  Scenes/          MainMenu, Act1_RuinedTown, Act2_DrownedCatacombs, Ending
  Art/             Our own art and edited/sliced sprites (Characters, Enemies,
                   Environment, Items, UI, Effects)
  Audio/           Music and SFX picked for the game
  Animations/  Prefabs/  Tilemaps/
  Data/            ScriptableObject stats: Enemies/*.asset, Bosses/*.asset
  Scripts/         Core/, Player/, Enemies/, Combat/, World/, UI/, Audio/,
                   Camera/, Effects/, Editor/
  Shaders/         SpriteDissolve.shader
  Timeline/        OswinIntro.playable
  Atlases/         Dungeon and GameArt sprite atlases (V2)
  Settings/        InputSystem_Actions, GamePostProcessing
  ThirdParty/      Downloaded asset packs, untouched, one folder per pack
    CREDITS.md     Who made what, and each license
Builds/Windows/    Ashes of Fairglen.exe
```

Documentation files:

| File | Contents |
|---|---|
| `README.md` | This overview |
| [`GameDesign.md`](GameDesign.md) | Story, characters, relics, enemies, themes, free assets and scope changes |
| [`Systems.md`](Systems.md) | Script-by-script reference for every level and system |
| [`images/`](images/) | The gameplay video (`Recording 2026-12-17 101837.mp4`), 12 named `.jpg` screenshots, 9 development `Screenshot …png` captures, and [`images/README.md`](images/README.md), which describes the named screenshots and how to capture more |

## 11. Editor tools

Every tool is under the **Ashes of Fairglen** menu in the Unity editor:

| Menu item | Script | What it does |
|---|---|---|
| Build Act 1 - Ruined Town | `TownBuilderTool` | Builds the whole town with its enemies, signs and boss arena |
| Build Act 2 - Drowned Catacombs | `CatacombsBuilderTool` | Builds the catacombs, relics, ambush and shrine |
| Build Main Menu and Ending | `MenuBuilderTool` | Builds both scenes and sets the build order |
| Set Up Player Test Scene | `PlayerSetupTool` | Builds the `SirAldric` prefab, the camera and a walled test room |
| Rebuild Gravewarden / Brother Oswin Prefab | `BossPrefabTool` | Rebuilds the boss prefabs |
| Update Enemy Prefabs / Create Boss Stats Assets | `EnemyPrefabTool` and others | Creates the stats assets from the current prefab values |
| Build Sprite Atlases | `SpriteAtlasTool` | Packs sprites into V2 atlases |
| Add Atmosphere to Open Scene | `AtmosphereTool` | Adds post-processing and ambient particles |
| Reapply Pixel Art Import Settings | `PixelArtImportSettings` | Applies 16 PPU, point filtering and the other import settings again |
| Build Windows Game (.exe) | `WindowsBuildTool` | Builds the Windows game |
| Playtest → … | (playtest tools) | Jumps to the boss, halves its health, defeats it, or gives all relics |

## 12. Scope changes

To finish on time, we cut the original four-act story down to two playable acts:

| Original plan | What shipped |
|---|---|
| Act II (catacombs and the Crypt Ogre) followed by Act III (Ashwood Forest and Greyspire Mountain) | A single Act II in the Drowned Catacombs that holds the candle, the lantern and the flame, with Oswin as the boss |
| The Shrine of the Pale Pyre on top of Greyspire Mountain | The Shrine is the deepest crypt under the chapel |
| The Ember Lantern in a forest hermitage | The lantern rests in the Keepers' Tombs |
| The Crypt Ogre boss | Cut. An ambush guards the candle instead. |
| Forest and mountain enemies | Cut |
| The Final Vigil against Malgreth | Cut from this version. The game ends when Aldric relights the Azure Flame. |

Other changes were made to fit the free assets. Drowned Spirits became Bog Oozes and Hollow Monks became Lesser Demons. Tamsin became a dwarf so her sprite would match the 16x16 art. We drew the candle body by hand because the candle pack turned out to be paid, and the blue flame is a CC0 candle flame tinted blue. [GameDesign.md](GameDesign.md#story-changes-made-to-fit-free-assets) has the full tables.

## 13. Known limitations and future work

- Act III, *The Final Vigil*, with the multi-phase Malgreth fight, is designed but not built. The epilogue sets it up.
- Enemies have no pathfinding. They walk straight at Aldric, so houses can block them.
- The main art pack has no attack or death animations. Attacks use a sword-swing sprite, hits use a white flash, and deaths use a dissolve or puff.
- Tamsin's forge upgrades are in the design but not in the Systems reference. The art pack already has `weapon_knight_sword` and `weapon_golden_sword` for them.
- Sprite sheets from the village, lantern and Kenney UI packs still have to be sliced by hand in the Sprite Editor.
- Mystic Woods and Winter Tiles are still in `Assets/ThirdParty/`, but nothing uses them. Deleting them would shrink the project and remove the only non-commercial license.
- Two optional GIFs haven't been recorded yet: the Candle Crypt ambush, and Aldric reflecting a bolt back at Oswin.

## 14. Credits and licenses

The game was made with Unity 6 and free assets. Full credits are in `Assets/ThirdParty/CREDITS.md` and on the in-game Credits screen.

| Asset | Author | Used for | License |
|---|---|---|---|
| [DungeonTileset II](https://0x72.itch.io/dungeontileset-ii) | 0x72 | The core art pack: Aldric, Tamsin, Oswin, all bosses and most enemies, plus the catacomb, chapel and shrine tiles | CC0 |
| [Village Top Down](https://pixeljad.itch.io/villagetd) | Pixeljad | Fairglen town (night version) | CC BY-ND 4.0. Credit required, no edits. |
| [Pixel Art Candle Flames](https://apicici.itch.io/pixel-art-candle-flames) | apicici | The Vigil Candle flame and the Azure Flame (tinted blue) | CC0 |
| [Free Pixel Art Lantern Pack](https://karsiori.itch.io/free-pixel-art-lantern-pack) | karsiori | The Ember Lantern and town lamp posts | CC0 |
| [Fire Wisp](https://ramenphysics22.itch.io/fire-wisp) | Ramen | The Lantern Wisp | Free. License not stated, author credited. |
| [Fantasy UI Borders](https://kenney-assets.itch.io/fantasy-ui-borders) | Kenney | Dialogue box, journal pages, menus | CC0 |
| [UI Pack](https://www.kenney.nl/assets/ui-pack) | Kenney | Buttons, health bar, sliders | CC0 |
| [Kenney Fonts](https://kenney.nl/assets/kenney-fonts) | Kenney | Pixel fonts for all text | CC0 |
| [Minifantasy Dungeon Audio Pack](https://leohpaz.itch.io/minifantasy-dungeon-sfx-pack) | Leohpaz | 62 sound effects and 2 music tracks | Free, commercial OK, no redistribution |
| [Mystic Woods](https://game-endeavor.itch.io/mystic-woods) | Game Endeavor | Not used since the act merge | Free version is non-commercial |
| [Winter Tiles](https://gherwit.itch.io/winter-tiles) | Gherwit | Not used since the act merge | Free, commercial OK |
| Unity URP 2D Lights | Unity | All lighting | Built-in |

Original art made for this project: the Vigil Candle body (`Art/Items/VigilCandle.png`), the Azure Flame animation (`Art/Effects/AzureFlame_f0-3.png`), the signpost (`Art/Environment/Signpost.png`) and the journal page (`Art/Items/JournalPage.png`).

> *"Some fires keep the dark away. This one brought me home."*
