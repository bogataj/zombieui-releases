# ZombieUI

A complete interface for playing [ZombieMUD](http://www.zombiemud.org) in
[Mudlet](https://www.mudlet.org) 5.1 or newer:

- **A map that draws itself** as you walk, with ZombieCity, Ravenkall and the outworld's area
  entrances already on it.
- **Walking anywhere** with `goto`, across cities, the outworld, rides and castles.
- **Runs:** rounds of monsters to kill, walked a key press at a time.
- **Cards** for your party, buffs, stats and session, gauges for hp and sp, and chat in its own
  windows.
- **Loadouts** on the number pad: attack, rebuff and heal with one key.
- Selling trips, castle chests, loot, training, spell shortcuts and much more.

ZombieUI never plays for you: everything it sends is something you asked for, while you are at
the keyboard (see `help botting` in the game).

## Install

1. Install [Mudlet](https://www.mudlet.org) 5.1 or newer, and make a profile for ZombieMUD.
2. Download **[ZombieUI.mpackage](https://github.com/bogataj/zombieui-releases/releases/latest/download/ZombieUI.mpackage)**
   and drag it onto Mudlet (or Toolbox > Package Manager > Install).
3. Log in and type **`zui setup yes`**. This sets the game settings ZombieUI reads from. Among
   them, your prompt is replaced by a data line that ZombieUI reads and hides (`prompt old` in
   the game gives yours back). It also removes Mudlet's own generic mapper and base UI, since
   ZombieUI replaces them.

**Updating:** ZombieUI checks once a day for a new version and tells you when you log in.
`zui update` installs it, and you stay logged in. Your settings, map and notes are always kept.
Before replacing the installed package, ZombieUI saves a recovery copy. If Mudlet refuses the
new installation, ZombieUI tries to restore the previous version. If a feature fails during
startup, ZombieUI names it in the console.
All versions and what changed in each are on the
[releases page](https://github.com/bogataj/zombieui-releases/releases).

## First steps

| Type | To |
|---|---|
| `zui` | see every command by topic; click one for more |
| `zmap on` | start mapping the rooms you walk into |
| `goto cs` | walk to Central Square from anywhere |
| `zmap next` | explore: walk to the nearest unexplored exit and try it |
| `zload build` | set up what your number pad fights and buffs with |
| `zrun` | list your runs, or `zrun record <name>` to make one |

The number pad walks (**8** north, **2** south and so on, **5** looks, **-** up and **+** down).
A key you have set yourself in Mudlet stays yours.

HP and SP gains scroll in green and losses in red. Bigger changes relative to your maximum HP or
SP appear in larger text. Rapid changes of the same sign are added up, and each number fades after
about two seconds. By default they move right inside the gauges. Use `zui vitals inside` or
`zui vitals outside` to set placement and `zui vitals up|down|left|right` to set direction.
Outside and up floats above the gauges. The other outside directions use a separate row below them.

## Map and exploring

ZombieMUD sends no map data, so ZombieUI reads every room from the game's text. With
`zmap on`, each room you step into from a known room is added to the map. Right-click the map
for walking there or telling the mapper where you are. The **⋯** button above it switches to
Mudlet's 3D map (and its style and angle) and opens the layout editor. In a city, the **city**
button shows the city's own plan with you on it.

- **Exploring:** `zmap next` walks to the nearest exit you haven't tried and tries it. It
  opens closed doors on the way. If a guard or lock stops you, the next press tries elsewhere.
  `zmap next blocked` shows what stopped you, and `zmap next retry` tries those again.
- **New areas** are named after their outworld entrance. `zmap entrance` lists the entrances
  you haven't mapped yet, and `zmap entrance next` walks to the nearest.
- **Room spacing** leaves more space for crowded junctions and dead ends, including in Fiends.
  A longer line can still be a single step.
- **Repairing a map** starts with `zmap repair` in a mapped room. Check the preview before
  using `zmap repair apply`. It saves a backup and applies the changes shown. A layout fix
  moves rooms. A repeated path can be merged when the turns, descriptions and exits agree.
  Each merge removes the first room number shown and carries its visits and sightings to the
  second. Saved places and runs that use the first number block the merge. A suspected false
  loop can be reopened on a known grid. Walk the two exits again to map where they lead.
  City plans, fixed layouts and areas mapped by position are skipped.
- **Cities** (ZombieCity, Ravenkall, Acir's Spire, and any other once you type `map` there) are
  laid out on the game's own city map, which the map panel shows while you are on a street.
- **Terrain grids:** areas that show a terrain window around you (ZombieCity's booths as `booth X Y`, the Castle Area,
  Corn Fields, Savannah, Darkwater, Dwarf Valley, Eldoria and more) are drawn as a grid, and
  `goto savannah 5 3` walks to a square.
- **Rooms that change:** some areas, like ZombieCity's graveyard, describe a room differently
  on every visit. They are mapped by position. `zmap vary on` marks another such area.
- **Hidden exits:** a way out a room doesn't list is mapped when you type it with a movement
  word (`enter cave`, `climb tree`, `squeeze through`). For commands such as `press opal`,
  use `zmap via <command>`. It sends the command and links where it leads. If the game shows
  no room, type `look` to place the destination.
- **Goblin Casino:** the map knows the slot bandit's jackpot chute. With mapping on,
  the landing starts its own map area. Go `up` from the landing to return to the One-eyed Cyclop.

More: `zui help map`.

## Walking and places

- `goto <place>` walks there from anywhere: by the map, across the outworld, through gates,
  doors and rides. `goto` lists your places, `goto add <name>` saves where you stand.
  Walks take another way around a guard that has stopped your character before, when there
  is one.
- **Inside an area**, double-click rooms in Mudlet's map to walk there. When the way out is
  known, click **exit** in the map header to leave the area.
- **Click the outworld map** (or a booth, Castle Area or field grid) in the panel: a left click
  walks to that square, a right click tells what is known of it, with a link to walk. A click
  on a city walks into it: ZombieCity to Central Square, other cities through their nearest gate.
  On a city's plan, a click on a place's name (Bank, Tinker, Adv.Guild...) walks into it, and a
  click elsewhere walks to the nearest street. When two buildings are as near a name, you pick
  which one it is once.
- Long walks run in brief mode and switch back to verbose when they are over (`goto brief off` walks verbose). Following a party leader puts the game in brief mode; your first step of your own after it switches verbose back on. `zstop` stops a walk.
- `goto home` and `goto castle` lead to your castle. `goto <player>` leads to a player's
  castle, and `goto <guild>` to a guild once you have saved it with `goto add <guild>`.
- `goto rides` lists the transport shops you have used. Routes take a ride when walking is far
  longer or impossible.
- `sgoto <npc>` follows your spyglass's directions to an NPC.
- `zwalk 3n2e` walks a path of your own while mapping.

More: `zui help walking`.

### Flying and under water

The map follows you into the air and under the sea, over the room or square below (above) you,
and shows how high or deep you are. A walk started from the map lands or surfaces first, going
down (up) a height at a time until you are on the ground (at the surface), however high a way
through the air left you. Planned steps check the exits at each height or depth. Falling out of the
air (your flight or form running out) stops a walk, and the map finds you by the room you land in.

- A way only the air or the sea has (Xytherix's island, west at high above its cliff) is learned
  the first time you take it, and `goto` and runs use it while you can fly or breathe there.
- Without water walking or flight, routes keep out of the water, the shallowest too: it is all
  swimming, which tires you until you sink.
- With water walking up (or a race that goes over water), routes cross water on foot. With
  flight (a race that flies, worn mechanical wings, or a spell with time left), routes over the
  outworld fly when that is shorter than walking, over water too.
- If the rest of a way needs flight or breathing you don't have now, the walk goes as far as it
  can and stops. It says what is missing, with a link to cast the spell if you know it.

## Runs

A run is a round of stops, each with the monsters to kill there. ZombieUI plans the way to each
stop from wherever you are, but walking on and fighting stay with you.

- **numpad /** walks to the next stop (**shift**: back, **ctrl** or **alt**: skip without
  walking). On arrival the stop's monsters become your kill target (`kt` attacks it), and the
  RUN card counts kills and says when the stop is clear.
- `zrun record <name>`, then walk the round: press **numpad /** at each stop, or just kill
  something there. `zrun save` keeps it.
- To build a run from sightings, try `znpc find area here is undead align evil has target`.
  Click **[preview run]** or type `zrun fromnpc` to check the stops. `zrun fromnpc ghosts`
  saves the result as a new run. Check it with `zrun info ghosts` and load it with
  `zrun load ghosts`. You can also give the filters directly with
  `zrun fromnpc ghosts area here is undead align evil has target`.
- Each matching mapped room or grid square becomes one stop, in search order. Targets count
  however many are there when you arrive. Another NPC with the same target word and a
  different room listing stays outside the search. Without a recorded target word the run uses the last
  word of the name. Saving leaves your current run in place and never overwrites a file.
  After loading, try `zrun optimize` to check for a shorter route.
- To make both versions from the same search, use `zrun fromnpc all ghosts` for every match
  and `zrun fromnpc unfam shades` for **one kill per distinct NPC in each area**.
  `zrun fromnpc unfam` previews the shorter list. You can also give the filters directly,
  as in `zrun fromnpc unfam shades is undead align evil`.
- Unfam uses the full room-list name and area as an estimate of which opponents count as
  unfamiliar. Known alternate forms count together. A name seen in two areas gets one kill in
  each. Within an area, the room with the most visits showing that NPC wins. More kills there,
  then the latest sighting, break ties. Once the planned kills are done, the run leaves any
  remaining copies alone.
- `zrun info` lists every stop with what you know of its monsters. `zrun go 3` or
  `zrun go orc` walks to a stop.
- `zrun return` walks back to your current stop after a detour or resurrection and keeps your progress there.
- `zrun info <run>` sums a run up before you take it: its areas, how many moves a round takes,
  guards on the way, every monster with exp, fight time, weakest resist and dangers, a difficulty
  once you have considered enough of them, and your own finished rounds (time, exp, deaths).
  The summary appears first, followed by the route totals and guard warnings. Warnings include
  guarded exits recorded in the run and guards you have seen stop a move.
- `zrun danger captain stun` notes what a monster does (stun, aggro, hunts, summons, poison,
  blind, hits, party) at every stop it is a target. The tags go along when you share the run.
- `zrun optional captain` marks a monster you may leave standing, such as one that is too hard
  to fight solo.
- If a guard that stopped you before stands in the way to the next stop, the first press warns
  you. Guards that let only some races or guilds through are learned per character.
- `zrun end castle` (or any place) chooses where the round ends. Once the round has finished,
  **numpad /** starts the run again at stop 1.
- `zrun chain ogres,orcs,cave` loads the first run. At each last stop, **numpad /** walks to
  stop 1 of the next run, then wraps back to the first run after the last. The chain takes
  precedence over each run's end destination. `zrun chain` shows the rotation and
  `zrun chain off` leaves the current run loaded and restores its usual ending.
- To grow a run, load it and type `zrun extend`. Then play on as when recording: **numpad /**
  makes the room you're in a stop, and what you kill is added to it. `zrun extend off` ends it.
- Change a stop from anywhere by its number: `zrun 14 note rest here`, `zrun 14 kill orc 2`.
  `zrun add bank after 3` adds a stop at a place, room number or outworld square.
- `zrun name`, `zrun notes`, `zrun copy <new>` (a variant to change) and `zrun rename <new>`.
  `zrun undo` takes back the last change (this session).
- `zrun optimize` prefers stop orders that encounter fewer known blocking guards, then fewer
  moves. Put a guard on the required kill list at its room to clear the way later in the round.
  `zrun optimize apply` takes the suggested order.
- Arriving at a stop says what its monsters do (stuns, summons...). On the way to a stop you
  cleared not long ago, you're told when, and how long its monsters took to come back before.
- After a few rounds, `zrun info` names the stops that give the least exp for their time.

More: `zrun help`.

### Necropolis

Necropolis's monsters turn up anywhere, so instead of stops a sweep walks one floor's rooms.

- `znecro 4` sweeps floor 4 (1 is the top). While a sweep is on, the run keys drive it:
  **numpad /** walks on, one room at a time, until it finds an ordinary monster. Away from
  the floor, it walks you there first. A sweep passes through rooms with named monsters.
- **shift+numpad /** backs off along the way you came, through the rooms you cleared
  (`znecro back 8` sets how far). **ctrl+numpad /** leaves the pyramid. Stand on a castle's
  square and type `znecro escape here` to have it walk you into that castle.
- Only the randomly made monsters count: the walk passes the area's own NPCs (the navigator,
  the guild masters, Vulcthay's court), and the random ones aren't stored in your NPC
  knowledge, since none of them is ever met again.
- Each monster in the room listing shows its rank and what it does. The RUN card lists who is
  after you: a monster that arrives in a puff of smoke comes back to you by magic for a while,
  however far you back off, and the card counts that time down. One that follows your trail
  can be lost by backing off. The map tints the rooms you have seen by their strongest monster.
  A room can refill 20 to 30 minutes after it loaded, so an empty room stays green only until
  it could have refilled. The card counts the floor's rooms that may have refilled by now.
- Starting a sweep puts away the loaded run. Save or cancel an open recording first.
  Loading or recording a run ends the sweep. `znecro off` stops the sweep. More: `znecro help`.

## Fighting

- **Loadouts** decide what the number pad casts: **\*** attacks, **shift+\*** opens a fight,
  **.** rebuffs, **ctrl+.** heals. Build one with `zload build`. Each reinc can have several.
  Rebuff sends the next missing buff immediately unless that spell or skill is already underway.
  Golden mantle, Radiant aegis, Golden dawn and Spellblade's ardor cover conflicting loadout
  buffs while active. Those buffs become eligible again when the stance ends.
  The builder suggests repeatable attacks, direct heals and compatible buffs for yourself.
  It also lists situational abilities for manual selection.
- **Golden Company** players can use `zload invoke all` to send `gcinvoke all` with the first
  attack in each room from **\*** (`kk`) or **shift+\*** (`ki`). To choose specific arts, type
  `zload invoke starburst, rain of stars`. This sends `gcinvoke starburst` followed by
  `gcinvoke rain of stars`. You can enter any names separated by commas. The game checks
  them. Kills and target changes in the same room leave the arts in effect. Invocation
  starts off for each loadout. Use `zload invoke off` to turn it off again.
  For example, with `zload open meteoric charge` and `zload invoke all`, **shift+\*** sends
  Meteoric charge and `gcinvoke all` together. With `zload openfirst on`, **\*** does the
  same when the charge is the first step. If a vulnerability comes first, the arts go with it.
- **Worth the cast:** `zload vuln golden spear 1M party 300k` casts a vulnerability first on
  monsters worth 1M exp or more (300k in a party), and `zload open battlecry 2M` opens only on
  the big ones. **\*** takes one step a press: vulnerability, opener, then attacks. A
  vulnerability that is tumbled, resisted or fails is cast again on the next press (twice at
  most), instead of going on without it. Smaller
  monsters skip the steps they aren't worth, and one never killed counts as big. The target
  card shows the target and next step together. The crosshair turns green while `zt on` picks the target.
  Hover a card for details. `zrun vuln never` or `zrun open 500k` changes it for one run.
  An abjurer vulnerability counts down on the status bar (amber near the end), and a line
  says when it runs out: **\*** casts it again from then.
- **Monster exp:** in a party, even a party of one, ZombieUI reads `party kills` after each kill.
  It lists what a monster is worth before your race's exp rate and unfamiliar-opponent
  bonuses. NPC lines, run stops, `zrun info` and the exp limits use that value. Before a
  monster has been in the list, they use what you usually gain for it, marked `~` or
  "gained". Only monsters usually worth at least 100,000 XP count toward detecting an exp
  event. Two qualifying kills in a row worth about twice their usual trigger "Exp event on".
  Two back at normal values end it. Smaller kills still count in your records and leave the
  streak unchanged. Event XP is kept separate from usual XP.
- **Exp estimates:** a monster you have cast KYA at but never killed shows a guess at its exp,
  marked "est" ("est 2.1M xp"). It is worked out from your own kills: how the exp of the
  monsters you have both read and killed goes with their natural stats and attacks a round.
  It needs ten such monsters. A monster stronger than all of them shows "more than" the
  strongest it outdoes ("est >31.2M xp"). `znpc` gives the likely range. Runs and exp limits
  never use an estimate.
- **Turbo spawns:** a turbo looks like any other of its kind but is worth two or more times
  the exp. ZombieUI tells you when a kill was one ("Turbo spawn: ... gave 165k exp, usually
  75k."), and a monster's exp is its usual one, never a turbo's. `znpc` counts the turbos seen.
- **Chains:** the game's own `chain` command is followed. When the game starts the next spell or
  skill of your chain, the status bar names that one, and **\*** doesn't send an opener your chain
  already started. `zui setup` turns on `set nomore on` so your chain list can be read whole.
- **Healing chains.** A targeted heal sets a game chain to repeat the same spell or skill at the
  same recipient. This works with `hl`, heal shortcuts, and direct commands such as
  `cast major heal at me` or `use attend wounds at ally`. Spells keep their `try` speed.
  A new heal with that ability replaces its existing chain. Targetless heals and one-off cures
  are skipped. Use `chain list` to see your chains or `chain remove <ability>` to remove one.
- **Spells and skills that go on:** cryokinesis, molecular agitation, Watery breath and Black
  death show while they run (in a fight in the target's place), kiru and hurl axes until their
  last hit, and the chain after each is named. In a fight **\*** asks for a second press before
  casting over a running cryokinesis or molecular agitation, which any cast or skill would end,
  or while Watery breath or Black death holds your spells (the game refuses them; a skill goes on).
  Watery breath credits your kill when the target dies immediately after your opening cast or a
  later "You smirk" message.
- **Necromancers:** your undead, dark servant and spirit show in the PARTY card with their
  health, whether they fight or are chained, and a red "surgery" when they need it. `@m` in any
  command is your minion (`cast cure undead at @m`), `zload buff unholy courage at minions`
  keeps a buff on them, and **ctrl+\*** (`zcorpse`) uses a corpse best: bone armour, surgery,
  the spirit, else your corpse action. `zload minions on` sends them in with your opening.
- **Ogre mages with parallel process:** a spell and a skill going on at once each get a chip, and
  each chip goes when its own ability ends. With `zload dual on`, **\*** sends whichever of the two isn't going.
- **Buffs on your party:** `zload buff iron will at tank` (or `at party`) keeps a buff up on
  others. The PARTY card counts down the estimated time. A grey `?` means the timer ran out and
  the buff's status is unknown. `zbuffs` shows what is due for another cast.
  The card also reads party announcements such as `{ SOP OFF 1/2 }` and `{ IW OFF (1800) }`.
  These update stacks and drops, and reported uptimes help estimate later casts on that member.
  With `zsay dropped`, ZombieUI includes the elapsed time for timed buffs it saw land and expire,
  plus the stack count after a partial drop. Dispels and upkeep effects still report the drop alone.
  Tags from `zfx tags` and shortcuts from `zshort` work here, for example `zload buff gphys tank`
  and `zload buff sop x2 tank`.
- **Sorcerer transformation:** `zload buff transformation bird` keeps you in that form: when it
  ends, or while you are in another form, **rb** casts `transformation at bird` again. A bird
  form also counts as flight when routes plan through the air.
- **Aura detection:** its list of effects is shown again below it, grouped like the BUFFS card
  (greater protection, stun protection, lesser protection, armour...) and by tag ("SOP x2"). Cast
  at a party member or your minion, it also updates the buffs shown for them. A stack whose
  landing you saw keeps its timer and gets at least 90 seconds from the scan. A stack known only
  from a scan or report gets an estimated 10 minutes from the latest reading. In a party the list
  is said with `think` (`zsay aura party here` keeps it to you).
- **Spell shortcuts:** `iw` casts iron will, `psc goblin` psychic crush at the goblin, and about
  340 more. `zshort` lists those your reinc has. `bond robes` (or `bond kyte sword`) casts bond
  of fates, and `bene shard in sword` embeds a shard with benediction of embedding.
- **Kill target:** `zt on` picks it from each room's monsters; `@t` in any command and the
  shortcuts use it. Behind a tank it follows what a party member calls ("TARGET: { orc }",
  "brawl goes at orc", "--> orc"), also for monsters listed only by their looks; `zt party off`
  stops that. `zt on` skips `servant` and numbered forms like `servant 2` while a
  necromancer's Dark servant is in the room. This applies to party calls and run targets too.
  A monster listed only by its looks learns its name when it dies in a fight, and a
  KYA teaches the word you cast it at. A KYA of a monster with a vulnerability on it (yours, or
  one you saw land: another abjurer's rune, a golden spear, shatter wards) keeps everything but its
  resistances, which it would read lowered.
- **Loot:** `zloot on` puts loot away and deals with corpses when your current combat target dies,
  even when a teammate finishes it
  (`zloot into bag`, `zloot corpse tin`, or `zloot corpse tineat` to eat the can too).
  One-hit kills can qualify through a recognized finishing attack or a personal XP award.
  Settings without a role are shared defaults. Use `zloot solo corpse tineat` for a party of one
  and `zloot tank corpse none` to skip the built-in corpse action when you lead others. Use `zloot member on` to
  enable your settings when someone else leads. `zloot help` shows how to set destinations and
  commands for each role.
  When a target dissolves into ectoplasm, `zloot into bag` picks up items from the ground into your bag.
  Your party's arrows go back to them before the loot is stowed.
- `zwarn on` highlights the start of an enemy spell or skill in the combat log and shows
  **FOE SPELL** or **FOE SKILL** in the vitals bar for your current target. Warnings can begin
  before your first hit if you open with an attack or an enemy announces it is attacking you again. Fleeting Auguries
  can reveal the name. Use `zwarn off` to turn warnings off or `zwarn help` to see your
  settings and examples for nearby monsters, muted abilities and custom phrases.
- **Telling the party:** `zsay` sets where ZombieUI says what it notices, alone and in a party:
  only to you, with `think`, or in the party. In a party your vulnerabilities (shattered wards
  and curses too), a buff of yours dropping, combat trance or berserk about to end, burning,
  being thrown or tossed out, big attack warnings, boss mechanics (stomps, breaths, adds, waves,
  shelters), interrupts and KYA go to the party, and your fatigue, bless and aura detections with
  `think`.
  `zsay vulns party think` changes one. Nothing is said while you are away from the keyboard.
- ZombieUI learns each monster's attacks, debuffs and major heals from its magic words and
  combat messages. The warning shows the likely ability, whether it may affect an area,
  the estimated time to land and observed damage when known. A monster whose only known
  spells are heals gets a dim warning.
- Pets that arrive with their owner's name stay out of the NPC list. A one-word arrival that
  could be a player stays out of targeting until identified. After this update, ZombieUI learns
  player names afresh from room listings.
- After each monster in a room listing ZombieUI writes what it knows: target word, exp, hits a
  round, how hard it hits you, least resisted type, immunities, alignment and the gold its corpse
  gave you on average (counted when the coins go from the corpse into your cash, not a bag; kills
  with a gold goblin charm on or a lucky bless are kept apart in the record). When your window
  is narrow it switches to shorter forms (`11h`, `hard 30%`) and then leaves out the last pieces,
  so the line never wraps. Click it for the monster's full record. `znpc show xp hard hits`
  chooses the pieces and their order (`znpc show all` for every piece, `none` for nothing), and
  `znpc show short` or `long` keeps one form (`znpc show auto`, the default, uses the long one when it fits).
- `znpc` takes a word of a monster's name or its target word, from anywhere (part of a word
  when no name has it whole). When several fit it lists every match, numbered, with what is known of
  each (`znpc king 2` picks the second); click one for its record.
- **Most resisted** is a ranking. `znpc find most asph` finds monsters that resist asphyxiation
  most. `znpc find immune asph` requires an explicit "immune" or "invulnerable" reading or your
  own confirmation. Those are KYA's words. If another reading shows susceptibility, the card
  shows both readings and marks the type **varies**. The room listing drops that immunity.
  A `?` marks a guessed target or a least resisted type with one reading or a tie. A tie shows
  both types and counts toward neither in run totals.
- Click **[edit]** on a record or type `znpc lexis edit`. A link fills the input line for that
  exact monster. Press Enter to apply it. Corrections marked **Yours** or `*` stay in this
  profile across reloads. New readings still accumulate. NPC shares leave your corrections
  and notes out. The edit card groups readings by origin, including observations, party
  reports, imports and guesses. **Unknown** means the origin wasn't recorded.
- `znpc lexis immune asph off` hides that immunity. Use `on` to confirm it or `auto` to use
  the readings again. `znpc lexis least phys`, `znpc lexis most asph`, `znpc lexis target lord`
  and `znpc lexis align good` work the same way with a value or `auto`. The flags `aggro`,
  `hunts` and `undead` take `on`, `off` or `auto`. Use `note -` to remove a note.
- **Clear** forgets learned data and keeps corrections. `znpc lexis clear resists asph immune`
  removes just that band. Leave off `immune` for all asphyxiation bands or use
  `znpc lexis clear resists` for all bands. Rankings are separate. `clear most asph` removes
  that type's tally, `clear least` forgets the least rankings and `clear kya` clears the
  readings together. The editor lists other fields you can clear, including `xp`, `fight`,
  `gold` (corpse), `money` (carried), `consider`, `abilities` and `damage`.
- **Start with `znpc filters`** for the filter list and examples. Try `znpc no undead exp 1m-2m`
  for monsters worth 1M to 2M XP, excluding marked undead. `no` and `not` mean the same thing.
  Checking help keeps your results available for `zrun fromnpc`.
- `znpc exp 1m-5m` (or just `znpc 1m-5m`) lists every monster you know worth that much, the most
  exp first; `10m+` and `<500k` leave one end open. `znpc least fire` lists those least resistant
  to fire, and the two go together. `znpc find` adds a word of the name: `znpc find ghost least
  mag exp 1m+`. Exp is what it gave you, else the estimate from its KYA.
- `znpc all` lists every monster you know, grouped by the area it was seen in most, to look over
  what is stored; click one for its record. `znpc areas` shows areas with NPC sightings and their
  counts. Click an area or type `znpc area <name>` to see every NPC recorded there, including ones
  seen elsewhere. `znpc area` uses your current area. Monsters named at random (Necropolis, the
  Ancient Graveyard's roaming undead and nobles) and players' ghosts are not kept.
- `znpc find guard area ZombieCity exp 1m-2m` combines a name, area and exp range. Put the NPC
  name before the filters. An area can be a unique part of its name or `here`. Double quotes let
  a name contain a filter word. Dates in area results are the last sightings in that area. Exp
  comes from the NPC record.
- `znpc gold` lists average corpse gold, richest first. Try `znpc gold 1k+ no undead`,
  `znpc gold 500-2k`, `znpc gold <500` or `znpc gold 750` for an exact amount.
  Plain kills take priority. A star in Gold marks a money luck average used when there
  are no plain kills. `znpc carried 2k+` uses the separate amount reported by KYA.
  `has gold` and `has carried` require a reading. `sort gold` and `sort carried` put missing
  amounts last. Use `znpc find "gold"` to search for the word in a name.
- Search results line up in columns. Long names end in `…` to leave space for the readings.
  Hover for the full name and summary or click for the record. Narrow windows give priority
  to the fields you filtered or sorted by. In the XP
  column, `~` marks gained XP and `est` marks an estimate.
- `znpc find is undead align evil` includes every degree of evil, including Demonic.
  `align good` includes Angelic. Use `align good,neutral` for either group, `align "very evil"`
  for one exact reading or `align unknown` for missing readings. Your corrections take priority.
  `not undead` excludes marked undead, so unmarked monsters still match. You can also use
  `is` and `not` with `aggro` and `hunts`.
- `znpc find area here seen 7d visits 3 kills 1 sort seen` checks each room separately.
  The NPC must have been seen there in the last week and on at least three visits in total,
  with at least one kill there. Combine `has room` for mapped locations with `has target`,
  `has xp` for recorded exp, `has kya` or `has abilities`. Sort by `name`, `seen`, `gold`,
  `carried` or `xp`. Gold and carried filters default to the richest first, other searches to
  highest XP. `limit 10` keeps the first ten NPCs after sorting. Use `zrun fromnpc` to
  preview a run from the latest `znpc find` or `znpc area` list.
- `znpc <monster>` shows the nearest rooms it was seen in (click one to walk there), with how
  many were there at once, how often it is there when you come by and your kills there. It
  also shows learned spells, skills and special hits, including their damage when it can be
  measured from your HP readings. Prompt, short score and monitor readings all count. Damage is
  kept in HP separately for each race you play and each set of damage protections you have up
  (ward of steel, force shield, shield of protection...), so a figure learned unprotected or in an
  earlier reinc doesn't mislead you now. It is shown with its share of your max HP now; a figure
  measured only with other protections is marked ~ and says which. Hits that take at least a
  quarter of your max HP are marked "hits hard" in room listings and runs.
  It also learns the shortest time seen between two of the same special by a monster ("again
  ≥8.0s"), only from fights where it was the one monster hitting you and nothing went unread.
  Once that rests on a few gaps, a special your target just landed counts down on the status
  bar ("charging lance ≥ 6s") until it could come again.
- The vitals bar shows fatigue when you are less than fully rested, and keeps the clock at the right edge.
  During a fight it highlights **TIRED** and worse fatigue. It also distinguishes
  **STUN ATTEMPT** from **YOU STUNNED**. A command the game refuses because you are stunned
  proves the stun: ZombieUI then sends nothing of its own until it is over, and hides those
  refusals.
- **Magic words** in casts are shown as the spell's name (`zwords off` keeps the game's).

More: `zui help fighting` and `zui help targets`.

## Selling, chests and training

- `zsell` sells your loot at ZombieCity's shops and leaves you where it finishes; `zrun sell`
  does the same and walks you back to your run, stopping if anything blocks the way. `zsell preview` shows what
  would be sent first. You choose the sources (bag, disc, mule, servant), what to protect, and
  whether to deposit at a bank or booth. When inventory is included, its loot sells first to
  make room for protected items from containers. If a transfer is too heavy, make room and
  use `zsell retry`. `zsell help` explains each option.
- `zchest open`, `zchest stash` and `zchest get` handle every chest in a castle room at once.
- At a guild trainer, `list skills` and then `train all skills` (or `study all spells`) trains
  everything to the guild's maximum.

More: `zui help selling` and `zui help chests`.

### Mastery progress

`zmastery` shows points this reboot and live usage tracking. Use `zmastery progress daggers of ice`
for the counts since the last point, recent intervals, and an estimated range once enough have
been observed. The tracker learns from your own play which spells and skills earn each mastery:
the ability you had just used when a point came is counted from then on, for every mastery it
earns. An estimate appears only when your recent intervals agree; masteries whose points come at
random show their spread instead. When a mastery is maxed, `zmastery maxed <ability>` stops
counting it, and a later point for it starts counting again. Resetting a guild's masteries in
the reset room starts its tracking again from 0, and only what comes after counts toward
estimates. Watery Breath shows casts and damage ticks separately, with estimates in casts.
`zmastery` lists the masteries of the guilds your score shows now (and your race's). Every
sorcerer mastery is gained in one faction, whichever spell uses it, and a spell's own mastery
in the spell's faction, so a sorcerer sees their faction's: Order's with a level in Order,
Chaos's with a level in Chaos, Balance's with a level in Balance and none in Order or Chaos.
A mastery that got a point this reboot is always listed. `zmastery all` lists every mastery
tracked, earlier lives' too.
`zmastery reset` clears this reboot's point summary and keeps your progress history.

## Cards and information

- **PARTY** follows joins, leaves and leaders as they happen, with each member's hp and sp.
- **BUFFS** groups your buffs and timers by type, a row each with its state on the right.
  Missing buffs from your loadout are listed first in red as down, and a line says when you
  have no greater or stun protection at all.
  Arts and Spellblade effects stop showing as active as soon as `gcstop` or `sbdispel` confirms they ended.
  Rune of attunement shows its active stack count. A notice in the main window shows how
  long each stack lasted and how many remain when it drops.
  **STATS** shows your score (read again when a buff that moves a stat goes up or down; in a
  fight, once it is over), and
  **SESSION** this session's exp, kills, deaths, the reboot and the time of day.
- The status bar puts **YOU STUNNED** in red and **TARGET STUNNED** in amber ahead of the fight
  details. **YOU STUNNED** stays until you break out of the stun, hit back (some foes fake a
  stun), die or reconnect, even when nothing is said meanwhile; a stun your inner strength, stun resistance or iron will stops shows
  only briefly as **STUN ATTEMPT**. Stun and recovery messages are highlighted in the main window.
  The bar also shows poison and scars.
- `zui layout` rearranges the cards, map and chat around the main window. A card is only as
  tall as what it shows, and the map or chat takes the rest (`zui layout fit off` to turn it off).
- On Mudlet builds with script-placeable input lines, `zui layout input dock` puts your usual
  input line directly below the game text, between the sidebars and above any bottom cards.
  Long commands wrap upward. For ZombieUI colours, use `zui layout input theme`. Switch back
  to your usual colours with `zui layout input dock`. Use `zui layout input footer` or toggle
  Mudlet's **Compact input line** to return to the full-width bottom row.

### A prompt beside your command

Both docked layouts show `>` beside the text you type once ZombieUI has read the game
prompt. Only your command goes into history. The prompt stays visible while you type.

- `zui layout prompt vitals` shows coloured HP and SP, like `[HP 842/950 SP 321/480] >`.
- `zui layout prompt [{name}] {hp}/{maxhp} >` mixes your own text with live readings.
- `zui layout prompt {#89b9ff}{sp}{reset} SP >` colours just the number.
- `zui layout prompt` shows your saved format and lists the available fields.
- `zui layout prompt reset` restores `>`. Use `zui layout prompt off` to put it back in
  the main window while keeping the input docked.

If the prompt gets too wide, it shrinks to `>`. Hover over it for the full reading.

#### Write a prompt in Lua

Open `zui user` and add a function to `user.lua`. This example turns HP red below one
third of your maximum and adds a percentage.

```lua
zui.user.prompt(function(p)
  local percent = math.floor(100 * p.hp / math.max(1, p.maxhp))
  local colour = p.hp < p.maxhp / 3 and "{#ff8888}" or "{#88dd99}"
  return colour .. percent .. "% HP{reset}  {sp}/{maxsp} SP >"
end)
```

Save the file, run `zui reload`, then choose `zui layout prompt script`. The choice
persists across restarts. `zui layout prompt reset` switches back to `>`.

The function receives a copy of the readings listed by `zui layout prompt`, using the
same lowercase names (`p.hp`, `p.maxhp`, `p.name`, etc.). Return one line of text.
Fields and colours work in it too. The function can run several times during a redraw,
so keep it quick and use it only for display. If your script tracks other values, call
`zui.user.refreshPrompt()` when they change. If the function fails, the line shows `>`
and retries on the next refresh.

More: `zui help you`.

## Exploring helpers

- `xa <thing>` tries every way of examining something (look, search, push, pull, turn...).
- `sea` searches the room, and `open doors` opens doors in all directions.
- `znotice` lists optional notices (arena, puzzles, gates, timers), and `zhl add <text>`
  highlights lines.

More: `zui help exploring`.

## When you die

ZombieUI holds still while you are a ghost: it sends nothing, and the map keeps your place.
`goto` still walks you, over water too. You're seen as alive again at your first prompt
(`zui alive` if it ever misses it).

## Sharing

`zshare export map` (or `area here`, `run <file>`, `npcs`) writes a file you can give other
players. `zshare import <file>` shows what it would add, `zshare apply` adds it, and
`zshare undo` takes it back. Only game facts are shared: never your notes or exp.

More: `zui help sharing`.

## Your data

Everything that is yours lives in `<profile>/zui_data/`: settings, map, places, runs,
loadouts, NPC knowledge and your own `user.lua`. Updates never touch it. The map that comes
with ZombieUI is added to yours, never replacing it.

## Help

Type `zui` and click a topic to choose a section. Try `zui help zrun fromnpc` for one command
or `zui help find undead` to search across topics. `zui help runs` opens the entire Runs topic.

Blue links in help open related sections. Click a yellow command example to put it in your
input line for editing. Press Enter when you're ready to send it. Commands such as
`goto help`, `zrun help` and `zsell help` show more examples. In command
syntax, replace angle-bracketed names like `<place>` with your own values and omit
square-bracketed options you do not need.
ZombieMUD has its own `map` command, so the mapper's commands are `zmap`.
