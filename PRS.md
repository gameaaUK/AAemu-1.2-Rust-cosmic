# PR record — AAEmu/AAEmu-1.2-Rust

Reconstructed 2026-12-06 from the git history of `AAEmu/AAEmu-1.2-Rust` main at `6fb822a94` (all PRs merged up to that tip).
The upstream repo merged PRs under three conventions over time: `Merge pull request #N from <ref>` , `Merge PR #N: <title>` , and squash-merge with trailing `(#N)`.
Numbers with no record (30-32, 42-51, 53-72): during 2026-11-03..16 upstream landed batches via merge commits whose messages carry no PR number, and some numbers were consumed by PRs closed unmerged — those numbers cannot be mapped to commits from history alone.
Duplicate numbers 4 and 33 each appear twice — from the repo numbering in an early period and again after; both events are listed.
PRs #205+ may exist beyond the fetched tip; this copy of history ends at 6fb822a94.

| PR | merged | how | title | commit | PR head |
|---|---|---|---|---|---|
| 1 | 2026-10-28 | squash | feat(game): opt-in client packet body trace | `d0c0e99620` | `d0c0e99620` |
| 2 | 2026-10-28 | squash | fix(sql): install the game schema on MySQL 8.4 | `34bb31c388` | `34bb31c388` |
| 3 | 2026-10-28 | squash | feat(skills): send real buff charges and SCBuffUpdated | `b5fb239bfa` | `b5fb239bfa` |
| 4 | 2026-10-16 | merge | fix(labor): persist account labor across saves and regeneration  [title from PR head commit; merge message had none] — head ref: stsiakal/codex/rpa-02-labor-persistence | `66d11d333b` | `6b5b2a110b` |
| 4 | 2026-10-28 | squash | fix(scripts): lane live-stack builds its driver DLL and uses AAEMU_DB_USER | `f7908dbd5a` | `f7908dbd5a` |
| 5 | 2026-10-29 | squash | fix(scripts): lane.sh land/done clean up when run inside the lane | `bb745fbe67` | `bb745fbe67` |
| 6 | 2026-10-29 | squash | fix(npc): answer a slave's interaction request with the occupy skill | `84ce5dde2f` | `84ce5dde2f` |
| 7 | 2026-10-29 | squash | fix(physics): encode vehicle velocity on the client's 30/32767 scale | `067b4f4610` | `067b4f4610` |
| 8 | 2026-10-29 | squash | fix(protocol): send slave equipment items with item detail type 0 | `ec8cb14c93` | `ec8cb14c93` |
| 9 | 2026-10-29 | squash | fix(protocol): write slave body-part slots as full items in SCUnitState | `9cae23860f` | `9cae23860f` |
| 10 | 2026-10-29 | squash | fix(vehicles): keep a deck stander's world pose when the hull is replaced | `b87b655463` | `b87b655463` |
| 11 | 2026-10-29 | squash | fix(vehicles): align Farm Wagon crate points with the tractor prefab | `6bf981fcc2` | `6bf981fcc2` |
| 12 | 2026-10-29 | squash | fix(protocol): never write an item detail type the 1.2 client cannot read | `7aaeeb2104` | `7aaeeb2104` |
| 13 | 2026-10-29 | squash | fix(vehicles): tell a deck stander where it is when its hull despawns | `54c7096c05` | `54c7096c05` |
| 14 | 2026-10-29 | squash | feat(physics): run the 1.2 client cryphysics as an x86 oracle | `e720c65030` | `e720c65030` |
| 15 | 2026-10-29 | squash | fix(vehicles): keep summoned cutter hulls at the waterline | `3f3c84f843` | `3f3c84f843` |
| 16 | 2026-10-29 | squash | feat(physics): run the scenario suite on the 1.2 client oracle | `d51301e064` | `d51301e064` |
| 17 | 2026-10-20 | merge | fix(economy): keep auction lots until their result mails are delivered | `d76a7c36c0` | `226e2dae4b` |
| 17 | 2026-10-30 | squash | feat(vehicles): place ship summons with the 1.2 client search and refuse when there is no space | `1e31cd0f70` | `1e31cd0f70` |
| 18 | 2026-10-20 | merge | fix(npcs): despawn summons when their creator dies | `c998585f6b` | `738aace658` |
| 18 | 2026-10-30 | squash | fix(data): spawn the quest 869 crate the server never placed | `ba775bcc23` | `ba775bcc23` |
| 19 | 2026-10-20 | merge | fix(economy): refuse bound or non-bag trade items; craft from bag materials only | `22c1ee4d8d` | `51092555b8` |
| 19 | 2026-10-30 | squash | fix(npcs): make doodad buff areas reach the caster and end cleanly | `344b2f9438` | `344b2f9438` |
| 20 | 2026-10-20 | merge | test(testclient): add script command loaded | `0706c1ca5d` | `9d9886c600` |
| 20 | 2026-10-30 | squash | fix(skills): stop fall damage from healing | `c339db077d` | `c339db077d` |
| 21 | 2026-10-20 | merge | fix(game): require pending guild invitations, rank checks for kick/role change, team-member loot master | `ccf23e31d1` | `6353eff20a` |
| 21 | 2026-10-30 | squash | fix(skills): let players recover death-penalty experience at a priest | `bb26a57c55` | `bb26a57c55` |
| 22 | 2026-10-20 | merge | fix(skills): authority checks for client skill casts | `5b6ac9a191` | `1036fd124f` |
| 22 | 2026-10-31 | squash | fix(vehicles): match the 1.2 land summon rule and keep hull queries exact | `c8b6061d30` | `c8b6061d30` |
| 23 | 2026-10-20 | merge | fix(economy): guard bank, shop and auction requests | `787de7b832` | `ba557448e4` |
| 23 | 2026-10-31 | squash | fix(skills): bind client skill casts to server-side state | `a50c92d5e8` | `a50c92d5e8` |
| 24 | 2026-10-20 | merge | fix(vehicles): start the slave repair timer on death | `dd7c6f8b23` | `5ca3b36367` |
| 24 | 2026-10-31 | squash | fix(vehicles): store and relay turret aim from CSTurretState | `f05e7837c7` | `f05e7837c7` |
| 25 | 2026-10-31 | squash | fix(doodads): validate planting like the 1.2 client and answer refusals | `e5d2c5b9a6` | `e5d2c5b9a6` |
| 26 | 2026-10-31 | squash | fix(skills): log why an item cast stops and keep AI-less NPCs from ending aggro help | `10ce3f3e6a` | `10ce3f3e6a` |
| 27 | 2026-10-31 | squash | fix(skills): gate glider skills on the equipped glider and raise the gliding errors | `044638115c` | `044638115c` |
| 28 | 2026-10-31 | squash | fix(housing): validate house placement like the 1.2 client | `8fa1bf20a0` | `8fa1bf20a0` |
| 29 | 2026-10-31 | squash | fix(vehicles): passenger seats like the 1.2 client | `b1c6fe5ec5` | `b1c6fe5ec5` |
| 33 | 2026-11-01 | merge | fix(vehicles): correct more native attach points from the extractor  [title from PR head commit; merge message had none] — head ref: stsiakal | `0f1dbc88c2` | `df495ba884` |
| 33 | 2026-10-21 | merge | docs(porting): tidy blank line  [title from PR head commit; merge message had none] — head ref: NickMesser/fix/skill-gcd | `180b4fd1bd` | `3e0f744989` |
| 34 | 2026-11-01 | merge | Merge remote-tracking branch 'origin/main' into pr/quest-refusal  [title from PR head commit; merge message had none] — head ref: stsiakal | `33f4ba8713` | `1d91595b5f` |
| 34 | 2026-10-23 | merge | restore Old Memoria Lake tree spawns | `46319bd904` | `2c410a4c32` |
| 35 | 2026-11-01 | merge | fix(net): match the reply delay context to the connection id  [title from PR head commit; merge message had none] — head ref: stsiakal | `c572ffcc4a` | `44e4a9d720` |
| 35 | 2026-10-23 | merge | mining and shearing phase transitions | `b12a813dd1` | `b3f461b828` |
| 36 | 2026-11-01 | merge | fix(vehicles): clear the client's pending bind request on every refusal  [title from PR head commit; merge message had none] — head ref: stsiakal | `024356544d` | `ff89933302` |
| 36 | 2026-10-23 | merge | validate housing construction materials | `a98a2c5dd3` | `e20d55df68` |
| 37 | 2026-11-01 | merge | fix(skills): resolve mount rider skills by the mount_skills row the client pressed  [title from PR head commit; merge message had none] — head ref: stsiakal | `c108e112bf` | `934392466b` |
| 37 | 2026-10-23 | merge | instance Return gates and return-point data | `15decc5c83` | `9cec87789b` |
| 38 | 2026-11-02 | merge | fix(vehicles): merge vehicle brush and body bounds and cache them per model  [title from PR head commit; merge message had none] — head ref: stsiakal | `e95c5765dd` | `7fa5c8a8b2` |
| 39 | 2026-11-02 | merge | fix(scripts): keep a lane stack off the shared runtime  [title from PR head commit; merge message had none] — head ref: stsiakal | `13a3d3188f` | `53930551c9` |
| 40 | 2026-11-02 | merge | fix(skills): only follow an armed teleport and detach deck standers  [title from PR head commit; merge message had none] — head ref: stsiakal | `e081757d5e` | `a0919d0ef9` |
| 40 | 2026-10-23 | merge | NPC interaction set skill lists | `ca7039c399` | `bf18d3f5fc` |
| 41 | 2026-11-02 | merge | fix(game): invert the client cooldown-start rule  [title from PR head commit; merge message had none] — head ref: stsiakal | `9cf51e54f2` | `4505edc6ae` |
| 52 | 2026-11-08 | merge | cover the full max_height range in the u16 heightmap | `cd62958ddb` | `fef46964d7` |
| 56 | 2026-11-08 | merge | resample low-resolution heightmap nodes like the client | `a5a54b70c7` | `ac6ccaf6fe` |
| 73 | 2026-11-10 | merge | feat(cash-shop): deliver marketplace gifts to offline characters | `59749a71c6` | `3bd79ff183` |
| 74 | 2026-11-10 | merge | fix: duel challenge validation and repeat crest uploads | `1beb15ca5c` | `65f7648000` |
| 75 | 2026-11-10 | merge | feat(social): family rules and errors like the 1.2 client | `19220a5053` | `a6c39a40ed` |
| 76 | 2026-11-10 | merge | fix(social): start open conflict zones at Tension after a server start | `bd3b1cbb8f` | `0fc0ea80a4` |
| 77 | 2026-11-10 | merge | feat(skills): apply the 1.2 level damage bonus in PvE (formulas row 20) | `4db10ede68` | `52cf4af2dd` |
| 78 | 2026-11-10 | merge | feat(economy): auction deposit without buyout and per-account shop limits | `88b8c2da0f` | `84bc7e421f` |
| 79 | 2026-11-10 | merge | feat(doodad): enforce the 1.2 single-user rule on once_one_man doodads | `c9486087ad` | `91fed150d4` |
| 80 | 2026-11-10 | merge | feat(ai): NPC group formations follow their move leader and share aggro | `0c2383219b` | `9ac0cfdd1e` |
| 81 | 2026-11-10 | merge | docs(game): drop stale won't-fix TODOs and porting claims | `c2ec523cde` | `2029a2bd5e` |
| 82 | 2026-11-11 | merge | chat routing test and chat type 13 log arm (trade-cancel not included) | `f15aa3c067` | `9de832ca84` |
| 83 | 2026-11-10 | merge | feat(skills): enforce the 1.2 Peace-period PvP lockdown | `8963185120` | `1eb2f980a0` |
| 84 | 2026-11-10 | merge | fix(npcs): NPC group aggro rules 1/2 and partial group respawn (stacked on #80) | `ac2ff77f29` | `e3aa79d8b4` |
| 85 | 2026-11-10 | merge | feat(skills): apply the 1.2 archery close-range damage penalty (stacked on #77) | `d6461e4b59` | `fc64a884f3` |
| 86 | 2026-11-11 | merge | mirror the 1.2 footprint ground-unevenness check | `c3f58f5fe2` | `0c5bfcc855` |
| 87 | 2026-11-11 | merge | era-profile dungeon entry rules and one free return per ticket | `928e1ad45f` | `c2cb138afe` |
| 88 | 2026-11-11 | merge | feat(gimmick): contact hits for moving gimmicks | `d7697a92fe` | `47d93ec5ae` |
| 89 | 2026-11-11 | merge | apply the 1.2 damage multiplier by height | `bfc6137947` | `38de99f2fc` |
| 90 | 2026-11-11 | merge | let the HUD auction button work without an auctioneer | `cff3b8102b` | `fa47b4a3ca` |
| 91 | 2026-11-11 | merge | test-server Marketplace catalogue, bulk GM kits and starting-credit example | `10581005e8` | `6c0a18d18c` |
| 92 | 2026-11-11 | merge | city guards help players attacked by hostile players | `c3fa46300f` | `f5fe8c8726` |
| 93 | 2026-11-11 | merge | siege participation: side hostility, seals, non-participant removal | `2f3b0d762c` | `cb4d9007ea` |
| 94 | 2026-11-11 | merge | GM command audit fixes, verify suite and tester guide | `2caccc2959` | `43f8809470` |
| 95 | 2026-11-11 | merge | item uses of ability-less skills charge no level mana | `d93a6316ee` | `11f33c8b62` |
| 96 | 2026-11-11 | merge | order account row locks and retry the online-tracking write | `bbb377fb7e` | `3747566ee6` |
| 97 | 2026-11-11 | merge | release a clout buff when a player leaves the trigger neighbourhood | `e71684e8c7` | `186f6e4c29` |
| 98 | 2026-11-11 | merge | answer a quest start refused for being out of reach | `0628b90ba5` | `eece726238` |
| 99 | 2026-11-11 | merge | fill world quest areas to their spawner minimum | `b75829ecca` | `99285ece36` |
| 100 | 2026-11-11 | merge | keep mana regen through 0-mana item casts | `fc6b598233` | `d53ab5c0ba` |
| 101 | 2026-11-11 | merge | ground alerting walkers on the collision floor, not the navmesh | `3355348bb1` | `a9a3dd50fb` |
| 102 | 2026-11-11 | merge | stop a Hostile position area from taking its caster | `0963797c61` | `5f58ecf197` |
| 103 | 2026-11-11 | merge | fix(instances): Sharpwind arrival/revive, one-run dungeon trash and the bridge collapse | `62d83d8fa3` | `7d9de866ac` |
| 104 | 2026-11-11 | merge | fix(social): stop the team/character lock cycle that froze the server | `018b67ba54` | `0459c34a2c` |
| 105 | 2026-11-11 | merge | follow up the review notes on #97, #100, #101 and #93 | `3e8eeb70e9` | `567b39897b` |
| 106 | 2026-11-11 | merge | fix(economy): end a trade on death, teleport and distance like the 1.2 client | `059139de13` | `845931a000` |
| 107 | 2026-11-11 | merge | test(ai): connect the synthetic navmesh to the heightmap store (#101 review) | `00864d1d1e` | `f20502ca3f` |
| 108 | 2026-11-11 | merge | feat(npcs): raise the Sharpwind water through the family logic network | `7ce1bbd13b` | `e640411e94` |
| 109 | 2026-11-11 | merge | feat(quests): Quest Details Map Display range option (3.5 slider for the 1.2 client) | `64f4e73044` | `683b457d54` |
| 110 | 2026-11-17 | squash | fix(game): derive the game clock from the wall clock so restarts keep the schedule | `3c69524b44` | `3c69524b44` |
| 111 | 2026-11-17 | squash | fix(skills): measure plot child delays from the flush that sends the event (Tiger Strike leap) | `2b4d6621f4` | `2b4d6621f4` |
| 112 | 2026-11-17 | squash | feat(instances): Sharpwind scripting: event-only spawners, SphereSkill, family doodad triggers, scripted doodads | `dfd6e788ab` | `dfd6e788ab` |
| 113 | 2026-11-17 | squash | fix(vehicles): dismiss dead and left-behind mounts (tester reports 2, 3) | `c8f36c3dd8` | `c8f36c3dd8` |
| 114 | 2026-11-17 | squash | fix(economy): use the NPC interaction reach for store transactions (tester report 12) | `389f026c1e` | `389f026c1e` |
| 115 | 2026-11-17 | squash | fix(npcs): place the quest spawns the 1.2/10.x data supports | `87ee862b08` | `87ee862b08` |
| 116 | 2026-11-17 | squash | perf(ai): cache region positions per AI pass; write the divine clock with the save | `f7fb0f51e3` | `f7fb0f51e3` |
| 117 | 2026-11-17 | squash | fix(services): keep UI data saved during leave-world (quest tracker, tester report 11) | `2c56cf8892` | `2c56cf8892` |
| 118 | 2026-11-17 | squash | feat(instances): scripted spawn data for Kroloal Cradle, Burnt Castle Armory and Hadir Farm (stacked on #112, #115) | `df5ec579b7` | `df5ec579b7` |
| 119 | 2026-11-17 | squash | feat(instances): send a dungeon clear notice when the final boss dies | `f1747b02f6` | `f1747b02f6` |
| 120 | 2026-11-17 | squash | docs: document the fast game-server build loop | `fd75cc7309` | `fd75cc7309` |
| 121 | 2026-11-17 | squash | fix: repair Perinoor quest spawns and Stonehew recall | `dc04241b0b` | `dc04241b0b` |
| 122 | 2026-11-17 | squash | fix(ships): restore clipper speeds by sail position | `1038561f41` | `1038561f41` |
| 123 | 2026-11-17 | squash | Fix Windscour Savannah quest encounters and spawn density | `2faf0eb8a1` | `2faf0eb8a1` |
| 124 | 2026-11-17 | squash | Fix ghost inventory slots and persist slot repairs | `2826f67050` | `2826f67050` |
| 125 | 2026-11-17 | squash | Fix Rookborne Basin quest launches, spawns, and NPC combat | `d3c66f9230` | `d3c66f9230` |
| 126 | 2026-11-17 | squash | fix(vehicles): keep rider in world when a mount despawns | `60ecc6f93c` | `60ecc6f93c` |
| 127 | 2026-11-17 | squash | fix(game): restore Hellswamp and Sanddeep encounters | `ae32af94e9` | `ae32af94e9` |
| 128 | 2026-11-18 | squash | fix(game): repair Halcyona shrine, delivery and portal routing | `679ec4573c` | `679ec4573c` |
| 129 | 2026-11-18 | squash | Fix mate recovery, combat, travel and quest responses | `27d7237ca7` | `27d7237ca7` |
| 130 | 2026-11-18 | squash | fix(data): place eight Sarracenia for the Silent Forest daily | `56970fcc4c` | `56970fcc4c` |
| 131 | 2026-11-18 | squash | Keep housing tax mail aligned with due dates | `03ac8514f1` | `03ac8514f1` |
| 132 | 2026-11-18 | squash | Fix saving Teleport Book entries at fireplaces | `396d2e9bbf` | `396d2e9bbf` |
| 133 | 2026-11-18 | squash | fix(data): apply running speed to the Lazy Guard escort | `3b31f769e6` | `3b31f769e6` |
| 134 | 2026-11-18 | squash | test: expand Rust workspace coverage and publish line reports | `0d22179d45` | `0d22179d45` |
| 135 | 2026-11-18 | squash | Cancel overlapping sport-fishing reel plots | `ccea0f41a1` | `ccea0f41a1` |
| 136 | 2026-11-18 | squash | fix(fishing): keep owned sport fish aggro, tagging and kill credit with the owner | `9f9b75a386` | `9f9b75a386` |
| 137 | 2026-11-18 | squash | fix: replenish fishing schools and refresh fish finder markers | `80ed63cd49` | `80ed63cd49` |
| 138 | 2026-11-18 | merge | fix(housing): recheck closed zones after config reload  [title from PR head commit; merge message had none] — head ref: AAEmu/fix/siege-participant-access | `b61cfdf200` | `53333a3a7d` |
| 139 | 2026-11-18 | squash | Allow registered attackers to start guard-tower engraving | `0df199fc30` | `0df199fc30` |
| 140 | 2026-11-18 | squash | Allow eligible captains into closed castle zones to declare a siege | `c19b6997f8` | `c19b6997f8` |
| 141 | 2026-11-18 | squash | Hide unspawned schools from the fish finder | `6f6687e833` | `6f6687e833` |
| 142 | 2026-11-19 | squash | perf(ai): prewarm nearby navmesh cells in the background | `1a2d0b85bd` | `1a2d0b85bd` |
| 143 | 2026-11-19 | squash | Fix ship recall, repair, and portable harpoon casts | `584b85a15c` | `584b85a15c` |
| 144 | 2026-11-19 | squash | Fix sport fishing school auras and hooked fish movement | `e308e74614` | `e308e74614` |
| 145 | 2026-11-19 | squash | Audit repository documentation and refresh the feature backlog | `3122c12642` | `3122c12642` |
| 146 | 2026-11-19 | squash | Keep the sent mailbox updated live | `d75e0fd4b5` | `d75e0fd4b5` |
| 147 | 2026-11-19 | squash | Restore Red Dragon activation and Hasla Rift waves | `d6e4e1d80a` | `d6e4e1d80a` |
| 148 | 2026-11-19 | squash | test(skills): gate class casts against reviewed outcomes | `94bcc9e919` | `94bcc9e919` |
| 149 | 2026-11-19 | squash | fix(housing): accept the native Teleport Book record cast | `2aa8db0e93` | `2aa8db0e93` |
| 150 | 2026-11-19 | squash | Fix closed-zone eviction, reconnect logging, and level-up quest diagnostics | `d3aa38fd68` | `d3aa38fd68` |
| 151 | 2026-11-19 | squash | Fix dungeon boss signals and spawn actions | `e66989f7d9` | `e66989f7d9` |
| 152 | 2026-11-19 | squash | Fix Armory exits and duplicate coffer close | `0bbea39ca1` | `0bbea39ca1` |
| 153 | 2026-11-20 | squash | Restore Burnt Castle Armory encounters | `9f8de7f890` | `9f8de7f890` |
| 154 | 2026-11-20 | squash | fix(dungeons): play Hieronimus' entrance cinematic | `e01917937a` | `e01917937a` |
| 155 | 2026-11-21 | squash | Restore Kroloal Cradle encounters and hazards | `ff7b95d869` | `ff7b95d869` |
| 156 | 2026-11-21 | squash | Fix Burnt Castle Armory combat follow-ups | `9ba0f5bc8e` | `9ba0f5bc8e` |
| 157 | 2026-11-21 | squash | Repair Howling Abyss encounters and hazards | `98f0402845` | `98f0402845` |
| 158 | 2026-11-21 | squash | Fix Hadir Farm encounter spawns and mechanics | `77774d19ed` | `77774d19ed` |
| 159 | 2026-11-22 | squash | Fix Armory encounter movement and aggro | `33570067ad` | `33570067ad` |
| 160 | 2026-11-21 | squash | Restore Palace Cellar progression and hazards | `ee3b02022f` | `ee3b02022f` |
| 161 | 2026-11-21 | squash | Stop ship cliff climbing and restore portable harpoon aim | `cf3b215960` | `cf3b215960` |
| 162 | 2026-11-22 | squash | Preserve dungeon loot when the bag is full | `f5101f1a2a` | `f5101f1a2a` |
| 163 | 2026-11-21 | squash | Fix Sharpwind Mines encounters and powder kegs | `2e2ae222cd` | `2e2ae222cd` |
| 164 | 2026-11-21 | squash | Partition doodad phase ratio rolls so every fish school species spawns | `e3a4b37434` | `e3a4b37434` |
| 165 | 2026-11-21 | squash | Howling Abyss tester follow-up: pathing, bosses, events and Greater data | `8ed06af4e7` | `8ed06af4e7` |
| 166 | 2026-11-22 | squash | Howling Abyss follow-up 2: ledge chases, Calleil's gate, Greater pack, barrels and stale tests | `7ca1ab51aa` | `7ca1ab51aa` |
| 167 | 2026-11-22 | squash | feat(skills): show nearby casts in GM chat | `7d22f478a5` | `7d22f478a5` |
| 168 | 2026-11-22 | squash | Kroloal Cradle follow-up: mob hazards, ranged chases, level placements, cinema and squad pacing | `f044219b6c` | `f044219b6c` |
| 169 | 2026-11-22 | squash | Cradle layout, command-set pauses by data, single speed modifiers and deterministic flaky tests | `207afd83c0` | `207afd83c0` |
| 170 | 2026-11-22 | squash | Encounter registry: move dungeon id lookups into per-dungeon tables (refactor step 1) | `57c7d8a9ae` | `57c7d8a9ae` |
| 171 | 2026-11-22 | squash | Characterization tests for dungeon special cases (encounter refactor step 0) | `cb1b4d2f25` | `cb1b4d2f25` |
| 172 | 2026-11-22 | squash | Encounter hooks: move dungeon behaviour into per-dungeon modules (refactor step 2) | `a108466222` | `a108466222` |
| 173 | 2026-11-22 | squash | refactor(ai): split behavior implementations into submodules | `13c7d099ab` | `13c7d099ab` |
| 174 | 2026-11-22 | squash | Fire each gimmick skill once: fix the Sharpwind powder keg double blast | `5dfb31a34e` | `5dfb31a34e` |
| 175 | 2026-11-22 | squash | Encounter modules for open-world content special cases (refactor step 4) | `da08c99f41` | `da08c99f41` |
| 176 | 2026-11-22 | squash | fix(instances): use exterior Return gates when leaving dungeons | `df493a34ae` | `df493a34ae` |
| 177 | 2026-11-22 | squash | Split large testclient and physics files into submodules | `032cda251a` | `032cda251a` |
| 178 | 2026-11-22 | squash | refactor(vehicles): split slave management into submodules | `48a6f4a043` | `48a6f4a043` |
| 179 | 2026-11-22 | squash | Split the large social/ files into submodules | `956294cc03` | `956294cc03` |
| 180 | 2026-11-22 | squash | Split the large skills/ files into submodules | `dbfcf350fd` | `dbfcf350fd` |
| 181 | 2026-11-22 | squash | Split the large economy/ files into submodules | `04fa6faeb5` | `04fa6faeb5` |
| 182 | 2026-11-22 | squash | Split the large npcs/ files into submodules | `033fac7140` | `033fac7140` |
| 183 | 2026-11-23 | squash | test(cradle): make fire-jet timing deterministic | `8805555603` | `8805555603` |
| 184 | 2026-11-23 | squash | Split the remaining large game files into submodules | `6eebb8a564` | `6eebb8a564` |
| 185 | 2026-11-23 | squash | docs: resolve two intra-doc links broken by the module splits | `4ce42fa695` | `4ce42fa695` |
| 186 | 2026-11-23 | squash | fix(skills): let floating controllers finish falling | `bfe4e3d242` | `bfe4e3d242` |
| 187 | 2026-11-23 | squash | Apply clout payloads without an inside buff (retire 4 encounter hooks) | `52e11fa319` | `52e11fa319` |
| 188 | 2026-11-23 | squash | Inherit summoner aggro independently of spawn lifetime | `ad36492a35` | `ad36492a35` |
| 189 | 2026-11-23 | squash | Settling AI only interrupts skills it chose (fixes Hadir entrance waves) | `ec2285de88` | `ec2285de88` |
| 190 | 2026-11-23 | squash | Skill audit S1: cast timeline in CastingDelayed, unwrapped durations, delayable and cancel flags | `d45df021ea` | `d45df021ea` |
| 191 | 2026-11-23 | squash | Skill audit S2: buff removal producers, source death, exempt, tick mana | `3f6f2ebb35` | `3f6f2ebb35` |
| 192 | 2026-11-23 | squash | Skill audit S3: honor damage engage_combat and fire_proc | `9dfc896332` | `9dfc896332` |
| 193 | 2026-11-23 | squash | Doodad and quest audit fixes (r208022 client + 1.2 data), live-verified | `a79200e132` | `a79200e132` |
| 194 | 2026-11-23 | squash | Fix tower defense clock crossings and scope event notices | `cdaff9bca5` | `cdaff9bca5` |
| 195 | 2026-11-23 | squash | fix(skills): no SkillsReset when learning into an empty skillset slot | `75063a90a2` | `75063a90a2` |
| 196 | 2026-11-24 | squash | test tooling: client stress scenarios | `c07fb35cf1` | `c07fb35cf1` |
| 197 | 2026-11-23 | squash | fix(skills): a player stop ends the cast whatever its cancel flags | `cfaf5699ce` | `cfaf5699ce` |
| 198 | 2026-11-24 | squash | Client driver: r208022 perf patch set, CryPhysics physics-thread role fix, hitch tracer | `d87cdcb6f5` | `d87cdcb6f5` |
| 199 | 2026-11-29 | squash | fix(trade): amount 0 puts up the whole stack (retail bag right-click) | `82396b45ad` | `82396b45ad` |
| 200 | 2026-11-29 | squash | fix(cash-shop): send display item 0 as -1 so ordinary goods are not packages | `50c37cde4d` | `50c37cde4d` |
| 201 | 2026-11-29 | squash | fix(world): Delete keeps a still-attached child at its world position | `e7d9b3ba4b` | `e7d9b3ba4b` |
| 202 | 2026-11-30 | squash | fix(game): report and end a wedged game loop instead of hanging silently | `b8d42bfb0f` | `b8d42bfb0f` |
| 203 | 2026-11-30 | squash | fix(housing): answer CSStartInteraction (0x068) for houses with SCNpcInteractionSkillList (0x07b) | `95142aade1` | `95142aade1` |
| 204 | 2026-11-30 | squash | fix(housing): write SCHouseTaxInfo weeksWithoutPay before isAlreadyPaid (r208022 codec 0x7c40d0) | `21b6abde1d` | `21b6abde1d` |

Numbers with no merge record: 30, 31, 32, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 53, 54, 55, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71, 72

Total events recorded: 187 (covering 172 distinct PR numbers).
