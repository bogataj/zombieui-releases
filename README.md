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

The monster health gauge reads the scan numbered `1` for your target. Setup checks
`autoscan` and turns the numbers on if needed. If you ran an earlier setup, check
`autoscan` and type `autoscan numbers` only if you see `Show numbers: no`.

### Updating

ZombieUI checks once a day for a new version and tells you when you log in.
`zui update check` checks now. Use `zui update off` or `zui update on` to change the daily check.
`zui update` installs the latest version and keeps your settings, map and notes.
If you disconnect, die or reload before installation begins, type `zui update` again when ready.

Before replacing the installed package, ZombieUI saves a recovery copy. If Mudlet refuses the
new installation, ZombieUI tries to restore the previous version. If recovery fails, the
console shows which file to drag onto Mudlet. If a feature fails during startup, ZombieUI
names it in the console.
All versions and what changed in each are on the
[releases page](https://github.com/bogataj/zombieui-releases/releases).

## First steps

| Type | To |
|---|---|
| `zhelp` | browse topics and click a section to read it |
| `zhelp loadout` | see the loadout keys and editing examples |
| `zmap on` | start mapping the rooms you walk into |
| `goto cs` | walk to Central Square from anywhere |
| `zmap next` | explore: walk to the nearest unexplored exit and try it |
| `zload build` | set up what your number pad fights and buffs with |
| `zrun` | list your runs, or `zrun record <name>` to make one |

The number pad works once you're in the game. **8** walks north, **2** south, **-** up and
**+** down. **5** looks and **0** shows your score. Use `zui keys` to see the bindings,
including keys your Mudlet profile handles and any that are unbound. If you change a key in
Mudlet, save the profile and use `zui reload` to pick up the change.

HP and SP gains scroll in green and losses in red. Bigger changes relative to your maximum HP or
SP appear in larger text. Rapid changes of the same sign are added up, and each number fades after
about two seconds. By default they move right inside the gauges. Use `zui vitals inside` or
`zui vitals outside` to set placement and `zui vitals up|down|left|right` to set direction.
Outside and up floats above the gauges. The other outside directions use a separate row below them.

## Map and exploring

ZombieMUD sends no map data, so ZombieUI reads every room from the game's text. With
`zmap on`, each room you step into from a known room is added to the map. Right-click the map
for walking there or telling the mapper where you are. The **⋯** button above it switches to
Mudlet's 3D map (and its style and angle) and opens the layout editor. On a narrow map,
**⋯** also holds the controls that no longer fit beside the title. In a city, the **city**
button shows the city's own plan with you on it.

- **Map zoom** fits the visible floor in 2D and keeps your marker in view as you walk.
  Large floors show the rooms around you. If you use the mouse wheel, that zoom lasts
  until you leave the area. Click **◎** or type `zmap center` to fit the map sooner.
- **The outworld map** wraps at each edge. You can click a square on the opposite
  side to walk there. Routes, entrance distances and landmark directions can all
  take the shorter way across an edge.
- **Exploring:** `zmap next` walks to the nearest exit you haven't tried and tries it. It
  opens closed doors on the way. If a guard or lock stops you, the next press tries elsewhere.
  `zmap next blocked` shows what stopped you, and `zmap next retry` tries those again.
- **New areas** are named after their outworld entrance. `zmap entrance` lists up to 20
  unmapped entrances, and `zmap entrance next` walks to the nearest.
  `zmap entrance all` groups unmapped, mapped and skipped entrances. Click a name to walk
  there. An asterisk marks an unnamed entrance shown by its mapped area. Each group is
  ordered by straight-line distance from the outworld square shown, or by name when
  no reference square is known. The walking route can be longer.
  Use `zmap entrance X,Y <name>` to name one and `zmap entrance clear X,Y` to remove its name.
- **Room spacing** leaves more space for crowded junctions and dead ends, including in Fiends.
  In Stonemen Village, the paths to the trolls and Ffor's gate have room to pass each other.
  A longer line can still be a single step.
- **Repairing a map** starts with `zmap repair` in a mapped room. Check the preview before
  using `zmap repair apply`. It saves a backup and applies the changes shown. A layout fix
  can straighten several exits by moving a crowded branch of rooms together, even where
  stairs skip a level on the map.
  It can also widen a loop of streets to make room for buildings inside it.
  The preview lists any dead ends that stay in place but need a correction to their recorded position.
  If no repair is safe, the preview lists up to four conflicts with room numbers. A single
  crooked exit can cross several others. Rooms marked fixed include gateways, rooms with
  command exits and rooms you may have moved by hand.
  In Maestar, the pier ladder leads down to the frozen sea. A repair can move
  the ice and connected inlets below the pier while keeping room numbers and exits.
  In Mangroves, explore new whirlpools in verbose mode. In brief, the vortex title
  only confirms a known step. In the seven-way whirlpool near the cliffs, northeast
  leads to a pool southeast of you. If the route back to the cliffs appears twice,
  check the preview for six pairs and a one-way shortcut. A sideways step underwater
  can also surface in a whirlpool. The way back stays on the surface.
  The islands and slopes have separate levels above the channels. Explore the root
  paths before entering the hidden chambers. Their compass exits lead back to the
  paths. The long lines northwest onto the western basalt and north off the northern
  slopes each take one step. On the eastern basalt, southeast can land due south.
  Check the four exits by the charred tree before merging.
  Repair can separate the two northern dive sites, place caves below three diving
  levels and merge repeated rooms at the root crossing, the channel bend and the
  northern slopes. In the submerged tunnel, one east or west step joins the two
  branches of the fork.
  In Barbarian Village, the repair can shift the village one square north to make room
  for the two forge chambers drawn below the southern wall.
  In Revelstone, if the High Lord's chamber shows the exits of the Close, check the
  preview for three duplicate chambers and the room names along the hall.
  In Tyrir, the streets leave room for the castle. If a second main hall appears,
  check the preview for duplicates along the route back to the gates. The east and
  west reception halls stay separate.
  A repeated path can be merged when the turns, descriptions and exits agree.
  Each merge removes the first room number shown and carries its visits and sightings to the
  second. Saved places and runs that use the first number block the merge. A suspected false
  loop can be reopened on a known grid. Walk the two exits again to map where they lead.
  City plans, fixed layouts and areas mapped by position are skipped.
- **Cities** (ZombieCity, Ravenkall, Acir's Spire, and any other once you type `map` there) are
  laid out on the game's own city map, which the map panel shows while you are on a street.
  In Ravenkall's sewers, if an invisible force throws you back and the same room and exits
  appear again, your map marker stays put.
- **Terrain grids:** areas that show a terrain window around you (ZombieCity's booths as `booth X Y`, the Castle Area,
  Corn Fields, Savannah, Darkwater, Dwarf Valley, Eldoria and more) are drawn as a grid, and
  `goto savannah 5 3` walks to a square. When following a party, type `look` to check your
  position against the terrain. If several squares look alike, the map waits for more clues.
- **Neckbreaker Desert, Shadizar and Arrakis** are on the starter map. Some paths
  skip a square or take a different route back. In the torchlit hallway on Arrakis,
  type `push wall` to cross the hidden passage.
- **Fedaykin Barracks** has a 44-square grid. Use `goto fedaykins 2 9` to reach
  the entrance square inside the barracks. From Neckbreaker Desert the route crosses
  the portal to Arrakis, a waterless desert. Guards may block the way.
  Older barracks rooms stay in a separate legacy area.
- **Local map** shows your trail in an uncharted field or after following between unknown rooms.
  The first position is `0, 0`. The numbers increase east and south. `*` marks you and `?`
  marks a step where you haven't seen the terrain. After a step without a direction, type
  `look` to line up the terrain again. If it can't be matched, a fresh trail starts there.
  Local offsets last for the visit and can't be used for routes.
- **Rooms that change:** some areas, like ZombieCity's graveyard, describe a room differently
  on every visit. They are mapped by position. `zmap vary on` marks another such area.
- If a bridge or gate opens or closes, type `look` to refresh the exits. The map keeps
  the saved connection while the exit is hidden.
- **Hidden exits:** a way out a room doesn't list is mapped when you type it with a movement
  word (`enter cave`, `climb tree`, `squeeze through`). For commands such as `press opal`,
  use `zmap via press opal` the first time. It sends the command and links where it leads.
  If the game shows no room, type `look` to place the destination. On later visits,
  typing `press opal` follows the link saved in the room you leave.
- **Maestar** – Once the passage to Dirke is mapped, walks search the food storage
  before entering. If entry fails, the walk stops there. Existing runs need no extra stop.
- **Kingdom of Fire** – Use `zmap via swing liana` the first time you swing to the
  northern tree. Both branches stay on the same level. In the crypt, the upper
  corridor takes two steps between junctions and the lower route takes four.
  The longer lines on the upper route leave room for the mausoleum.
  At the lava river, `zmap via cross river` attempts the crossing. The lava can kill.
  On the return, `cross river` takes you back to the original bank on the map
  even when the game shows only its short name.
- **Village gate and forest path** – Use `zmap via say friend` at the steel gate.
  The dwarf pushes you through, so skip the extra northeast step. At the bend outside
  the wall, `zmap via follow path` leads southeast into the forest. Both crossings
  stay on the road's level. If an older map puts either one upstairs, walk back once
  to confirm the return and use `zmap repair` to preview the correction.
- **Goblin Casino:** the map knows the slot bandit's jackpot chute. With mapping on,
  the landing starts its own map area. Go `up` from the landing to return to the One-eyed Cyclop.

More: `zhelp map`.

## Walking and places

- `goto <place>` walks there from anywhere: by the map, across the outworld, through gates,
  doors and rides. `goto` lists your places, `goto add <name>` saves where you stand.
  Walks take another way around a guard that has stopped your character before, when there
  is one.
- `goto then bank (enter)(portal)` waits for the map to confirm you're at bank before
  sending `enter` and `portal`. If every command shows a room and the walk ends at a different
  known location, bank moves there and the commands are cleared. Use `goto then bank` to clear them yourself.
- **Inside an area**, double-click rooms in Mudlet's map to walk there. When the way out is
  known, click **exit** in the map header to leave the area.
- `zmap find <text>` lists rooms by name. `zgo <name>` walks to a single match.
  If several rooms match, click one or use its number, for example `zgo #42`.
- **Click the outworld map** (or a booth, Castle Area or charted field grid) in the panel. A left click
  walks to that square, a right click tells what is known of it, with a link to walk. A click
  on a city walks into it: ZombieCity to Central Square, other cities through their nearest gate.
  On a city plan, click a name such as Bank, Tinker or Adv.Guild to walk into the building.
  If several doors are equally close, pick the building once. The map remembers your choice.
  If the map has no known door for that name, you stay where you are. Click a street to walk there.
- On short, known stretches, `goto` and runs send up to four direction commands together
  and show one prompt at the end of the group.
  At an ordinary mapped door, the walk sends `open` and the crossing together even if the
  door was open last time. If you type `zstop` or something blocks the way, moves already
  sent can still go through.
- In Eldoria, `goto` and runs say the word at a locked gate and wait for the click
  before opening it. Closed gates only need opening. The Verdant Grove entrance
  needs the enchanted branch if locked.
  Once you have mapped both legs of the rune portal, the walk uses the runes on
  the way to Arcane Echoes. It stops for the guardian or an activation it cannot
  verify. Clear the guardian or wait for the portal to go dark, then use `look`
  and repeat your walk.
- On the mapped route into Varalor, the walk asks for a flute on the southern shore,
  picks it up and plays it at the mushroom patch. It checks where you landed with
  `look` before heading into the village.
- Long walks switch to brief mode and restore verbose mode afterwards if you started in verbose.
  `goto brief off` disables this for ordinary walks. Following a party leader puts the game in brief mode.
  Your first step of your own after it switches verbose back on. `zstop` stops a walk.
- `goto home` and `goto castle` lead to your castle. `goto <player>` leads to a player's castle.
- `goto guilds` lists main guilds, common subguilds and subguilds for your current race.
  You can still use any saved name directly. Choose a main guild or type
  `goto guilds cleric` to see its specializations. Click a saved destination to walk there,
  or use its full name, such as `goto Order of Light`. Use `goto info Order of Light` to
  preview the route. An **Approach** stops short of the hall and shows how to continue.
- Save a hall or entrance on your own map with `goto add Masters of Melee`.
  Both `goto Masters of Melee` and `goto melee` use that place. If you reach a hall
  beyond a saved approach, use `goto add` with its name again to update the destination.
- `goto rides` lists the transport shops you have used. Routes take a ride when walking is far
  longer or impossible. A random ride continues from the actual landing. At Mariner's Grief
  one landing needs a water crossing even if the others have a dry route.
- `sgoto <npc>` follows your spyglass's directions to an NPC.
- `zwalk 3n2e` walks a path of your own while mapping. Use positive counts for directions,
  up to 10,000 steps per written path.

More: `zhelp walking`.

### Flying and under water

The map follows you into the air and under the sea, over the room or square below (above) you,
and shows how high or deep you are. A walk started from the map lands or surfaces first, going
down (up) a height at a time until you are on the ground (at the surface), however high a way
through the air left you. Planned steps check the exits at each height or depth. Falling out of the
air (your flight or form running out) stops a walk, and the map finds you by the room you land in.

- A way only the air or the sea has (Xytherix's island, west at high above its cliff) is learned
  the first time you take it, and `goto` and runs use it while you can fly or breathe there.
- A route can include a ride or castle shortcut before or after a learned crossing.
  If the ride lands somewhere random, the walk continues from your confirmed landing square.
- Without a way to stay above the water, routes avoid even the shallows.
  Use `goto <place> w` or `zrun water on` only if you are willing to swim.
  Swimming tires you until you sink.
- Water walking and Magical walking let you cross water at the surface. Flight, a flying
  race, vampire bat form, sorcerer bird form and worn mechanical wings let you cross
  the same way without taking off. They also let you use routes through the sky.
  Levitation lets you hover but cannot carry you across the sky.
- If the rest of a way needs flight or breathing you don't have now, the walk goes as far as it
  can and stops. It says what is missing and offers a link to use a known spell or take bat form.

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
- Each matching mapped room or grid square becomes one stop. For example, try `znpc 50k-200k`
  and then `zrun fromnpc hunt`. Both preview and save look for the round with the fewest
  moves and report the count. The round finishes an area before the next, goes around known
  guards where it can and starts at the entrance of the first area, counting the walk in. It
  ends at the last kill. To count the way out too, set where the run ends with `zrun end`.
  A chained run goes on to the next one, so its end never counts. `zrun optimize` does the
  same for runs you recorded. Large searches can take a while.
  Saving leaves your current run in place and never overwrites a file.
- Targets count however many are there when you arrive. Another NPC with the same target
  word and a different room listing stays outside the search. Without a recorded target
  word the run uses the last word of the name.
- To make both versions from the same search, use `zrun fromnpc all ghosts` for every match
  and `zrun fromnpc unfam shades` for **one kill per distinct NPC in each area**.
  `zrun fromnpc unfam` previews the shorter list. You can also give the filters directly,
  as in `zrun fromnpc unfam shades is undead align evil`.
- Unfam uses the full room-list name and area as an estimate of which opponents count as
  unfamiliar. Known alternate forms count together. A name seen in two areas gets one kill in
  each. Within an area, the room with the most visits showing that NPC wins. More kills there,
  then the latest sighting, break ties. Once the planned kills are done, the run leaves any
  remaining copies alone.
- `zrun info` marks your current stop and lists the targets and XP at each stop.
  The RUN card marks a target word shared with a follower. The monster stays on
  the stop, but the run leaves that word out of `@t`. Use `look` after the follower leaves.
  Click a stop to walk there or a target for NPC details. If several NPCs share a
  target word, click a name in the list to see its record. **[x]** puts the removal
  command in your input line for confirmation. `zrun go 3` or `zrun go orc` walks to a stop.
  Stop XP excludes optional targets. `?` means unknown XP and `+?` marks a partial sum.
  `~` marks XP gained when base XP is unknown. A target without a fixed count contributes
  one kill to the minimum shown with `≥`.
- **Change the kill order** by clicking a stop's targets in `zrun info`, then clicking **↑** or
  **↓** beside an NPC. `zrun 3 order` opens the numbered list for stop 3 from anywhere.
  - `zrun 3 first healer`, `zrun 3 last captain` and `zrun 3 before mage captain` move one target.
  - `zrun 3 order healer mage captain` sets the whole order. Include each target once, even
    optional ones. Use commas between multiword names. If several NPCs share a word, use
    the displayed row numbers, for example `zrun 3 order 2 3 1`.
  - Omit the stop number for the current stop or the last stop recorded. Changes to a
    recording stay in the draft until `zrun save`. A loaded run saves each move and keeps
    kills with the right NPC. `zrun undo` reverses the last saved change.
  - The run picks the first required target still standing. You can still choose another
    target. Use `zt party off` if party calls would interfere with the order.
- `zrun return` walks back to your current stop after a detour or resurrection and keeps your progress there.
  A `goto` back to that stop also keeps your progress if you pass through the next stop on the way.
- `zrun info <run>` sums a run up before you take it: its areas, how many moves a round takes,
  guards on the way, every monster with exp, fight time, weakest resist and dangers, a difficulty
  once you have considered enough of them, and your own finished rounds (time, exp, deaths).
  The summary appears first. The route report separates moves from other commands, such as
  entering a building or revealing a target. It flags gaps in the route and guarded exits
  along the planned path.
- `zrun list` shows your average time and XP per minute side by side when space allows.
  Timing starts at stop 1. Rounds with skips still appear in your history. Only full rounds
  count toward your fastest time and averages. If XP falls between stops or either endpoint
  is missing, the round still counts for time. The XP rate uses only rounds with usable readings.
- `zrun danger captain stun` notes what a monster does (stun, aggro, roamer, hunts, summons, poison,
  blind, hits, party) at every stop it is a target. The tags go along when you share the run.
  **ROAMER** means the monster moves between rooms. It appears beside the target.
  If the monster also attacks on sight or hunts you, those actions still get a warning.
- `zrun danger captain aggro` marks the captain as aggressive for this run. At those stops,
  **numpad \*** (`kk`) uses your follow-up instead of an opener that needs surprise, such as
  Kiru or Battlecry. A configured vulnerability still comes first. Use `zrun danger captain aggro off`
  to remove the tag. A mark from `znpc captain aggro on` applies wherever you meet that NPC.
  **Shift+numpad \*** (`ki`) still requests the opener.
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
- At the current stop, `zrun kill orc` includes every orc here and refreshes the target right away.
  Use `zrun kill orc 2` for two kills or `zrun kill orc 0` to remove a target.
  On a run made from a search, each distinct orc listed here gets its own entry. If several
  kinds are here, use the full name from the room before the count.
- Change a stop from anywhere by its number: `zrun 14 note rest here`, `zrun 14 kill orc 2`.
  `zrun del stop 4` removes stop 4. `zrun del file orcs` deletes the entire saved run named `orcs`.
  `zrun add bank after 3` adds a stop at a place, room number or outworld square.
- `zrun name`, `zrun notes`, `zrun copy <new>` (a variant to change) and `zrun rename <new>`.
  `zrun undo` takes back the last change (this session).
- `zrun optimize` prefers fewer gaps in the route, then fewer known blocking guards, then
  fewer moves, including the trip to the chosen end. Gaps and random rides make the count
  an estimate. Put a guard on the required kill list at its room to clear the way later
  in the round. `zrun optimize apply` takes the suggested order for the loaded run.
- Arriving at a stop says what its monsters do (stuns, summons...). On the way to a stop you
  cleared not long ago, you're told when, and how long its monsters took to come back before.
- After a few rounds, `zrun info` names the stops that give the least exp for their time.
- **Review a run** with `zrun review` or `zrun review ghosts` for another script. The latest
  round appears with up to five previous full rounds with the same race and guilds.
  Changing loadouts or leveling up keeps the group together. Recording starts at stop 1.
  Earlier totals stay under Lifetime.
- **Rounds** opens the dated history. **Race & guilds** compares groups. Choose **Compare**
  or type `zrun review ghosts compare 3 2` for two rounds, or `zrun review ghosts compare A B`
  for two groups. **Stops** includes the way to the next stop. **Largest changes** shows
  where time went up or down alongside the kill count. **Combat** shows time fighting,
  low HP and SP, stuns and interrupted casts. Other time includes travel and recovery.

More: `zhelp zrun`.

### Necropolis

Necropolis's monsters turn up anywhere, so instead of stops a sweep walks one floor's rooms.

- `znecro 4` sweeps floor 4 (1 is the top). While a sweep is on, the run keys drive it:
  **numpad /** walks on, one room at a time, until it finds an ordinary monster. Away from
  the floor, it walks you there first. A sweep passes through rooms with named monsters.
  Changing floors ends the current round and stops its walk. `zstop` also cancels a walk
  that is waiting for earlier moves to finish.
- **shift+numpad /** backs off along the way you came, through the rooms you cleared
  (`znecro back 8` sets how far). **ctrl+numpad /** leaves the pyramid. Stand on a castle's
  square and type `znecro escape here` to have it walk you into that castle. The entry
  command waits for the saved location. If a ride ends partway there, press **ctrl+numpad /**
  again to continue from the landing.
- Only the randomly made monsters count: the walk passes the area's own NPCs (the navigator,
  the guild masters, Vulcthay's court), and the random ones aren't stored in your NPC
  knowledge, since none of them is ever met again. A target you set by hand stays selected
  when the sweep stops at a monster.
- Each monster in the room listing shows its rank and what it does. The RUN card lists who is
  after you: a monster that arrives in a puff of smoke comes back to you by magic for a while,
  however far you back off, and the card counts that time down. One that follows your trail
  can be lost by backing off. The map tints the rooms you have seen by their strongest monster.
  A room can refill 20 to 30 minutes after it loaded, so an empty room stays green only until
  it could have refilled. The card counts the floor's rooms that may have refilled by now.
- Starting a sweep puts away the loaded run. Save or cancel an open recording first.
  Loading or recording a run ends the sweep. `znecro off` stops the sweep. See `zhelp znecro`
  for more options.

## Fighting

- **Loadouts** decide what the number pad casts: **\*** attacks, **shift+\*** opens a fight,
  **.** rebuffs, **ctrl+.** heals. Build one with `zload build`. Each reinc can have several.
  `zload` shows just your active loadout, with one numbered row per buff. Use `zload unbuff 1` to remove the first buff.
  Click ↑ or ↓ in `zload` or `zload details` to move a buff one row, or type `zload move 3 1` to put buff 3 first.
  Each move saves the order for this loadout. Pressing `rb` then takes the first eligible buff in the list.
  Use `zload order priority` to restore the usual priorities and `zload order list` to follow the list again.
  Both keep the numbered rows in place.
  Use `zload details` for XP limits, chains and buff timers. Stacks show how many are up
  and how many you keep, so `1/2` means one more is needed. A `~` marks an estimated time.
  Click an ability name for details or `[?]` for in-game help.
  Use `zload sets` to switch loadouts and `zhelp zload` for keys and examples.
  Rebuff sends the next missing buff immediately unless that spell or skill is already underway.
  Golden mantle, Radiant aegis, Golden dawn and Spellblade's ardor cover conflicting loadout
  buffs while active. Those buffs become eligible again when the stance ends.
  The builder suggests repeatable attacks, direct heals and compatible buffs for yourself.
  You can also pick attacks that need specific gear, terrain or targets. Changing your own
  buffs in the builder leaves buffs assigned to other players in place.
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
  the big ones. `zload vuln 1M party any` keeps the 1M limit for solo play and lets you
  use the vulnerability on any monster in a party. **\*** takes one step per press.
  Changing targets or rooms starts a new opening. Press again when the cast finishes. A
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
- **Party targets.** You can attack, heal and protect with the same loadout. Use `zparty status`
  for the last readings in marching order, including missing HP, SP and how old the numbers are.
  Use `ps` to refresh them. For a targeted heal, `hl tank` sends it to the tank and `hl 2` to the
  player in position two. Commands and shortcuts also take `@tank` and `@p2`, for example
  `cast aura detection at @tank` or `iw @p2`. A number follows the position as the order changes.
  The tank target follows the leader. `zload tank <name>` picks one target for your commands
  and buffs without changing who leads. `zload tank none` restores the leader.
- **Party heals.** Use `gph` for Greater party heal or `lph` for Lesser party heal when you
  know them. You can keep a direct heal on `hl` and use both shortcuts. If you save a party
  heal on `hl`, use it without a name.
- **Light and Darkness.** Choose a whole number from 1 to 10 in `zload build` or use
  `zload buff darkness 10` and `zload buff light at 5`. Each spell keeps its own power.
  In a suggested loadout, `rb` skips the spell until you choose. Shortcuts need a power too.
- **Vampire.** `zvampire` shows your form, training, cloud, focus and last bite.
  Use `score` to check your form and `vmastery` to read training. After `transform bat`,
  routes count both surface crossings and flight until you change back with `transform vampire`.
  While your cloud from `beckon darkness at 10` lasts, `rb` skips ordinary Darkness.
  `focus on darkness` boosts the cloud. Moving can break focus, and `break focus`
  ends it without dismissing the cloud. `zvampire` shows pending cloud commands
  and the last confirmed reply separately. Type `bite` to use your current kill
  target (`zt`), including the target at a run stop. `bite guard` overrides it
  for that bite only. The combat display waits for a matching opponent in the
  same room. See `zhelp vampire`.
- **Samurai.** `zsamurai sync` reads the glove with `shelp`. The **BUFFS** card shows life
  and spell points in the Warglove heading. Each art has its own row. A dim bar
  shows Kenjutsu recovery. A `~` marks an estimate.
  `zsamurai` shows costs and shuriken availability. `zsamurai weapons` requests `daimyo`.
  Use `eq` to check wielding and `zsamurai detail` for both weapons, their enchantments
  and the last results of Kiru, Throw, charging and the glove arts.
  In step 3 of `zload build`, choose which arts to keep on yourself with `rb`,
  even before `shelp`. The choices are Inner Spirit (`sspirit`), Kenjutsu (`skenjutsu`)
  and Magical Walking (`smwalk`). You can also use the command or art name, as in
  `zload buff sspirit` or `zload unbuff Inner Spirit`. Saving costs no points.
  Each press of `rb` tries one due entry. `zsamurai refresh` checks all three arts in
  the order above and tries the first ready one. Charging stays on `scharge`.
  Water walking from `smwalk` lasts as long as Magical walking. If you rely on it to
  cross water, follow the glove timer. Repeated Water walking bars in the game count as one effect.
  In a Lua key, `zui.loadout.rebuffExcept({sspirit=true})` skips Spirit for one
  press and tries the next eligible buff in the usual order. The next `rb` uses
  your full loadout again.
  See `zhelp samurai` for costs and examples.
- **Shuriken.** `count shuriken` counts loose stars, including kept ones. `count all shuriken`
  includes containers. Use `count acid shuriken` for one coating or `count shuriken in bag`
  for one bag. `zsamurai ammo` shows these readings and the last type thrown. Throw can
  still draw from a belt or pack when you have zero loose stars. If it finds none,
  `zloot shuriken get` retrieves stars from your current loot container.
- **Shizen.** With your blade wielded, `shi` heals you for 150 of your own SP by default.
  `zload heal shizen 120` saves 120 SP for `shi`, `hl` and **ctrl+numpad .** in this loadout.
  Use `shi 80` or `hl 80` to spend 80 SP once. With Shizen, a number always means SP.
  `zload heal shizen` restores the 150 SP default. Extra SP above 150 give less healing per point.
- **Healing chains.** A targeted heal sets a game chain to repeat the same spell or skill at the
  same recipient. This works with `hl`, heal shortcuts, and direct commands such as
  `cast major heal at me` or `use attend wounds at ally`. Spells keep their `try` speed.
  Repeating a heal reuses its confirmed chain. Changing the recipient or speed replaces it.
  The chain keeps the player's name. Use `hl tank` again after a handover to change recipients.
  Shizen, targetless heals and one-off cures skip the chain. Use `chain list` to see your chains
  or `chain remove <ability>` to remove one.
- **Spells and skills that go on:** cryokinesis, molecular agitation, Watery breath and Black
  death show while they run (in a fight in the target's place), kiru and hurl axes until their
  last hit, and the chain after each is named. In a fight **\*** asks for a second press before
  casting over a running cryokinesis or molecular agitation, which any cast or skill would end,
  or while Watery breath or Black death holds your spells (the game refuses them; a skill goes on).
  Watery breath credits your kill when the target dies immediately after your opening cast or a
  later "You smirk" message.
- **Necromancers** can see health, chains and opponents on the PARTY card. Use `zminions details`
  for roster numbers, buffs, spirit size and the latest `scom info`, `scom stats` and `scom eq` readings.
  - `cast cure undead at @hurt` picks the worst recent injury. `@m` picks the first available
    follower. `@m2`, `@frank`, `@undead`, `@golem` and `@servant` narrow the choice. Shared names
    and missing followers are skipped. Use `look` to confirm who arrived.
  - `zload buff chain at minions` lets `rb` restore a missing chain. Use the same form for
    unholy courage, strength or power. Strength and power share a slot on ordinary undead.
  - `zminions ready` checks the group before a trip. `zload minions guard on` makes walks
    take one step at a time and stop for missing followers, broken chains or follow turned off.
    Tied followers stay behind. The guard starts off.
  - `zload minions on` opens with your servant and one ordinary undead. Choose individual
    orders with `zload minions spirit golem` or send one horde order with `zload minions horde`.
    `zload minions off` leaves those orders to you. See `zhelp zminions`.
  - Each press of **ctrl+numpad \*** (`zcorpse`) tries bone armour, surgery, feeding your spirit,
    then the current role's loot action. `zload corpse surgery spirit reserve` puts surgery first
    and keeps bodies out of the loot plan. `zload corpse default` restores the usual order.
    Use `zcorpse status` to check the next action and observed crafting progress. `zhelp zcorpse`
    covers splitting, preservation, enchanting, raising a servant and assembling a Frankenstein.
- **Ogre mages with parallel process:** a spell and a skill going on at once each get a chip, and
  each chip goes when its own ability ends. With `zload dual on`, **\*** sends whichever of the two isn't going.
  With `zload vuln after`, one press of **\*** sends your first attack and then your vulnerability, so
  that attack keeps its full damage. Your XP limits still apply, and a vulnerability that fails is
  cast again on the next press. `zload vuln first` restores the usual order.
- **Buffs on your party:** `zload buff iron will at tank` (or `at party`) keeps a buff up on
  others. The PARTY card counts down the estimated time. A grey `?` means the timer ran out and
  the buff's status is unknown. `zbuffs` shows the next buff and target for `rb`, even when
  you're first. Each party member's rows show stacks, state, estimated time left and the
  tag from the card. The table below shows how each duration was estimated.
  The card also reads party announcements such as `{ SOP OFF 1/2 }` and `{ IW OFF (1800) }`.
  These update stacks and drops, and reported uptimes help estimate later casts on that member.
  With `zsay dropped`, ZombieUI includes the elapsed time for timed buffs it saw land and expire,
  plus the stack count after a partial drop. Dispels and upkeep effects still report the drop alone.
  Tags from `zfx tags` and shortcuts from `zshort` work here, for example `zload buff gphys tank`
  and `zload buff sop x2 tank`. Ward of steel accepts `GPHYS` or `GRAP`. Ward of stone accepts
  `LPHYS` or `LRAP`. Capitalization doesn't matter. The standalone `grap` shortcut still uses Grapple.
- **Abjurer spheres.** Try `zload buff gsphere at fire` and `zload buff lsphere at physical`
  or choose damage types in `zload build`. Each press of `rb` casts one due spell. One sphere
  can cover you and the party members in your room. Greater and lesser protections can
  coexist against different damage types. Choose acid, asphyxiation, cold, electric, fire,
  magical, physical, poison or psionic.
  The PARTY card shows the resulting wards, such as `GFIRE` and `LPHYS`. A leading `~`
  means the landing is inferred. A member's buff report or an aura scan can confirm it.
  Check `zbuffs` for individual gaps and the next cast.
  To give the tank a different pair, add `zload buff gphys tank` and `zload buff lfire tank`
  to the same loadout. With the tank here, `rb` gives them `GPHYS` and `LFIRE` before
  either sphere, even if you saved the spheres first. The rest of the party can then
  get `GFIRE` and `LPHYS`. An unconfirmed tank cast keeps the spheres waiting.
  Use `zload tank <name>` to choose a tank or `zload tank none` to follow the party leader.
- **Bard songs and visualizations.** Try `zload song apollo's adagio`, `zload visu quick chant`
  and `zload visu tonal control` in the same loadout. You can also pick songs and current
  visualizations in `zload build`. Press `rb` or **numpad .** once per missing song, visu or
  ordinary buff. Add `first` or `last` to set priority. While one healing song plays,
  `rb` skips the other healing songs. A full instrument pauses songs for up to 20 seconds
  while other buffs remain available.
  The BUFFS card shows **singing** for your own songs and elapsed minutes when the start
  is known. **Heard · due** means you hear the effect but still need to sing it yourself.
  Type `ispells` after reconnecting or switching instruments to refresh the list.
  Use `zload songs` to compare what's playing with your numbered choices.
  `zload unbuff visu quick chant` stops tracking just that visu and leaves it playing.
- **Sorcerer transformation:** `zload buff transformation bird` keeps you in that form: when it
  ends, or while you are in another form, **rb** casts `transformation at bird` again. A bird
  form also lets routes cross water at the surface and fly through the air.
- **Aura detection.** A scan updates your own buffs or those of the party member or minion
  you scanned. The summary groups effects by tag and shows stacks such as `SOP x2`.
  On others, a witnessed landing keeps its timer with at least 90 seconds from the scan.
  Stacks known only from a scan or report get an estimated 10 minutes. A self-scan keeps
  known timers and shows newly found buffs as up until the next `buffs` reading.
  Only the caster sees the full result. ZombieUI reads a party member's `Aura on ...`
  summary in a thought or party chat. In a party your scans of others use `think` by
  default. Use `zsay aura party party` for party chat or `zsay aura party here` to keep them private.
- **Remove invulnerabilities.** A confirmed removal puts the affected wards back on the
  rebuff list. If the flash leaves two possible wards, both show `?` and are eligible for
  `rb`. To check before casting, scan the player with `ad <name>` or have them use
  `buffs report party`. A failed removal leaves coverage unchanged.
- **Spell and skill shortcuts** — Try `iw` for iron will or `psc goblin` for psychic crush at
  the goblin. `zshort` groups active shortcuts by `cast` and `use`. Click a name for details.
  **Search** finds words and abilities, including inactive shortcuts. Try `zshort all shield`.
  `bond robes` (or `bond kyte sword`) casts bond of fates, and `bene shard in sword` embeds
  a shard with benediction of embedding.
- `zui lookup fs` shows what a shortcut or effect tag means. If several abilities share it,
  click a name for details. Lookup includes your words from `zshort add` and `user.lua`.
  Try `zui lookup leadership` to compare the first level and training limit at each guild.
  Your own guilds appear in green. Click a guild for the levels where its limit rises.
- **Kill target** — `zt` shows your current target and where it came from. `zhelp zt` lists the
  commands. Use `zt guard 2` to select the second guard by hand, `@t` to use that target in a
  command or shortcut, and `kt` to attack it.
  With `zt on`, the target comes from the room's monsters. At a stop on a run made from a
  search, the target can stay blank when no planned monster is left. A party member's call such as
  "TARGET: { guard 2 }" takes priority until you move, the monster leaves or the caller leaves
  the party. If different monsters match, a call needs a number. Use `zt party off` to ignore calls.
  Use `zt party call` to share your selected monster in party chat. Any member can make a call.
  When you see a party member land a vulnerability, the status bar shows an estimated
  countdown. Hover for the caster and monster. The attack key skips the same vulnerability
  while the timer runs if the monster can be identified unambiguously.
  `zt on`, party calls and runs skip pets, summons and minions. If a follower might
  answer to `bear` or `servant`, that word and numbered forms like `bear 2` are skipped too.
  Use `look` after the follower leaves to refresh the list.
  Rangers can type `use beast speech at only listen to your name`. Once your pet confirms
  and the room shows it following you, its species word can pick a wild animal again
  if no other follower shares it. The pet's name stays excluded.
  A monster listed only by its looks learns its name when it dies in a fight, and a
  KYA teaches the word you cast it at. A KYA of a monster with a vulnerability on it (yours, or
  one you saw land: another abjurer's rune, a golden spear, shatter wards) keeps everything but its
  resistances, which it would read lowered.
- **Loot:** `zloot on` puts loot away and deals with corpses when your current combat target dies,
  even when a teammate finishes it
  (`zloot into bag`, `zloot corpse tin`, or `zloot corpse tineat` to eat the can too).
  Samurai can use `zloot corpse sdrain` to drain life force. This also sets the corpse action
  for `zcorpse` (**ctrl+numpad \***), even with `zloot off`.
  One-hit kills can qualify through a recognized finishing attack or a personal XP award.
  A Samurai's Headcut can count for loot and runs before the first round. After `kill all`
  or `k all`, the next prompt can confirm a Tameshivar kill by XP when you're alone with
  one kind of monster, even if several are present.
  Alone or in a party of one with the game's autoloot on `own`, loot taken from a fresh corpse also
  shows that the kill was yours.
  Settings without a role are shared defaults. Use `zloot solo corpse tineat` for a party of one
  and `zloot tank corpse none` to skip the built-in corpse action when you lead others. Use `zloot member on` to
  enable your settings when someone else leads. `zhelp zloot` shows how to set destinations and
  commands for each role.
  When a target dissolves into ectoplasm, `zloot into bag` picks up items from the ground into your bag.
  Your party's arrows go back to them before the loot is stowed. If you know Throw or a shuriken skill,
  recovering shuriken from a corpse also runs `keep all shuriken` before putting loot away.
  Use `zloot shuriken off` to stow them too or `zloot shuriken on` to keep them.
  `zloot shuriken get` retrieves and keeps all shuriken already in your loot container.
  Each batch shows one final
  prompt. Leaving the room or changing the active loot settings cancels pending actions.
  Type `zloot` to see why the last eligible kill was skipped.
- `zwarn on` highlights the start of an enemy spell or skill in the combat log and shows
  **FOE SPELL** or **FOE SKILL** in the vitals bar for your current target. Warnings can begin
  before your first hit if you open with an attack or an enemy announces it is attacking you again. Fleeting Auguries
  can reveal the name. Use `zwarn off` to turn warnings off or `zhelp zwarn` to see your
  settings and examples for nearby monsters, muted abilities and custom phrases.
- **Spellblade.** When Fleeting Auguries names a combat skill or spell, the monster's
  `znpc` record learns it even with warnings off. A matching hit or chant adds timing
  to the same use. For example, check `znpc cityguard` after sensing Bladed fury.
- **Tur Loc.** `zturloc` shows Loc Ecsuram, Magus, recovery times and how often your
  stances have worked. `zdef` tries one defence, preferring Absence and using only Reaction
  for an incoming area spell. Area skills such as Whirlwind slash still allow Absence.
  While either defence is active, `zdef` shows how long it
  can last. See `zturloc details` for timing and `zhelp zturloc` for commands.
- **Party settings.** `zparty` shows your role, the settings confirmed by the game and your
  choices for playing alone, leading or joining a party. Use `zhelp zparty` for examples.
  `zparty auto on` applies your choices now and after your party commands. This is off
  by default. You can check your autoloot setting with `set`. Use `zparty member autoloot keep`
  to leave it unchanged when you join.
  Passing the lead changes only short score. A promotion by another player leaves both
  settings alone. When you end up alone or the last one in the party, or log in alone,
  autoloot goes back to `own` if that is your choice, so you loot only your own kills.
  Use `zparty alone autoloot keep` or `zparty tank autoloot keep` to prevent that.
  `zparty auto off` cancels waiting changes.
- **Party announcements.** `zsay` shows your channels and marks the current group. Use
  `zsay dropped` to check buff drops or `zhelp zsay` for all kinds and examples. Only you see
  `here`. Everyone in the room sees `think`. By default, everything stays private when alone
  or in a party of one. In a larger party, fatigue, bless and aura reports use `think`,
  mastery points stay private and the rest go to party chat.
  `zsay warnings party here` keeps attack warnings private while grouped. `zsay reset` restores
  the defaults. Sharing requires input in the last 30 seconds. Messages expire after four
  seconds and are dropped if you change parties or switch off sharing for that kind.
- ZombieUI learns each monster's attacks, debuffs and major heals from its magic words and
  combat messages. The warning shows the likely ability, whether it may affect an area,
  the estimated time to land and observed damage when known. A monster whose only known
  spells are heals gets a dim warning.
- Ranger pets and known Troll followers stay out of the NPC list even when the room omits their owner.
  The palm tree ring counts as a player disguise. A Shadow's copy can still look exactly like a real NPC.
  Old follower and palm tree sightings are removed. Your notes and corrections are kept.
  A one-word arrival that could be a player stays out of targeting until identified.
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
  own confirmation. If another reading shows susceptibility, the card
  shows both readings and marks the type **varies**. The room listing drops that immunity.
  A `?` marks a guessed target or a least resisted type with one reading or a tie. A tie shows
  both types and counts toward neither in run totals.
- **Assess Weakness** adds each explicit range, such as "barely susceptible to electric", to
  the same monster record as Know Your Audience (KYA). Its "least resistant" list can include
  types with different resistances, so it leaves KYA rankings and cast counts alone. Both
  spells skip resistance readings when ZombieUI sees a temporary penalty on the monster.
- Click **[edit]** on a record or type `znpc lexis edit`. A link fills the input line for that
  exact monster. Press Enter to apply it. Corrections marked **Yours** or `*` stay in this
  profile across reloads. New readings still accumulate. NPC shares leave your corrections
  and notes out. The edit card groups readings by origin, including observations, party
  reports, imports and guesses. **Unknown** means the origin wasn't recorded.
- `znpc lexis immune asph off` hides that immunity. Use `on` to confirm it or `auto` to use
  the readings again. `znpc lexis least phys`, `znpc lexis most asph`, `znpc lexis target lord`
  and `znpc lexis align good` work the same way with a value or `auto`. The flags `aggro`,
  `roamer`, `hunts` and `undead` take `on`, `off` or `auto`. Use `note -` to remove a note.
- `znpc golem roamer on` marks a monster that moves between rooms. The mark follows its
  full name in room listings and runs. It leaves the attack key unchanged.
  Use `znpc find area here is roamer` to list roamers or `zrun danger golem roamer`
  to mark targets just for the current run.
- **Clear** forgets learned data and keeps corrections. `znpc lexis clear resists asph immune`
  removes just that band. Leave off `immune` for all asphyxiation bands or use
  `znpc lexis clear resists` for all bands. Rankings are separate. `clear most asph` removes
  that type's tally, `clear least` forgets the least rankings and `clear kya` clears all KYA
  readings and the shared ranges from both spells. Other fields you can clear include `xp`, `fight`,
  `gold` (corpse), `money` (carried), `consider`, `abilities` and `damage`.
- **Start with `zhelp znpc filters`** for the filter list and examples. Try `znpc no undead exp 1m-2m`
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
- **Search several areas** with commas, as in `znpc 50k-300k area maestar, tyrir`. To leave
  areas out, use `znpc 50k-300k not area maestar, tyrir`. An NPC also seen elsewhere stays in
  the list, but a run made from the search skips its rooms in those areas. `here` works too.
  `zrun fromnpc hunt 50k-300k not area maestar, tyrir` saves the run in one step.
- `znpc gold` lists average corpse gold, richest first. Try `znpc gold 1k+ no undead`,
  `znpc gold 500-2k`, `znpc gold <500` or `znpc gold 750` for an exact amount.
  Plain kills take priority. A star in Gold marks a money luck average used when there
  are no plain kills. `znpc carried 2k+` uses the separate amount reported by KYA.
  `has gold` and `has carried` require a reading. `sort gold` and `sort carried` put missing
  amounts last. Use `znpc find "gold"` to search for the word in a name.
- The **Area** column shows where each NPC was seen in the most rooms matching your search.
  When you choose an area, it appears once in the heading. Hover over an NPC to read
  shortened names in full and see its summary, including the target word if known.
  Click for the record.
  Narrow windows shorten long names with `…` and give priority to the fields you filtered
  or sorted by. In the XP column, `~` marks gained XP and `est` marks an estimate.
- `znpc find is undead align evil` includes every degree of evil, including Demonic.
  `align good` includes Angelic. Use `align good,neutral` for either group, `align "very evil"`
  for one exact reading or `align unknown` for missing readings. Your corrections take priority.
  `not undead` excludes marked undead, so unmarked monsters still match. You can also use
  `is` and `not` with `aggro`, `roamer` and `hunts`.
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
  Browse `zwords list` by letter or page, or search for a spell or phrase with `zwords shield`.
  A `+4` means four other spells share those words. Hover for every name. Click a spell
  to edit the name for that phrase in your input line.

More: `zhelp fighting` and `zhelp targets`.

## Selling, chests and training

- `zsell` sells your loot at ZombieCity's shops and leaves you where it finishes. `zrun sell`
  also walks you back to your run, stopping if anything blocks the way. Both use brief mode
  for the whole trip, even on short walks. If you started in verbose mode, it returns when
  the trip ends or pauses. `zsell preview` shows the plan without sending anything.
  You choose the sources (bag, disc, mule, servant), what to protect, and
  whether to deposit at a bank or booth. When inventory is included, its loot sells first to
  make room for protected items from containers. If a transfer is too heavy, make room and
  use `zsell retry`. `zsell status` shows how to continue a paused trip. A reboot, disconnect,
  death or character change ends the trip and keeps your settings. `zhelp zsell` explains each option.
- `zchest open`, `zchest stash` and `zchest get` work on the chests in a castle room.
  If there are more than 20, choose by label or number, or add `all` to include them all.
  A request waits for earlier commands to finish or expire. Use `zchest stop` to cancel it.
- At a guild trainer, `list skills` and then `train all skills` (or `study all spells`) trains
  everything to the guild's maximum.

More: `zhelp selling` and `zhelp chests`.

### Mastery progress

`zmastery` groups masteries by guild, with this reboot's gains first. **Pts** shows points
this reboot. **Progress** counts uses since the last point, or awards for a mastery with
history only. Hover over a blue name for the full reading. Click it or type
`zmastery progress daggers of ice` to see the counts, training abilities and recent history.

For Samurai, `zmastery samurai` shows what trains all eleven arts, your last `shelp`
percentages and points gained this reboot. Click an art or use `zmastery progress inner spirit`
to see paid attempts and Kiru strikes with Spirit active. Warrior Spirit opens the same history.
Kenjutsu counts strikes that get through. **Chance** marks hidden training rolls. For example,
Improve enchants counts attack rounds with an enchanted blade wielded. Use `eq` and `daimyo`
to check that reading. Unnamed gains stay under Samurai Arts.

`zmastery ranks` opens a guild directory. Click a guild or type `zmastery ranks bard` for
its titles and how to check your own. The lists include guilds you have never played.
Read numbered titles down each column, then across. The list uses up to four columns
and shows your recorded ranks in gold.
For example, look at your character for Bard, use `dkinfo` for Death Knight or read
`path info` and `path progress` for Ranger. The latest readings appear in `zmastery`.
Monk belt colours are a reference list.

For Psionicist, type `psi_score` in game and open `zmastery psi`. **Energy** includes
gains seen since the last score. **Reboot** counts only gains seen this reboot.
**To next** estimates the points left to the next star. A `~` marks a star estimated
between scores. A fresh score replaces the totals and confirms the stars. Check again
after a path change or a session elsewhere. `zmastery ranks psi` shows the four colours,
their effects and star targets. Rank and energy readings stay private to your character.

**Next point** shows how many uses may be left. Each sample is a complete interval between
points. `2/3 samples` means the tracker needs one more before it can estimate. `Partial`
means some uses may be missing. `Varies` shows the range of uses per point in recent intervals.

The tracker counts known spells and skills from the first use. For other abilities,
it learns from the points you earn. An estimate appears only when your recent intervals agree.
Watery Breath shows casts and damage ticks separately, with estimates in casts.

`zmastery` lists masteries for your current guilds and race, plus anything that earned
a point this reboot. `zmastery all` includes masteries from earlier lives and other factions.

After 45 levels in Sorcerers and 5 in Balance, the object you take sets your faction.
The prism selects Order, the globe selects Chaos and the scales select Balance.
`zmastery` recognizes the choice when you take the object or from your `score` once
you reach Order 1, Chaos 1 or Balance 6. Everyone starts with the same five Balance levels.

Your chosen faction determines which masteries you can gain. A spell from another faction
can still train your skills. For example, Symmetry in Body trains **Evocation** in Order,
**Invocation** in Chaos and its own spell mastery in Balance. In Order, both Bond of Fates
and Magical Storm train Order from Chaos. You keep your points and counts when you update.
Older intervals affected by the faction correction show as `Partial` and stay out of estimates.

Each successful heal in a Symmetry in Body chain counts separately.
Daggers of Ice counts when the daggers fly at a target. Hovering daggers give no progress.
A resisted or reflected Silence and a missed Wildfire give no mastery progress.
Detect Magical Potential can still train Spellcraft when the reading fails.

Click a mastery to see the spells that trained it this interval. Chaos Lance and Missile Storm
each pick two random masteries. Only a point reveals which mastery to count for those casts.

Use `zmastery maxed <ability>` to stop counting a maxed mastery. `zmastery maxed` lists
those masteries. `zmastery unmaxed <ability>` or a later point starts counting it again.
`zmastery reset` clears this reboot's point summary and energy gains. It keeps your progress
history, ranks and path totals.
Resetting a guild's masteries in the reset room starts its tracking again from 0.
Only intervals after that reset count toward estimates.

## Cards and information

- **CHARACTER** shows your race, level, guilds and loadout. Use `zchar` to see your spells
  and skills with their percentages. Click a name for its lookup or the gold `[?]` beside
  it for in-game help. Hover over a shortened name to see it in full.
  After training or a reinc, use `zchar refresh` to read
  the lists again. If a list is cut short, the last complete list stays in place.
- **PARTY** follows joins, leaves and leaders as they happen, with each member's hp and sp.
  `T` marks the game tank, `!` means follow is off and `x` means link-dead. `STUN` marks
  a witnessed stun. `away` means the last room listing places that player out of reach.
- **BUFFS** groups your buffs and timers by type, a row each with its state on the right.
  Missing buffs from your loadout are listed first in red as down, and a line says when you
  have no greater or stun protection at all.
  Arts and Spellblade effects stop showing as active as soon as `gcstop` or `sbdispel` confirms they ended.
  Rune of attunement shows its active stack count. A notice in the main window shows how
  long each stack lasted and how many remain when it drops.
- **STATS** shows how your stats have changed since your last fresh login or `stats reset`.
  Returning from link death keeps that baseline. When a buff affects a stat, the card
  updates after the change or at the end of the fight.
- **SESSION** shows this session's exp, kills, deaths, the reboot and the time of day.
- `zui time` shows the game clock, today's daylight changes and when the next season begins.
  Countdowns use real time. A question mark means the clock is an estimate. Click **sync** or
  use `zui time sync` to walk to the ZombieCity clocktower and look at the clock.
  `zui time chip off` hides the clock under the main window and keeps it on **SESSION**.
- `zui bless` shows who blessed you and what you received this reboot. If a gift was missed,
  use `zui bless gifts` or `zui bless sacrament gifts`. Click a gift to put the correction in
  your input line, then press Enter to record it. Quitting costs you the gift and leaves it
  used up until the reboot. Returning from link death keeps it.
- The status bar puts **YOU STUNNED** in red and **TARGET STUNNED** in amber ahead of the fight
  details. **YOU STUNNED** stays until you break out of the stun, hit back (some foes fake a
  stun), die or reconnect, even when nothing is said meanwhile; a stun your inner strength, stun resistance or iron will stops shows
  only briefly as **STUN ATTEMPT**. Stun and recovery messages are highlighted in the main window.
  The bar also shows poison and scars.
- `zui layout edit` opens the layout editor. In the default tiled layout, drag the blue edge
  beside the game to resize a whole sidebar. The readout shows its width in pixels and how
  many columns of game text will fit. Drag a gold divider to share space between neighbours
  or double-click it to give them equal room. Click **done** to keep your edits or **cancel**
  to restore the layout and undo history you started with. Hold **Shift** during a drag
  to skip snapping. When editing ends, short cards give spare space to the map, chat
  and BUFFS. Buffs appearing or expiring leave the panel sizes alone, including PARTY
  while grouped. Use `zui layout fit off` to keep every row at its chosen share.
- Save a layout with `zui layout save combat` or click **layouts** and **+ save**, type a
  name and press Enter. Click a name under **layouts** or in `zui layout list` to switch.
  `zui layout load combat` does the same. **Edited** (or `*` on a narrow window) means
  your layout differs from the named copy. **Done** keeps your current arrangement.
  Click **update** or use `zui layout replace combat` to replace the saved copy.
  Use `zui layout delete combat` to remove it. Saved copies belong to this
  profile. **Cancel** leaves changes to saved copies in place.
- Click **free** or type `zui layout free on` to move panels independently. Drag a panel by
  its body and resize it by a blue edge or corner. With **snap** on, blue guides line up
  edges. An outline marks a matching width (W) or height (H). The green preview shows the
  largest clear space for game text and how many
  columns will fit. A red preview means the panel will stay where it was.
  `zui layout` shows each panel's position and size. For an exact placement in pixels,
  `zui layout place stats 20 300 220 180` puts STATS 20 pixels from the left and 300 from
  the top, 220 wide and 180 tall, if that space is clear. Use `zui layout free off` for tiles.
- Right-click or Ctrl-click the body of each free panel you want to move together.
  Drag any selected panel. One **undo** reverses the whole move. Click the selection
  count to clear it. A tab group counts as one panel.
- Double-click a free panel to restore its tiled position and size. For example,
  `zui layout reset stats` restores the STATS panel, including any tabs. If another panel
  occupies that spot, both stay where they are. **Reset** and `zui layout reset` restore
  the default arrangement and keep the panel font. Use `zui layout font reset` to
  return to the default text size.
- Drag a tab by its name to pull it out, or drop it on another header to join that panel.
  Drag a block onto **hide** to put it on the editor bar, then drag it back when you need it.
  The arrows on the bar show more hidden blocks. `zui layout undo` and `zui layout redo`
  work across mouse and command changes, up to ten steps, even after you click **done**.
- `zui chat` lists the feeds and channels. Tells and speech from recognized NPCs stay in
  the main window only. Use `zui chat sales Trade` to give sales its own tab, or
  `zui chat scrollbar on` to show scrollbars. From the third time a player repeats a
  party message, it stays in the main window only. Use `zui chat repeats` to keep a particular
  message on the tabs or `zui chat repeats off` to show all repeats there.

### Tales

`zui tales` shows how much of each of this season's five tales you've heard since the reboot.
Use `zui tales all` for all four seasons or `zhelp tales` for the commands. If you heard a
tale elsewhere, mark it with `zui tales heard frailty`. A short name works when it identifies
one tale. Use `zui tales unheard frailty` to clear that tale's progress.

Elves can start the five tales with `recite season` or choose a season with `recite bors`.
Each next tale waits eight seconds after a fresh report of full rest. If a tale pauses,
`zui tales` shows your place and `zui tales next` resumes there. Use `zui tales stop` to
cancel the remaining tales.

More: `zhelp you`.

## Exploring helpers

- `xa <thing>` tries exploration verbs such as look, search, push, pull and turn.
- `sea` searches the room. `sea walls` checks each wall and `open doors` tries all eight directions.
- `lbox` opens box 1 and takes its contents. `lbox 4` does that for boxes 1 through 4, with a limit of 30 boxes.
- `loop read sign 3` sends `read sign 1`, `read sign 2` and `read sign 3`. The limit is 50 commands.
- `xa` and `loop` accept `@t` for your target and `@m` for your minion. Use `zhelp xa` for the command list.
- `znotice` lists your notice settings and countdowns. Try `znotice ring on` for the
  40-minute recharge reminder. `znotice dimension on` shows gate openings and reminds
  you after 3m 50s. Gate duration varies. Turning a notice off cancels its reminder.
- `zhl` lists your numbered highlights. `zhl add <text>` highlights every exact match,
  including punctuation and capitals. `zhl del 1` removes the first one.
- `zhelp znotice` and `zhelp zhl` show examples for both commands.

### Item readings and shortcuts

Weapon familiarity (0–32), red glow (0–8) and shard power appear beside the item's
description. A range such as `power 10-12` means the wording covers several power levels.

- `zfood` lists bazaar foods. Search for a name or effect with `zfood +spr`.
- `zconc` lists concoctions. Search by symbol, name or effect with `zconc spell haste`.
- `de str` drinks a strength elixir. `aps fire` applies a fire resistance salve,
  `smear fire` smears it and `smear paste` uses paste of elemental preservation.
  `zhelp zfood` and `zhelp zconc` list the shortcut words.

More: `zhelp exploring`.

## When you die

When you die, ZombieUI stops your walk and keeps your place on the map. As a ghost you can
start a new `goto`, even across water. Quiet commands wait until you're alive again.

The death recap shows your last known HP and SP, recent HP changes and the final moments
of the fight. It names a likely cause only when the combat messages point to one.
Your target may be a different opponent. HP changes are measured between readings and
can include several attacks or a heal.

- `zdeath` reopens the latest recap. Click an NPC or ability for local details.
  When you're alive, **[?]** asks the game for spell or skill help.
- `zdeath details` shows up to 15 seconds of combat, including interrupted casts,
  stuns and effects wearing off.
- `zdeath history` lists the last ten deaths for this character in this profile.
  Click a date or use `zdeath 2` and `zdeath details 2` for the previous death.

A resurrection message or your first data prompt brings the cards back. If they still say
you're dead, type `zui alive`. ZombieUI checks your effects again and shows the XP you lost
on the SESSION card and in the recap when it has readings from before and after the death.

## Sharing

`zshare export map` (or `area here`, `run <file>`, `npcs`) writes a file you can give other
players. Your character's home and castle shortcuts, personal NPC notes and exp stay
private. Run exports include targets and warnings. Use `zshare export run <file> notes`
to include the author's name and the notes for the run and its stops.

Use `zshare export area here npcs` to include NPC sightings and guarded exits only
in this area and its zones. A run file keeps sightings along its route. To share all
known sightings of the run's targets, use `zshare export npcs run <file>`.

`zshare import <file>` previews what the file would add. Read the commands listed for
exits, places and rides before typing `zshare apply`. If you both have a place called
bank, `zshare take place bank as westbank` keeps yours and adds theirs as westbank.
Changing a room match can reset a place choice. Review the new preview before applying.

If a destination, sighting or guarded exit changed since the preview, import the file
again to review the new plan. For a paused import, retry with `zshare apply`.
`zshare undo` takes back the latest import and keeps later edits. For older imports,
ZombieUI tells you which entries it kept because the history couldn't verify them.

If a file is busy during undo, close it and type `zshare undo` again. ZombieUI remembers
which steps finished, even after a restart. `zshare list` shows which import you can undo.

More: `zhelp sharing`.

## Your data

Everything that is yours lives in `<profile>/zui_data/`: settings, map, places, runs,
loadouts, NPC knowledge and your own `user.lua`. Updates never touch it. The map that comes
with ZombieUI is added to yours, never replacing it.

Type `zui user` to open `user.lua`. The examples show how to add shortcut words, effect
messages, loadout presets and names for magic words. Save the file and type `zui reload`.
Remove a definition and reload to undo it. If an edit fails to load, ZombieUI shows the
error and keeps the last working definitions for this session.

## Help

Type `zhelp` and click a topic to choose a section. You can also go straight to a page.

- `zhelp runs` lists the sections in the Runs topic.
- `zhelp zrun` shows the command guide. `zhelp zrun fromnpc` opens the section about making runs from NPC searches.
- `zhelp loadout` and `zhelp zload` open the same guide.
- `zhelp find undead` searches topics and guides. Add more words to narrow the results.
- `zhelp full` lists commands by topic. `zhelp full runs` and `zhelp full zload` show every section on one page.

Blue links in help open related sections. Click a yellow command example to put it in your
input line for editing. Press Enter when you're ready to send it.
Replace angle-bracketed names like `<place>` with your own values and omit
square-bracketed options you do not need.
ZombieMUD has its own `map` command, so the mapper's commands are `zmap`.
