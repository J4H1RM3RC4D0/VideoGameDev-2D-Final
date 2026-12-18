# Ashes of Fairglen: game design

This document covers the story, characters, relics and enemies, and the free assets the game uses. For how the game is built, see the [README](README.md) and [Systems](Systems.md).

Ashes of Fairglen is a simple top-down 2D action-adventure game set in a dark medieval fantasy world, built in Unity. A knight comes home after years at war and finds his town overrun by monsters. To cleanse it, he has to find the Vigil Candle and the blue flame, the only fire that can light it.

## Setting

The Kingdom of Varrowen is a cold northern realm of pine forests, stone villages and old churches. For centuries the Order of the Vigil, monks who keep sacred candles burning in every town, has guarded it. The light of a Vigil Candle keeps the *Underdark* sealed away. The Underdark is a realm beneath the world where demons, undead and twisted things wait.

Fairglen, the hero's birthplace, is a small town by a lake at the edge of the Ashwood Forest. Its chapel holds the oldest Vigil Candle in the kingdom, and as long as that candle burns, the Underdark stays sealed under the whole region.

## Characters

Sir Aldric Vane is the only character who speaks. The rest of the story comes from his lines, from what the player sees, and from notes and journals found in the world.

### Sir Aldric Vane, *the Knight* (player character)
Aldric is a knight of the King's army who left Fairglen as a teenager to fight in the Border Wars. Ten years later the wars are over and he rides home. He is a hard, quiet man, worn down by war, and he thinks of Fairglen as the one good thing he fought to protect. He carries his father's sword, Oathkeeper. He grew up hearing the old tales of the Vigil, so he knows what has to be done.

### Brother Oswin, *the Hollow Priest* (main antagonist, boss)
Oswin was once the head Keeper of Fairglen's chapel and Aldric's mentor when he was a boy. He became obsessed with the Underdark and believed he could control it, while a demon's whispers secretly corrupted him. He snuffed out the Vigil Candle himself and opened the seal. Oswin never speaks. The player learns his story from torn journal pages found throughout the game, which trace his slow slide into madness.

### Malgreth, the Ash Sovereign, *the Demon Lord* (final boss)
Malgreth is an ancient demon from the Underdark who whispered to Oswin for years. He wants Fairglen as the first foothold for an invasion of Varrowen.

### Supporting characters (non-speaking)
- The Lantern Wisp is a small, friendly spirit of the old candle's light. It follows Aldric and lights dark areas, which also makes it a gameplay mechanic.
- Old Tamsin, Fairglen's dwarf blacksmith, is found alive and hiding in the ruined forge. She doesn't talk. Her forge is the upgrade station where Aldric improves his gear.

## The two sacred relics

Restoring the Vigil and cleansing Fairglen takes two things.

### 1. The Vigil Candle
This is the sacred candle from Fairglen's chapel. When Oswin snuffed it, monsters carried it off. The demons fear it but can't destroy it, so they chained it deep in the Drowned Catacombs beneath the chapel.

### 2. The Azure Flame (the blue flame)
Ordinary fire can't light a Vigil Candle; only the Azure Flame can. It is a cold blue fire said to have been born from the first star to fall on Varrowen, and it burns in the Shrine of the Pale Pyre, the oldest and deepest crypt at the very bottom of the catacombs. The first Keepers built Fairglen's chapel directly above it for that reason. While it burns, the dark can never take everything. The old rite says that if the Flame ever dies, only the Vigil Candle can light it again, carried down to the Pyre inside the Ember Lantern that the Keepers left in their tombs.

## Story

### Act I: The Ruined Town (tutorial)
At dusk Sir Aldric rides out of the Ashwood toward Fairglen and sees smoke. The gate is smashed and the houses are burned, and zombies, imps and turned townsfolk crawl through the streets. The chapel's light, which could be seen for miles when he was a boy, has gone out.

This level teaches movement, combat and exploration as Aldric fights through the streets. He frees Old Tamsin at the forge, and the Lantern Wisp rises from the ashes of the chapel and starts to follow him. In the chapel he finds the candle stand empty and the first of Oswin's journal pages, which reveal that Oswin put out the candle himself.

> *"Oswin... what have you done? The candle is down in the catacombs, and the only fire that can light it burns beneath them. If Oswin means to put it out, I have to reach the Pyre first."*

Boss: *The Gravewarden*, a giant zombie made from the bodies of the town's fallen guards. Beating it opens the chapel doors and the stairs down to the catacombs.

### Act II: The Drowned Catacombs (both relics, and Brother Oswin)
Aldric goes down beneath the chapel into flooded crypts full of skeletons, oozes and lesser demons. Ritual circles and more of Oswin's journal pages show how far he fell. The act has three parts, each deeper than the last:

