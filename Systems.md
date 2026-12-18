# Ashes of Fairglen: systems reference

This document explains how each level, character and system is built, script by script. Start with the [README](README.md) for setup and the architecture overview.

## Unity project setup

- Unity version: 6000.5.10f1 (Unity 6) with URP 2D, with 2D lights turned on.
- To open the project, choose **Add → Add project from disk** in Unity Hub and pick this folder.

### Folder layout
```
Assets/
  Scenes/          MainMenu, Act1_RuinedTown, Act2_DrownedCatacombs, Ending
  Art/             Our own art and edited/sliced sprites (Characters, Enemies,
                   Environment, Items, UI). Includes Items/VigilCandle.png
  Audio/           Music, SFX we pick for the game
  Animations/  Prefabs/  Tilemaps/
  Data/            ScriptableObject stats: Enemies/*.asset, Bosses/*.asset
  Scripts/         Core/ (pool, scene loading, settings, SaveGame), Player/, Enemies/,
                   Combat/, World/, UI/, Audio/, Camera/, Effects/ (particles),
                   Editor/ (level builders). All in namespace AshesOfFairglen;
                   AshesOfFairglen.asmdef (runtime) + Editor/AshesOfFairglen.Editor.asmdef
  Shaders/         SpriteDissolve.shader (Materials/SpriteDissolve.mat uses it)
  Timeline/        OswinIntro.playable (+ camera glide clip, rumble signal)
  Atlases/         Dungeon and GameArt sprite atlases (V2)
  Scripts/Editor/PixelArtImportSettings.cs   (auto import settings, see below)
  ThirdParty/      Downloaded packs, untouched, one folder per pack
    CREDITS.md     Who made what, and each license
```

### Downloaded packs (`Assets/ThirdParty/`)
| Folder | What's inside |
|--------|---------------|
| `0x72_DungeonTilesetII` | `frames/` (one PNG per animation frame for every character, enemy, boss and prop), plus wall and floor atlases |
| `Pixeljad_VillageTopDown` | Village tiles, houses and trees, in day and night versions |
| `GameEndeavor_MysticWoods` | `sprites/characters` (player, skeleton and slime, all with attack and death animations), `tilesets`, `objects` |
| `Gherwit_WinterTiles` | One 16x16 snow tileset sheet |
| `Karsiori_LanternPack` | 7 lantern designs (sprite sheets) and lamp posts |
| `Apicici_CandleFlames` | `flames.aseprite`. Unity's Aseprite importer turns it straight into an animated sprite. |
| `Ramen_FireWisp` | `Wispy1–10.png` animation frames |
| `Kenney_UIPack`, `Kenney_FantasyUIBorders` | Buttons, bars and 9-slice panels |
| `Kenney_Fonts` | 12 TTF fonts |
| `Leohpaz_DungeonAudio` | `SFX/` (62 sounds) and `Music/` (2 tracks) |

### Act I: The Ruined Town (`Scenes/Act1_RuinedTown`)

The menu item **Ashes of Fairglen → Build Act 1 - Ruined Town** (`Scripts/Editor/TownBuilderTool.cs`) builds this scene. It opens the scene, builds the town, saves it and adds it to Build Settings. Running it again offers to rebuild from scratch.

The town of Fairglen at dusk:
- The south gate, where Aldric starts, leads to the main road north. That road meets an east-west street, which leads up to the town square and the chapel.
- The town has burned houses (darkened, with flickering fire light), a well, broken fences, crates and skulls. A ring of trees runs around the edge, with invisible walls behind it.
- A dim, cool moonlight covers the whole town, and a soft light around Aldric keeps him visible.

Tutorial signs (`Scripts/World/TutorialSign.cs`) show text at the bottom of the screen while Aldric stands near them:
1. The Old Signpost at the gate covers moving (Arrow Keys / WASD) and dodge rolling.
2. The Weathered Sign before the street covers swinging the sword. Skeletons and zombies hold the street just past it.

Enemies in the town:
- Near the gate: 2 zombies, placed out of sight of the start so the player can learn on them.
- On the street: 3 skeletons and 2 zombies.
- In the square: 2 imps and a skeleton guarding the chapel and the journal page.

Dead enemies stay dead.

