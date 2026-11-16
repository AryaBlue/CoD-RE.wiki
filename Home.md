# CoD-RE wiki

Every note in the [CoD-RE repo](https://github.com/AryaBlue/CoD-RE), by game then topic. This wiki is generated from the repo by `shared/tools/wiki.py`, so edit the notes there. The tools, headers and patches have READMEs in the repo: [WaW](https://github.com/AryaBlue/CoD-RE/blob/main/games/t4-waw/README.md), [BO1](https://github.com/AryaBlue/CoD-RE/blob/main/games/t5-bo1/README.md), [BO2](https://github.com/AryaBlue/CoD-RE/blob/main/games/t6-bo2/README.md), [BO3](https://github.com/AryaBlue/CoD-RE/blob/main/games/t7-bo3/README.md), [BO4](https://github.com/AryaBlue/CoD-RE/blob/main/games/t8-bo4/README.md), [MW2](https://github.com/AryaBlue/CoD-RE/blob/main/games/iw4-mw2/README.md), [converter](https://github.com/AryaBlue/CoD-RE/blob/main/converter/README.md).

Most of these notes were written while building E115, our own engine that loads WaW, BO1 and BO2 content, and
Reforged, the game on top of it. Those two names turn up in the text. The notes are about the stock games, not
about E115.

No game files, script bodies, decompiled listings or string tables are in any note. Where a note depends on game
script it gives our own paraphrase or pseudocode plus the script file and function, so you can check it against your
own install. `<game install>`, `<export root>` and `<scratch>` stand for your own folders.

## Evidence marks

| Mark | Meaning |
| --- | --- |
| **[V]** | verified: read in the game's own code or data (script, exe, zone), usually with the place cited |
| **[M]** | measured: observed by running something (a probe, a dump, the game) |
| **[I]** | inferred: reasoned from the above, not directly checked |
| **[U]** | unknown: not in the data we have, or not yet found |


## World at War (T4)

| Topic | Page | Title |
| --- | --- | --- |
| Zombies | [WaW later maps](WaW-later-maps) | T4 zombies: what Verrückt, Shi No Numa and Der Riese add to Nacht |
| Zombies | [WaW nacht](WaW-nacht) | Zombies: T4 Nacht der Untoten |
| Zombies | [WaW nacht ai](WaW-nacht-ai) | Zombies: T4 Nacht AI, combat and player movement |
| Zombies | [WaW nacht round flow](WaW-nacht-round-flow) | Zombies: T4 Nacht match flow and HUD |
| Zombies | [WaW nacht sounds](WaW-nacht-sounds) | Zombies: T4 Nacht sound aliases |
| Zombies | [WaW nacht weapons economy](WaW-nacht-weapons-economy) | Nacht: weapons, box, economy, damage feedback, grenades, game over |
| Zombies | [WaW verruckt entities](WaW-verruckt-entities) | Zombies: Verrückt (`nazi_zombie_asylum`) entity checklist |
| Multiplayer | [WaW tdm ffa rules](WaW-tdm-ffa-rules) | MP: T4 (WaW) Team Deathmatch and Free-for-All |
| Engine | [WaW effects sound](WaW-effects-sound) | T4 Nacht: weapon and zombie effects and sounds |
| Engine | [WaW hits damage](WaW-hits-damage) | T4 shooting: hit boxes, location damage, penetration, spread |
| Engine | [WaW pmove](WaW-pmove) | T4 player movement (pmove) from t4sp |
| Engine | [WaW viewmodel](WaW-viewmodel) | T4 viewmodel placement |

## Black Ops (T5)

| Topic | Page | Title |
| --- | --- | --- |
| Zombies | [BO1 cut content survival](BO1-cut-content-survival) | BO1 cut content - how much of each cut mode and feature still ships (survival %) |
| Zombies | [BO1 five](BO1-five) | BO1 "Five" (zombie_pentagon): elevators, thief, DEFCON pack-a-punch |
| Zombies | [BO1 kino entities](BO1-kino-entities) | Zombies: Kino der Toten (`zombie_theater`) entity checklist |
| Multiplayer | [BO1 bots](BO1-bots) | BO1 Combat Training bots: how the brain works |
| Engine | [BO1 fx layout](BO1-fx-layout) | FX: T5 (BO1) PC layout against T4 |
| Engine | [BO1 sound volume groups](BO1-sound-volume-groups) | BO1 sound alias volume groups |
| Engine | [BO1 weapon colour detail](BO1-weapon-colour-detail) | T5 weapon colour detail (`weapon_camo_neutral` and the others) |

## Black Ops II (T6)

| Topic | Page | Title |
| --- | --- | --- |
| Zombies | [BO2 actor team round count](BO2-actor-team-round-count) | T6 actor teams and the zombie round count: why Origins' giant robots don't hold the round |
| Zombies | [BO2 anims falls wallbuys](BO2-anims-falls-wallbuys) | T6 zombies: zombie anim clips, fall damage, wall-buy models |
| Zombies | [BO2 box model misses](BO2-box-model-misses) | Mystery box models left out of conversion |
| Zombies | [BO2 cut content survival](BO2-cut-content-survival) | BO2 cut content - how much of each cut mode, map and feature still ships (survival %) |
| Zombies | [BO2 cut maps and hub](BO2-cut-maps-and-hub) | Cut zombies content left in retail BO2 - BO1 maps, the hub test map and unused gametypes |
| Zombies | [BO2 round font](BO2-round-font) | BO2 zombies round number font |
| Zombies | [BO2 struct spawns](BO2-struct-spawns) | Zombies T6: perk machines, Pack-a-Punch and power from structs |
| Zombies | [BO2 zbarrier](BO2-zbarrier) | Zombies windows: T6 (BO2) zbarriers |
| Multiplayer | [BO2 bot goals](BO2-bot-goals) | T6 MP bots: where they go and how a team spreads |
| Multiplayer | [BO2 cut hacker mode](BO2-cut-hacker-mode) | Cut multiplayer gametypes left in retail BO2 - Hacker mode and the unused settings files |
| Multiplayer | [BO2 spread kick](BO2-spread-kick) | T6 MP weapon spread, view kick and gun kick (t6mp.exe) |
| Campaign | [BO2 cut strike force carrier](BO2-cut-strike-force-carrier) | Cut campaign content left in retail BO2 - Strike Force Carrier, a sixth Strike Force mission |
| Engine | [BO2 cbuf](BO2-cbuf) | T6 Zombies (Plutonium t6zm.exe) - Cbuf_AddText |
| Engine | [BO2 fx layout](BO2-fx-layout) | FX: T6 (BO2) PC layout against T5 |
| Engine | [BO2 grenade splash](BO2-grenade-splash) | BO2 grenade splash, explosion and bounce; actor repath rules |
| Engine | [BO2 movement slide fall melee](BO2-movement-slide-fall-melee) | BO2 player movement: fall damage, slick-surface sliding, melee and lunge |
| Engine | [BO2 pathnode links](BO2-pathnode-links) | T6 pathnode links: one-way links are real directed edges |
| Engine | [BO2 sound playsound](BO2-sound-playsound) | T6 Zombies (Plutonium t6zm.exe) - `playsound` and the sound-alias play path |
| Engine | [BO2 sv sendservercommand](BO2-sv-sendservercommand) | T6 Zombies (Plutonium t6zm.exe) - SV_SendServerCommand |
| Engine | [BO2 vehicles](BO2-vehicles) | T6 vehicles: the TranZit bus |
| Engine | [BO2 xbox360 symbol builds](BO2-xbox360-symbol-builds) | BO2 Xbox 360 symbol builds: getting them readable |
| Rendering | [BO2 frame walkthrough](BO2-frame-walkthrough) | T6 (BO2) - one frame, from the main loop to the pixels on screen |
| Rendering | [BO2 hero lighting](BO2-hero-lighting) | T6 viewmodel lighting: probe choice, grid SH and hero lighting |
| Rendering | [BO2 materials runtime](BO2-materials-runtime) | T6 Zombies (Plutonium t6zm.exe) - materials and images at runtime |
| Rendering | [BO2 renderer](BO2-renderer) | T6 (BO2) renderer - structs, functions, how a frame flows |
| Rendering | [BO2 reticle lens](BO2-reticle-lens) | T6 reflex/holo reticle lens (`mc_sw4_3d_reticle_dynamic`) |
| Rendering | [BO2 sky](BO2-sky) | T6 sky shader (skycubemaphdr): rotation, HDR decode, fog |
| Rendering | [BO2 techniques](BO2-techniques) | T6 (BO2) techniques, vertex formats and shader arguments |
| Rendering | [BO2 weapon camo](BO2-weapon-camo) | T6 weapon camo (pack-a-punch): what the swapped material draws |
| Scripting | [BO2 actor cmds](BO2-actor-cmds) | BO2 actor, entity and zombie built-ins: what the handlers do |
| Scripting | [BO2 builtin coverage](BO2-builtin-coverage) | BO2 server built-ins the stock zombies maps call, by call site count |
| Scripting | [BO2 builtin tables](BO2-builtin-tables) | BO2 script built-in tables (360 CoDMP) |
| Scripting | [BO2 gsc vm semantics](BO2-gsc-vm-semantics) | T6 GSC bytecode and VM semantics |
| Scripting | [BO2 vm builtin gaps](BO2-vm-builtin-gaps) | Script VM gaps: builtins the T6 zm scripts call that the VM doesn't register |
| Scripting | [BO2 vm builtin gaps player](BO2-vm-builtin-gaps-player) | Script VM gaps: player, hud, sound, fx, weapon, stats and misc builtins |

## Black Ops III (T7)

| Topic | Page | Title |
| --- | --- | --- |
| General | [BO3 assetpool offset](BO3-assetpool-offset) | Black Ops III (T7): XModel asset-pool base offset |
| General | [BO3 fastfile format](BO3-fastfile-format) | BO3 (T7) fastfile + inline GfxImage layout |
| General | [BO3 xpak format](BO3-xpak-format) | BO3 (T7) XPAK format |

## Black Ops 4 (T8)

| Topic | Page | Title |
| --- | --- | --- |
| General | [BO4 recon](BO4-recon) | BO4 (T8) recon: offline, read-only |
| General | [BO4 porting method](BO4-porting-method) | Porting a Black Ops 4 map to Black Ops 3: the method |
| Rendering | [BO4 baked lighting](BO4-baked-lighting) | BO4 (T8) baked lighting: lighting asset, GI volumes, lighting states |
| Rendering | [BO4 bloom](BO4-bloom) | BO4 (T8) bloom chain, read from shader bytecode |
| Rendering | [BO4 emissive](BO4-emissive) | BO4 (T8) emissive materials: the standard lit class, read from the shader bytecode |
| Rendering | [BO4 emissive classes](BO4-emissive-classes) | BO4 emissive materials, part 2: the non-standard classes |
| Rendering | [BO4 emissive exposure](BO4-emissive-exposure) | BO4 emissive, part 3: cb2[110].x is 1 / exposure |
| Rendering | [BO4 lighting spec](BO4-lighting-spec) | BO4 (T8) lighting, fog and tone map: read from the shader bytecode |
| Rendering | [BO4 primary lights](BO4-primary-lights) | BO4 (T8) primary lights, light exploders and lighting states (zm_escape) |
| Rendering | [BO4 sky](BO4-sky) | BO4 (T8) sky: how zm_escape's night sky is drawn |
| Rendering | [BO4 volumetric fog](BO4-volumetric-fog) | BO4 (T8) volumetric lights and fog volumes: how much lit haze each light makes |
| Assets and formats | [BO4 fastfile xmodels](BO4-fastfile-xmodels) | BO4 (T8) fastfile framing, XModels, meshes and placements (zm_escape, offline) |
| Assets and formats | [BO4 namehash](BO4-namehash) | BO4 (T8) XModel asset-name hash: spec, reference implementation, test vectors |
| World and collision | [BO4 bo3 collision gfx template](BO4-bo3-collision-gfx-template) | BO3 (T7) collision and GfxWorld layouts: the template for BO4 hand-RE |
| World and collision | [BO4 cod2map caps](BO4-cod2map-caps) | cod2map64.exe plane caps |
| World and collision | [BO4 collision decimation](BO4-collision-decimation) | Collision decimation: passes, measured results, caveats |
| World and collision | [BO4 emitter spec](BO4-emitter-spec) | BO4 extractor to BO3 shell: emitter spec |
| World and collision | [BO4 havok scope](BO4-havok-scope) | Blood of the Dead Havok to BO3 clip: feasibility |
| World and collision | [BO4 stage3 modlog](BO4-stage3-modlog) | Stage 3 GfxWorld and placements: work log |
| World and collision | [BO4 struct refs](BO4-struct-refs) | BO4 / T8 (zm_escape) Structure References |

## Modern Warfare 2 (IW4)

| Topic | Page | Title |
| --- | --- | --- |
| General | [MW2 iwi v8](MW2-iwi-v8) | IW4 (MW2) IWI version 8 images |
| General | [MW2 x64 and world](MW2-x64-and-world) | IW4 (MW2): the 2026 64-bit Steam update, loading zones, clipmap brushes |

## Advanced Warfare (S1)

| Topic | Page | Title |
| --- | --- | --- |
| Assets and formats | [AW zones](AW-zones) | Advanced Warfare (S1, PC x64) fastfile and asset layouts |

## Cross-game

| Topic | Page | Title |
| --- | --- | --- |
| General | [Shared bo1 to bo2 porting](Shared-bo1-to-bo2-porting) | Porting BO1 (T5) zombie maps to BO2 (T6): research notes |
| General | [Shared other games](Shared-other-games) | Other CoDs: what E115 could add next |
| Zombies | [Shared bo1 vs waw](Shared-bo1-vs-waw) | T5 vs T4 zombies: the framework differences |
| Zombies | [Shared dogs laststand rebuild](Shared-dogs-laststand-rebuild) | Dog rounds, last stand and barrier rebuild (t4 / t5 / t6) |
| Zombies | [Shared movement t4 t5](Shared-movement-t4-t5) | Zombies: movement and animation, T4 then T5 |
| Zombies | [Shared perk effects](Shared-perk-effects) | T5 / T6 zombies perk effects: the data-only perks |
| Multiplayer | [Shared frontend t4 t5](Shared-frontend-t4-t5) | MP front end: WaW (T4) and BO1 (T5) create-a-class, default classes and emblems |
| Multiplayer | [Shared killstreaks](Shared-killstreaks) | Killstreaks: WaW, BO1 and BO2 MP |
| Multiplayer | [Shared rules](Shared-rules) | MP rules across T4, T5 and T6 (TDM and FFA against bots) |
| Engine | [Shared audio](Shared-audio) | Sound data: T4 / T5 / T6 |
| Engine | [Shared server frame](Shared-server-frame) | Server frame: T5 / T6 |
| Rendering | [Shared glass](Shared-glass) | Breakable map glass (T5 / T6) |
| Rendering | [Shared lighting inputs](Shared-lighting-inputs) | Lighting inputs in WaW / BO1 / BO2 zones |
| Rendering | [Shared texture gaps](Shared-texture-gaps) | zonedump texture gaps: BO1 "no colour map", BO2 "no pixel data" |
| Rendering | [Shared water t4 t5](Shared-water-t4-t5) | T4 / T5 water (`wc_water`): what the lit water shader does |
| Scripting | [Shared scripting](Shared-scripting) | T4 / T5 / T6 scripting: GSC and CSC storage, format and runtime |
| Assets and formats | [Shared animation](Shared-animation) | T4 / T5 / T6 skeletal animation: XModel skeletons and XAnimParts |
| Assets and formats | [Shared assets](Shared-assets) | T4 / T5 / T6 model, material and image structs: a cross-game reference |
| Assets and formats | [Shared zonedump formats](Shared-zonedump-formats) | Zone dump file formats (E115) |
| World and collision | [Shared collision contents](Shared-collision-contents) | Collision contents in the collision glb (proposal) |
| World and collision | [Shared world](Shared-world) | T4 / T5 / T6 map world structs: a cross-game reference |

Credits for the tools and research behind these notes: [CREDITS.md](https://github.com/AryaBlue/CoD-RE/blob/main/CREDITS.md).