1. The Flooded Crypts: the Vigil Candle lies chained in a crypt, guarded by a pack of undead that ambush Aldric instead of a boss. Even unlit, the candle gives off a faint warmth that weakens nearby monsters.
2. The Keepers' Tombs: the Ember Lantern rests, cold and unlit, on the tomb of the first Keeper. The Vigil Candle fits inside it, as the rite describes.
3. The Shrine of the Pale Pyre: the deepest crypt, where the Azure Flame burns cold and blue. Brother Oswin, now the Hollow Priest, waits there. He came down to put out the last flame that could undo his work.

Boss: *The Hollow Priest (Brother Oswin)*. He keeps his distance and throws pale stolen fire, which Aldric can strike back at him. Again and again he tries to drink the Pyre dry to heal himself, and Aldric has to break the spell. When he falls, the Pyre he drained dies with him and the shrine goes dark.

Rewards: the Vigil Candle and the Ember Lantern. With both, Aldric lights the Azure Flame again.

The ending in this version of the game: after Oswin falls, Aldric walks up to the cold Pyre. If he carries both the Vigil Candle and the Ember Lantern, he presses E to set the candle's flame to the stone. Blue fire bursts out, the shrine's light returns, and his own light turns blue. A few seconds later the game fades to the epilogue, where the Azure Flame's light reaches the chapel above and the dark draws back from Fairglen. A last line hints that Malgreth felt it too, which leaves the Final Vigil for later. If Aldric is missing a relic, he says what he still needs, but in normal play he always has both, because the shrine door only opens once he has the lantern.

### Act III: The Final Vigil (return to Fairglen), *planned, not in this version*
> Scope note: to finish on time, the playable game ends after Act II. Act III and Malgreth are the planned sequel and are kept here as design only. The project has no Act III scene.

Aldric comes home to find Fairglen sinking into the Underdark. The chapel has become a demonic citadel, and Malgreth, the Ash Sovereign, is crawling out of the broken seal. Aldric fights through the corrupted town one last time.

Final boss: *Malgreth, the Ash Sovereign*, a multi-phase fight. In the last phase Aldric has to reach the altar and light the Vigil Candle with the Azure Flame while Malgreth tries to stop him.

When the candle catches, a wave of blue-white light sweeps across Fairglen and burns away every demon and shadow. Malgreth is dragged back into the Underdark, the seal closes, and the game ends.

> *"Some fires keep the dark away. This one brought me home."*

## Core gameplay loop (draft)

1. Explore a top-down 2D area, moving freely in any direction.
2. Fight monsters with sword attacks, a dodge or roll, and a shield block.
3. Find keys, Oswin's journal pages and upgrade materials.
4. Beat the area boss to get a story item.
5. Upgrade gear at Tamsin's forge.
6. Bring the Vigil Candle and the Azure Flame together to cleanse Fairglen.

## Enemies

| Enemy | Area | Behavior | Sprite (0x72 DungeonTileset II unless noted) |
|-------|------|----------|------|
| Zombie (turned villager) | Town (Acts I, III) | Slow, hurts on touch | Tiny zombie |
| Imp | Town / Chapel (Acts I, III) | Fast, leaping lunges | Imp |
| Skeleton | Town and Catacombs | Steady lunges | Skeleton |
| Bog Ooze | Catacombs (Act II) | Slow, splits on death | Swampy / muddy |
| Lesser Demon | Catacombs and Chapel (Acts II, III) | Charges at the player | Chort / Wogol |

## Bosses

| Act | Boss | Sprite (0x72 DungeonTileset II) |
|-----|------|------|
| I | The Gravewarden | Big zombie |
| II | The Hollow Priest (Brother Oswin) | Necromancer |
| III | Malgreth, the Ash Sovereign (planned, not in this version) | Big demon |

## Themes
- Home and belonging: coming back to a place that no longer exists the way you remember it.
- Light against darkness, with faith, hope and memory as the weapons.
- Corruption: Oswin's fall, told entirely through what he left behind.

## Free assets (Unity)