Oswin's journal page (`Scripts/World/JournalPage.cs`) glows beside the chapel doors. Reading it wakes the Gravewarden (see the boss section below).
- Press E (gamepad Y / Triangle) to open it full-screen. The game pauses while you read.
- The page is Oswin's confession and explains the whole plot. He put out the candle, and Malgreth tricked him. The candle is in the Drowned Catacombs under the chapel, and the Azure Flame on the Pale Pyre (the deepest crypt) holds the dark back. If the Flame is ever put out, only the Vigil Candle, carried down in the Ember Lantern from the Keepers' Tombs, can light it again. The last line says Malgreth wants him to put out the Pyre and that he is going down, which sets him up as the Act II boss.
- Press E or Esc to close it. Sir Aldric then speaks his reaction line.

The UI (`Scripts/UI/GameMessageUI.cs`) builds the message box and journal reader in code at runtime, using a Kenney fantasy panel frame and the Kenney Pixel font. Other scripts call `GameMessageUI.Instance.ShowMessage(...)` or `OpenJournal(...)`.

We drew two sprites ourselves because no free pack had them: `Art/Environment/Signpost.png` and `Art/Items/JournalPage.png`.

| Action | Keyboard | Gamepad |
|--------|----------|---------|
| Read / interact | E | North button (Y / Triangle) |
| Close the journal | E / Esc | North or East button |

### Player (Sir Aldric)

| Script | What it does |
|--------|--------------|
| `Scripts/Player/PlayerController.cs` | 8-direction walking with acceleration, and a dodge roll with brief invulnerability and a cooldown. It exposes `FacingDirection`, `IsDodging`, `IsInvulnerable` and `MovementLocked` for combat and cutscene code to use. |
| `Scripts/Player/PlayerSpriteAnimator.cs` | Idle and run flipbook from the 0x72 knight frames. It flips left and right and spins during a roll. |
| `Scripts/Player/PlayerSwordAttack.cs` | Sword attacks with Oathkeeper (the 0x72 regular sword). Swings arc toward the facing direction and alternate sides. Each swing hits everything in front of him once, with knockback, a short freeze on hit, and screen shake. Button presses are buffered, a dodge roll cancels a swing, and he walks slowly while swinging. |
| `Scripts/Combat/Health.cs` + `Damage.cs` | Hit points for anything that can be hurt (`IDamageable`), with a red hit flash, knockback, hurt and death sounds, and `Damaged` and `Died` events. It ignores hits while Aldric is dodge rolling. |
| `Scripts/Combat/TrainingDummy.cs`, `SpriteFlipbook.cs` | Practice skeletons for the test room. They die after 3 hits and respawn after 2 seconds. |
| `Scripts/Player/PlayerRespawn.cs` | When Aldric's health runs out, he falls and a message appears. After 2.5 seconds he gets up at the scene start with full health and 1.5 seconds of invulnerability. `SetRespawnPoint()` sets checkpoints. |
| `Scripts/UI/PlayerHealthHUD.cs` | Hearts in the top-left corner (0x72 heart icons). 10 health is 5 hearts, with half hearts. The heart that loses health pops briefly. |

Sir Aldric has 10 health (5 hearts). Oathkeeper deals 2 damage per hit, so every regular enemy (3 health or less) dies in two hits or fewer. When he's hit, he's knocked back, flashes red, and blinks for 1 second while he can't be hurt again. A dodge roll still avoids all damage.

### Enemies

`Scripts/Enemies/EnemyAI.cs` is one configurable brain, and `Scripts/Editor/EnemyPrefabTool.cs` builds a prefab for each type in `Prefabs/Enemies/`.

How an enemy behaves:
1. Wander: it drifts around its starting spot until Aldric comes within sight range.
2. Chase: it walks straight at him, and goes back to wandering if he gets far enough away.
3. Windup: it stops and squashes down for a moment. This is the warning that gives the player time to dodge or strike first.
4. Lunge: it dashes at him. Touching him during the lunge deals 1 damage.
5. Recover: it pauses briefly.
6. Stunned: a sword hit knocks it back and interrupts whatever it was doing.

When an enemy dies, it spins, shrinks and fades away.

| Enemy | Sprite | Health | Personality |
|-------|--------|--------|-------------|
| Skeleton | `skelet` | 3 | Steady, with a quick lunge and a readable windup |
| Zombie | `tiny_zombie` | 2 | A slow shambler that hurts on touch as well as when it lunges |
| Imp | `imp` | 1 | Fast and fragile, and leaps from further away |
| Bog Ooze (Act II) | `swampy` | 3 | Slow, hurts on touch, and splits into 2 Ooze Spawn when it dies (`SplitOnDeath.cs`) |
| Ooze Spawn (Act II) | `muddy` | 1 | Small and quick. A Bog Ooze splits into these. |
| Lesser Demon (Act II) | `chort` | 3 | Waits at a distance, then charges a long way. Sidestep it or dodge roll. |

To tune an enemy type, open its prefab in `Prefabs/Enemies/` and edit **EnemyAI** (speeds, sight, windup, lunge) and **Health**. Every enemy of that type in every scene picks up the change. With an enemy selected, the yellow circle shows its sight range and the red circle its attack range.

The AI has no pathfinding yet. Enemies walk straight at Aldric, so a house can block them, which also gives the player a fair way to escape.

### Boss: The Gravewarden (end of Act I)

The fight happens in the town square in front of the chapel. The town builder sets it all up as the `Gravewarden Arena` object.

How the fight plays out:
1. After Aldric reads Oswin's page and stays in the square, there's a 7-second pause so his line can finish. Then a ring of green-burning skulls seals the square, the battle music starts, and the Gravewarden claws its way out of the ground. Its name and health bar appear at the top of the screen.
2. Ground Slam (close range): it rises up over a red circle, then slams down for 2 damage and a big knockback. Step out of the circle or dodge roll through it.
3. Charge (long range): it crouches while a red lane points at Aldric. The lane follows him at first, then locks in, and the boss barrels down it for 2 damage. If it crashes into something solid (the chapel, the well or the barrier), it's dazed for about 2 seconds, which is the best time to hit it.
4. Second half (below 50% health): it glows red, moves and slams faster, its health bar turns orange, and about every 11 seconds it raises 2 zombies, with at most 3 alive at once.
5. Contact: touching it while it walks or charges deals 1 damage. Sword hits never push it back.

The Gravewarden has 24 health, so it takes about 12 sword hits.

If Aldric falls, he gets back up on the road just south of the square. The boss goes back underground at full health, its zombies vanish, and the barrier opens. Walking back into the square restarts the fight after 1.5 seconds.

When it's beaten, it shudders and crumbles into the ground, and its zombies fall with it. The barrier opens, the music fades, Aldric speaks a line, and glowing stairs appear at the chapel door. Standing on them and pressing E fades to black and loads `Act2_DrownedCatacombs` in the background (`SceneLoader`).

| Script | What it does |
|--------|--------------|
| `Scripts/Enemies/GravewardenBoss.cs` | The boss brain: slam, charge, daze, raising the dead, and the rising and death animations. Every attack timing, range and damage value is set in the Inspector. |
| `Scripts/World/BossEncounter.cs` | Starts, resets and ends the fight, handling the barrier, checkpoint, music, health bar, Aldric's lines and the reward objects. It works with any boss derived from `BossBase` (the Gravewarden and Brother Oswin). |
| `Scripts/Enemies/BossBase.cs` | What every boss gives the encounter: `Awaken()`, `ResetBoss()`, `Health`, `DisplayName`, and the `Defeated` and `Enraged` events. |
| `Scripts/UI/BossHealthBar.cs` | The name and health bar at the top of the screen, with a pale trail showing how much each hit took. |
| `Scripts/World/SceneExit.cs` | The chapel stairs. It shows a prompt, then `SceneLoader` fades out and loads the next scene in the background. |
| `Scripts/Combat/TelegraphSprites.cs` | The red warning circle and lane, drawn in code so they need no art. |
| `Scripts/Editor/BossPrefabTool.cs` | Builds these prefabs in `Prefabs/Bosses/`: `Gravewarden.prefab` (0x72 `big_zombie`), `BrotherOswin.prefab` (`necromancer`) and `SoulBolt.prefab`. To start one over, use **Ashes of Fairglen → Rebuild Gravewarden Prefab** or **Rebuild Brother Oswin Prefab**. |

To tune the fight, open `Prefabs/Bosses/Gravewarden.prefab` and edit **GravewardenBoss** and **Health**. To change the start delay, music or lines, edit **BossEncounter** on `Fairglen/Gravewarden Arena` in the scene. Rebuilding the town throws away changes made in the scene but keeps prefab changes.

### Act II: The Drowned Catacombs (`Scenes/Act2_DrownedCatacombs`)

The menu item **Ashes of Fairglen → Build Act 2 - Drowned Catacombs** (`Scripts/Editor/CatacombsBuilderTool.cs`) builds this scene. The chapel stairs at the end of Act I lead here.