All of these are free, and all of them are already downloaded into `Assets/ThirdParty/` (see [Systems: Unity project setup](Systems.md#unity-project-setup)). The main art pack is 16x16 pixel art, so the game uses 16 pixels per unit.

### Characters, enemies and dungeon tiles
| Asset | Used for | License |
|-------|----------|---------|
| [DungeonTileset II by 0x72](https://0x72.itch.io/dungeontileset-ii) | The core art pack: Aldric (knight), Tamsin (dwarf), Oswin (necromancer), Malgreth (big demon), every boss and most enemies, plus catacomb, chapel and shrine tiles, chests, potions and weapons | CC0. Free for anything, no credit needed. |

### Environments
| Asset | Used for | License |
|-------|----------|---------|
| [Village Top Down by Pixeljad](https://pixeljad.itch.io/villagetd) | Fairglen town (Acts I and III). It has a night version for the dusk setting. | CC BY-ND 4.0. Credit "Pixeljad" and don't edit the art. |
| [DungeonTileset II by 0x72](https://0x72.itch.io/dungeontileset-ii) (floor and wall tiles) | The Drowned Catacombs and the Shrine of the Pale Pyre (Act II) | CC0 |
| [Mystic Woods by Game Endeavor](https://game-endeavor.itch.io/mystic-woods) | Not used since the act merge (it was for the Ashwood Forest) | The free version is non-commercial only. |
| [Winter Tiles by Gherwit](https://gherwit.itch.io/winter-tiles) | Not used since the act merge (it was for Greyspire Mountain) | Free, commercial OK, editing OK. |

### Relics, light and effects
| Asset | Used for | License |
|-------|----------|---------|
| [Pixel Art Candle Flames by apicici](https://apicici.itch.io/pixel-art-candle-flames) | The Vigil Candle flame and the Azure Flame (recolored blue) | CC0 |
| Custom sprite made for this project (`Assets/Art/Items/VigilCandle.png`) | The Vigil Candle body. The flame animation goes on top of it. | Ours |
| [Free Pixel Art Lantern Pack by karsiori](https://karsiori.itch.io/free-pixel-art-lantern-pack) | The Ember Lantern, plus lamp posts for the town | CC0 |
| [Fire Wisp by Ramen](https://ramenphysics22.itch.io/fire-wisp) | The Lantern Wisp | Free. License not stated; credit the author. |
| Unity URP 2D Lights (built into Unity) | Glow from the candle, lantern, wisp and torches, and the dark catacombs | Built-in |

### UI and fonts
| Asset | Used for | License |
|-------|----------|---------|
| [Fantasy UI Borders by Kenney](https://kenney-assets.itch.io/fantasy-ui-borders) | Dialogue box, journal pages, menus | CC0 |
| [UI Pack by Kenney](https://www.kenney.nl/assets/ui-pack) | Buttons, health bar, sliders | CC0 |
| [Kenney Fonts](https://kenney.nl/assets/kenney-fonts) | Pixel fonts for all text | CC0 |

### Audio
| Asset | Used for | License |
|-------|----------|---------|
| [Minifantasy Dungeon Audio Pack by Leohpaz](https://leohpaz.itch.io/minifantasy-dungeon-sfx-pack) | Sword hits, footsteps, doors, chests and deaths, plus 2 music tracks | Free, commercial OK. Don't redistribute. |

### Story changes made to fit free assets
| Originally | Problem | Changed to |
|-----------|---------|-----------|
| *The Bloated Maw* (giant worm boss, Act II) | No free top-down worm boss matched the art style | It became the Crypt Ogre, which was later cut in the act merge (see below). |
| Drowned Spirits (catacombs) | No free top-down ghost in a matching style | Bog Oozes (0x72 swampy and muddy) |
| Candle body (robertoanta pack) | That pack turned out to be paid | We drew our own 16x16 candle. |
| Hollow Monks (Oswin's followers) | No free matching monk or cultist sprite | Lesser Demons (0x72 chort and wogol) |
| Free blue flame sprite | The only blue fire pack costs money ($0.07 minimum) | Use the CC0 candle flame tinted blue in Unity, with a blue 2D light. |
| Tamsin (human blacksmith) | The free blacksmith NPC is 32x32 and wouldn't match the 16x16 art | Tamsin is now a dwarf (0x72 dwarf sprite). |

### Story changes made for time (4 acts to 3)
| Before | After |
|--------|-------|
| Act II: Drowned Catacombs (candle, Crypt Ogre boss), then Act III: Ashwood Forest and Greyspire Mountain (lantern, flame, Oswin boss) | A single Act II in the Drowned Catacombs holds the candle, the lantern and the flame, and Oswin is the boss. |
| The Shrine of the Pale Pyre was on top of Greyspire Mountain | The Shrine is the deepest crypt under the chapel, and the chapel was built over it. |
| The Ember Lantern was in a hermitage in the Ashwood | The Ember Lantern rests in the Keepers' Tombs in the catacombs |
| The Crypt Ogre boss | Cut. An ambush of regular enemies guards the candle. |
| Forest and mountain enemies (goblins, slimes, ice zombies) | Cut |
| Act IV: The Final Vigil | Now Act III, unchanged |
| Act III: The Final Vigil (Malgreth) | Cut from this version. The game ends when Aldric beats Oswin and lights the Azure Flame with the Vigil Candle and the Ember Lantern, followed by an epilogue and credits. |
| Aldric takes the Azure Flame away in the lantern | He relights it instead. The Pyre goes dark when Oswin falls, and lighting it with both relics is the last thing the player does. |

### Notes
- DungeonTileset II has idle and run animations but no attack or death animations. Attacks use a sword-swing sprite, hits use a white flash, and deaths use a fade or a puff effect.
- The credits screen has to credit Pixeljad (required) and the Fire Wisp author at minimum. Crediting the rest is good practice.
- Mystic Woods and Winter Tiles are still in `Assets/ThirdParty/`, but nothing uses them now. Deleting them would shrink the project and remove the only non-commercial license.