The catacombs are built from 0x72 dungeon tiles: stone floor, brick walls with holes, banners and goo, blue wall fountains, pillars, skulls and crates. The rooms run north, each one deeper than the last:

| Area | What's there |
|------|--------------|
| Landing | The stairs Aldric came down. He speaks an arrival line. |
| Flooded Hall | Pools of knee-deep water that slow Aldric down (`ShallowWater.cs`), with 2 skeletons and 3 Bog Oozes. This is a checkpoint. |
| Candle Crypt | The Vigil Candle on an altar in a red ritual glow. Taking it slams the door shut and starts an ambush in 2 waves (4 enemies, then 5), each rising out of the floor in green light. Beating both waves opens the door to the north. If Aldric falls, he gets up outside the crypt and the ambush restarts when he walks back in. |
| Keepers' Tombs | Rows of stone tombs, with skeletons, Lesser Demons and oozes between them. Oswin's second journal page is here. The Ember Lantern rests on the first Keeper's tomb, cold and unlit. It's a still sprite with a faint, steady moonlight glint so the player can find it. Taking it makes Aldric's light much bigger and opens the sealed shrine door. This is a checkpoint. |
| Shrine of the Pale Pyre | Pillars, water, and the Pale Pyre, a stone pillar crowned with the blue Azure Flame that lights the room. This is a checkpoint and the arena for Brother Oswin's boss fight (described below). When Oswin falls the Pyre goes dark, and Aldric lights the Azure Flame again with the candle and the lantern, which ends the game. |

`GameProgress` tracks which relics Aldric carries and keeps them between scenes. They show as icons under his hearts (`RelicHUD.cs`).

We drew `Art/Effects/AzureFlame_f0-3.png`, a 4-frame blue flame, because no free pack had blue fire. The Ember Lantern is the Karsiori *Lantern 1 Small (Bronze/Orange)* sheet, sliced automatically. Only frame 0, the unlit lantern, is used.

| Script | What it does |
|--------|--------------|
| `Scripts/World/RelicPickup.cs` | A relic in the world. It shows a prompt, is picked up with E, and gives the relic to `GameProgress`. It can also play a line and make Aldric's light grow. |
| `Scripts/World/AmbushEncounter.cs` | A room that locks, sends waves of enemies, then opens. It resets if Aldric falls. |
| `Scripts/World/Gate.cs` | A door that opens and closes. It can also open by itself once Aldric carries a relic. |
| `Scripts/World/ShallowWater.cs` | Water that slows Aldric. It uses its own speed setting on `PlayerController`, so it stacks with the slowdown from sword swings. |
| `Scripts/World/StoryTrigger.cs` | A one-time line from Aldric when he walks into an area. It can also set a checkpoint. |
| `Scripts/World/GameProgress.cs` | Which relics he carries. It resets each time Play starts. |
| `Scripts/UI/RelicHUD.cs` | Relic icons under the hearts |
| `Scripts/Enemies/SplitOnDeath.cs` | Bog Ooze splitting |
| `Scripts/Editor/SpriteSheetSlicer.cs` | Cuts an animated sprite sheet into frames |

If you play `Act2_DrownedCatacombs` directly instead of coming from Act I, Aldric starts with no relics. That's fine, since this act is where he finds them.

### Boss: Brother Oswin, the Hollow Priest (end of Act II, the final fight)

The fight happens in the Shrine of the Pale Pyre. The Act 2 builder sets it all up as the `Oswin Arena` object.

How the fight plays out:
1. When Aldric walks into the shrine, he speaks his line at the door. Then cold blue fire seals the doorway, and Oswin fades in from the Pyre's light.
2. Soul Bolts: thin blue aim lines show where a fan of 3 pale fireballs will fly, then he throws them. Each one does half a heart. Strike a bolt with the sword to send it back, gold and faster. A returned bolt deals 2 damage to Oswin, which is how you punish him while he keeps his distance.
3. Blink: if Aldric gets close, Oswin vanishes and reappears across the shrine. A blue circle marks where.
4. Drain the Pyre, about every 16 seconds, is the fight's signature mechanic. He blinks to the Pyre and drinks its fire.
   - A beam links him to the flame, the shrine gets darker, and he heals 1 health every 0.6 seconds.
   - Two hits (from the sword or a returned bolt) break the spell and leave him stunned for 2.6 seconds.
5. Second half, below 50% health ("Malgreth's gift"):
   - He glows red and casts faster.
   - He throws fans of 5 bolts.
   - He fires a Nova, a ring of 14 bolts, warned by a blue circle that grows under him.
   - He raises 2 skeletons to protect him.

Oswin has 30 health: 15 sword hits, or fewer with returned bolts.

If Aldric falls, he gets back up in the passage outside. Oswin fades back to full health, his bolts and skeletons vanish, and the doorway opens. Walking back in restarts the fight.

When Oswin is beaten:
- He sinks to his knees and fades, the doorway opens, and Aldric speaks his last line to him.
- The Pyre he drained goes out. The blue flame shrinks and fades and the shrine's lights die (`AzureFlameAltar`, which the encounter switches on).
- At the cold Pyre a prompt appears: **Press E to light the Azure Flame with the Vigil Candle.** If Aldric is missing the candle or the lantern, he says he needs them instead.
- Lighting it sets off a burst of blue particles. The flame grows back, the lights return, Aldric's own light turns blue, and he says his closing line. Then `GameEnding` fades to the `Ending` scene (epilogue and credits).

| Script | What it does |
|--------|--------------|
| `Scripts/Enemies/OswinBoss.cs` | The boss brain: drifting, soul bolt fans, blink, Drain the Pyre, nova, raising skeletons, and the rising and death animations. Every number is in the Inspector. |
| `Scripts/Combat/SoulBolt.cs` | The projectile. It hurts Aldric and breaks on walls. It's also `IDamageable`, so the sword can send it back at its caster. It's pooled. |
| `Scripts/World/AzureFlameAltar.cs` | The Pale Pyre after the fight. It puts the flame out, then lets Aldric light it again with both relics, and raises `Lit`. |
| `Scripts/World/GameEnding.cs` | Waits for the altar's `Lit` event, keeps Aldric in place for his last line, then loads the Ending scene. |

To tune the fight, select `Assets/Data/Bosses/Brother Oswin.asset` (an `OswinStats` asset) and edit health, bolt speeds, cooldowns, drain timing and the other values in the Inspector. The Gravewarden uses `Assets/Data/Bosses/Gravewarden.asset`. The builder sets the Pyre references (drain spot, flame, lights) on the copy in the scene.

### Menus, pause and the ending

The menu item **Ashes of Fairglen → Build Main Menu and Ending** (`Scripts/Editor/MenuBuilderTool.cs`) builds the `MainMenu` and `Ending` scenes and sets the build order: `MainMenu` → `Act1_RuinedTown` → `Act2_DrownedCatacombs` → `Ending`. `UIBuilder` builds every screen in code at runtime with the Kenney Pixel font and frame.

| Script | What it does |
|--------|--------------|
| `Scripts/UI/MainMenu.cs` | The title screen, with New Game, Options, Controls, Credits and Quit, music, and an animated Azure Flame. It works with mouse, keyboard and gamepad. |
| `Scripts/UI/PauseMenu.cs` | Esc / Start pauses the game: time stops, sound pauses, and Aldric ignores input. The buttons are Resume, Restart Level, Options, Main Menu and Quit Game. `GameBootstrap` adds it to every scene that has a Player, so scenes need no setup. |
| `Scripts/UI/OptionsPanel.cs` | Master, Music and Effects volume, Fullscreen, VSync and Show FPS. Both menus share it. |
| `Scripts/Core/GameSettings.cs` | Saves the options with `PlayerPrefs` and applies them (`AudioListener.volume`, VSync or a frame cap, fullscreen). |
| `Scripts/UI/EndingScreen.cs` | The ending. The epilogue fades in, the credits roll, and then Return to Main Menu appears. Any key skips ahead. |
| `Scripts/UI/GameCredits.cs` | The controls, epilogue and credits text, kept in one place |
| `Scripts/UI/UIBuilder.cs` | Builds canvases, panels, buttons, sliders and toggles in code, so all the menus look the same |

Restart Level reloads the scene and gives back exactly the relics Aldric had when the level began (`GameProgress.MarkLevelStart` and `RestoreLevelStart`).

### Performance systems

| Script | What it does |
|--------|--------------|
| `Scripts/Core/PrefabPool.cs` | Object pooling built on Unity's `ObjectPool<T>`. Ambush waves, the Gravewarden's zombies, Oswin's skeletons and bolts, and ooze splits are all reused rather than created and destroyed each time. Pools are prewarmed when a level starts, and components reset themselves through `IPoolable`. |
| `Scripts/Core/SceneLoader.cs` | Handles every scene change: fade out, `LoadSceneAsync` in the background with a loading bar, then fade in. A scene that isn't in the build is refused instead of crashing the game. |
| `Scripts/UI/PerformanceOverlay.cs` | F3 shows FPS, average and worst frame time, pool stats (created, reused, waiting), the last load time, and memory. It updates only twice a second, so it costs almost nothing. |
| `Scripts/Core/GameBootstrap.cs` | Runs on startup and after every scene load, and adds the overlay and the pause menu. |
| `Scripts/Editor/SpriteAtlasTool.cs` | **Build Sprite Atlases** packs the 0x72 frames, tiles and walls (`Dungeon`) and our own art (`GameArt`) into Sprite Atlas V2 assets, so many sprites share a texture and batch into fewer draw calls. The settings are safe for pixel art: point filter, uncompressed, no rotation or tight packing, 4 px padding. |
| `Scripts/Editor/WindowsBuildTool.cs` | **Build Windows Game (.exe)** builds every enabled scene to `Builds/Windows/Ashes of Fairglen.exe`, logs the time and size, and opens the folder. |

No script looks anything up every frame. `Find`, `FindWithTag`, `FindAnyObjectByType` and `GetComponent` run in `Awake`/`Start` or on events. The ambush counts its living enemies 4 times a second.

### Camera, cutscene and saving

| Script | What it does |
|--------|--------------|
| `Scripts/Camera/CameraFollow.cs` | The only camera script gameplay code talks to (`Target`, `Shake`, `SnapToTarget`). With Cinemachine, it sets the follow camera's target, fires impulses for shakes (in real time, so the camera still shakes during hit-stop), and cuts instead of gliding after a teleport. Without Cinemachine cameras, it falls back to its own smooth follow. |
| `PlayerSetupTool.SetUpCamera` | Adds the `CinemachineBrain` (ease-in-out blends of 0.7 s) to the Main Camera, plus a Cinemachine Follow Camera with Position Composer (damping 0.25), `CinemachinePixelPerfect`, an Impulse Listener and an Impulse Source. |
| `Scripts/Editor/OswinIntroTimeline.cs` | Builds Oswin's intro. The Activation track turns the intro camera on at priority 50, and the Brain blends to it. The Animation track glides the camera from the shrine doorway up to Oswin over 3.2 s. On the Signal track, a `SignalReceiver` fires a rumble impulse at 1.4 s. |
| `BossEncounter` (intro) | Plays `introCutscene` only the first time, with Aldric held still. Oswin wakes 1.4 s before it ends, so the camera sees him rise. Retries skip it, and a death stops it. |
| `Scripts/Core/SaveGame.cs` | JSON save (`persistentDataPath/save.json`) holding the level, the last checkpoint and the relics. It's written at every level start (`GameBootstrap`) and checkpoint (`PlayerRespawn.SetRespawnPoint`). Each write goes to a temp file that is then swapped in, and every read and write is wrapped in try/catch. Continue (on the main menu, shown only when a usable save exists) restores the relics, loads the level and puts Aldric at the checkpoint. New Game and lighting the Azure Flame delete the save. |
| `Scripts/Enemies/EnemyAI.cs` (death) | With a `dissolveMaterial` set, the body burns away over `deathTime` (0.6 s) through `Shaders/SpriteDissolve.shader`, using a random threshold for each texel and a glowing HDR edge set through a `MaterialPropertyBlock`. The normal material comes back when the pool reuses the enemy. |

### Stats assets (ScriptableObjects)

| Script | What it does |
|--------|--------------|
| `Scripts/Enemies/EnemyStats.cs` | One asset per enemy type in `Assets/Data/Enemies/` (health, speeds, sight, lunge timing, damage, knockback). `EnemyAI` copies it over its own fields in `Awake`. |
| `Scripts/Enemies/BossStats.cs` | Base class for boss tuning assets. `ApplyTo(boss)` sets the boss's health and copies every public field onto the boss field with the same name. |
| `Scripts/Enemies/GravewardenStats.cs`, `OswinStats.cs` | The two boss tuning assets in `Assets/Data/Bosses/` |

The menu items **Ashes of Fairglen → Update Enemy Prefabs (stats assets, dissolve)** and **Create Boss Stats Assets** create the assets from the prefabs' current numbers. The prefab tools also do this automatically when an asset is missing.

### Visual effects

| Script | What it does |
|--------|--------------|
| `Scripts/Effects/GameEffects.cs` | One-line particle bursts: `HitSparks` (sword hits), `DeathPuff` (enemies and bosses), `AzureBurst` (lighting the Pyre) and `Sparkle` (relic pickups). Each is built in code once, then reused through `PrefabPool`. |
| `Scripts/Effects/PooledEffect.cs` | Restarts a pooled burst and returns it to the pool once its particles have faded |
| `Scripts/Effects/AmbientParticles.cs` | Background particles on the camera: embers over the town and dust motes in the catacombs |
| `Scripts/Editor/AtmosphereTool.cs` | Adds the Global Volume (`Assets/Settings/GamePostProcessing.asset`, with Bloom threshold 0.85 and Vignette 0.32), turns on post-processing on the camera, and adds the ambient particles. Both level builders call it, and **Add Atmosphere to Open Scene** applies it without a rebuild. |
| `Scripts/World/FlickerLight.cs` | Fire flicker on a 2D light. Its `Brightness` property lets the Pyre dim and relight without fighting the flicker. |

### Safety nets

| Where | What it catches |
|--------|--------------|
| `PlayerRespawn` | Aldric outside the area covered by the level's tilemaps, or at a NaN position. He's brought back to his respawn point. |
| `BossEncounter` | The boss outside its arena for 1.5 s during the fight. It's put back where it started (`BossBase.ReturnTo`). |
| `Scripts/Core/Validation.cs` | `Validation.Require` in `OnValidate` warns about empty required references on scene objects (bosses, encounters, altar, ending, gates, relics, journal pages, splitting oozes). Editor only. |

### Other scripts

| Script | What it does |
|--------|--------------|
| `Scripts/Audio/SoundEffects.cs` | `SoundEffects.Play(clip)` plays a 2D sound from anywhere, scaled by the Effects volume. |
| `Scripts/Camera/CameraFollow.cs` | Smooth camera follow with `Shake()`. The camera also has URP's Pixel Perfect Camera at 320x180. |
| `Scripts/Editor/PlayerSetupTool.cs` | The menu item **Ashes of Fairglen → Set Up Player Test Scene**. It builds `Prefabs/SirAldric.prefab`, places him in the open scene, sets up the camera and adds a walled test room. |

Controls (from `Assets/Settings/InputSystem_Actions`):

| Action | Keyboard | Gamepad |
|--------|----------|---------|
| Move | WASD / Arrow keys | Left stick / D-pad |
| Dodge roll | Space | South button (A / Cross) |
| Sword attack | Left mouse / Enter | West button (X / Square) |
| Interact / read / take | E | North button (Y / Triangle) |
| Pause | Esc | Start |
| Performance stats | F3 | |

You can tune speed, acceleration, and roll distance and timing on the **PlayerController** component in the Inspector, and damage, reach, swing speed and hit feel on **PlayerSwordAttack**. With Sir Aldric selected, the red circle in the Scene view shows the sword's reach.

Sword upgrades are an idea for Tamsin's forge. The 0x72 pack also has `weapon_knight_sword` and `weapon_golden_sword`, so an upgrade only needs to swap the sword sprite and raise `damage`.

### Settings already applied
- 2D gravity is 0 (Project Settings → Physics 2D), as a top-down game needs.
- `PixelArtImportSettings.cs` sets every image in `ThirdParty/` and `Art/` the first time it's imported: Sprite, 16 pixels per unit, Point filtering, no compression and no mipmaps. The Kenney UI Pack is the exception and keeps smooth filtering. Music tracks are set to stream from disk instead of loading into memory.
- Single-image files (the 0x72 frames, wisp frames, Kenney UI and our own art) each become one untrimmed sprite. Animated 0x72 characters pivot at their feet. To apply these settings again to anything imported earlier, use **Ashes of Fairglen → Reapply Pixel Art Import Settings**.
- The 2D renderer sorts by Y (Custom Axis 0,1,0), so sprites lower on the screen draw in front.
- Still to do by hand: the sprite sheets (village, Mystic Woods, winter, lanterns, Kenney UI) need **Sprite Mode: Multiple** and slicing in the Sprite Editor (Grid by Cell Size at 16x16, or 48x48 and 32x32 for the Mystic Woods characters). The 0x72 frames are already one sprite per file.
