# Cloud merge notes

This snapshot is a small synthetic history made so that the merge of `origin/DevBranch` into `browser-multiplayer-ui` can be read on GitHub without the real history:

- root: the merge base `f850e0f2b`
- first parent of this commit (HEAD^1): `browser-multiplayer-ui` `598944ae1` before the merge (web UI, multiplayer hosting, running-server card, host-only games, new empires on joining)
- second parent (HEAD^2): `origin/DevBranch` `2639226ff`
- this commit: the merge result `0f2a8e5e9` (local branch `merge-dev-into-browser`), plus this file

So `git diff HEAD^1 HEAD` is what the merge brought in from DevBranch, and `git diff HEAD^1^ HEAD^1` is what browser-multiplayer-ui adds on top of the merge base. `.github/workflows` is left out of every tree in this snapshot.

## Conflicts resolved in the merge

- `Pulsar4X/Pulsar4X.Client/Interface/Menus/MainMenuItems.cs`: the title screen column height. browser-multiplayer-ui computed `620 + 2 * (RowHeight + 6) + (hasServer ? RowHeight + 6 : 0)` for its Host a save, Join server and optional Host console rows. DevBranch changed the base from 620 to 560 because it removed the "Ground combat test" row. Resolved as `560 + 2 * (RowHeight + 6) + (hasServer ? RowHeight + 6 : 0)`, so both changes apply. The running-server cards, the multiplayer rows and DevBranch's menu are all kept.
- `Pulsar4X/Pulsar4X.Tests/ScenarioSelectionTests.cs`: the expected scenario list. browser-multiplayer-ui added `Pulsar4x.Scenario.EarlyTechMultiplayer3`, DevBranch added `Pulsar4x.Scenario.HostileNeighbour`. Both are listed.
- `Pulsar4X/docs/agent-notes.md`: three places where both sides added notes. Every note from both sides is kept (our notes compared with DevBranch's version: 36 added lines, none removed; compared with our version: all of DevBranch's additions and its one edited line).

Nothing else was changed after the merge. Build breaks, test failures and web UI adaptation are left for the follow-up.

## Build seen after the merge

`/tmp/box-dotnet-gated build Pulsar4X.Server.Host/Pulsar4X.Server.Host.csproj -c Release` failed with 2 errors (each reported twice):

```
Pulsar4X/Pulsar4X.Api/Clients/RemoteGameServer.cs(16,40): error CS0535: 'RemoteGameServer' does not implement interface member 'IGameServer.PreviewMarch(PlayerSession, int, int)'
Pulsar4X/Pulsar4X.Api/Clients/MultiplayerAdapter.cs(8,42): error CS0535: 'MultiplayerAdapter' does not implement interface member 'IGameClient.PreviewMarch(int, int)'
```

DevBranch added `PreviewMarch` (the march forecast) to `IGameServer` and `IGameClient`. These two client classes exist only on browser-multiplayer-ui, so the merge could not update them. Other projects (Client, Client.Host) were not built yet, and no tests were run.

## Incoming commits from DevBranch (91 non-merge commits, 116 including merges)

Mostly ground combat, plus colony ground, designers, production and ship part visuals.

```
d524b5304 Ship parts have figures, as the ground parts do
f17a41075 Colony view: the first zoom no longer builds everything at the click, and an unchanged view is not worked out again
33196f53a Fire may give its shooters away, by distance and calibre, and suppressors for small arms
15e56090d Raise an army: start with nothing picked, and add Hide stock
a70665710 Hostile Neighbour: check that both ground training bases work, and say that they train more
e4ef8ac1e Aim at people by distance, a gunner's sight for vehicles, and optics for their commander
e5fd61adb Opposing armies deploy at least 1 km apart, and one caught from behind gets the opposite edge
e7ce00b0f Hostile Neighbour: a start with an enemy of the same size 1,031 km away
e173a25d8 Each fuel tank has a size of its own in the Ground Unit designer
0b8e156e9 Gun mounts for land vehicles, with a firing arc, in place of Turret/Casemate
e1618d14b Each of the crew has a posture of their own in the Ground Unit designer
6802378df Keep parts in place: a checkbox in the Ground Unit designer
7473e9e78 Delete takes out the selected part in the Ground Unit designer
884c3d115 Production: efficiency on each job card, configure card overlaps fixed
182776cf1 Armies can be reinforced by another army, or by new groups at a colony
e24f7d047 The limit for a clash of 120 groups is 120 ms, and notes on what a clash costs
1f289072d A clash takes half the time or less, with the same results
fcf7ed181 Groups on contact win the firefight, then assault or break off, and reorganise
5ce9e24ec Groups cross the ground in dashes while the rest cover
ac1892654 The Ground Forces window forecasts a march before the army leaves
e869670fd Battles are fought in steps of a minute while the sides are in contact
863dd1609 Production: farms on one card, a yard's slip limit in its header
2c4a8c4ca Vehicles go faster when they are not advancing on the enemy, and power for their weight counts there and on the map
dd546896a The Stats tab of the ground unit designer shows short values, with the rest in popups
3534fc71e Docs: fuel tanks by length, width and height, and the one ground fuel
3a7349580 Tests: fuel tanks by their size, and old saves and profiles with tanks by the kilogram
9cd55e493 Fuel tanks of ground vehicles are set by length, width and height, and there is one fuel
248cd0735 Docs: fuel tanks and power supplies, tankers, and the fuel, food and water of armies
5bb67ad4b The daily fuel and food of armies go by the time of the pass, so that one long jump is many short steps
e18261d7f Tests: fuel tanks, power supplies, tankers, fuel on the march, and food and water
d7a78aa3c Ground vehicles have fuel tanks and power supplies as parts, armies burn fuel and eat on the march
9e602c32c Production: job card tooltips, farm cards and aligned line buttons
c394320e3 Launch window: next launch and fuel per pad, tooltips with bars
5f60ea917 Mixed ground groups ride in their own vehicles, soldiers walk 35 km a day, and the group builder shows the range
84521d388 Docs: the name beside the save button in the designers
9cd39b780 Designers: the name is beside the save button, and the ground unit's view begins right under the tabs
73e4b3f0c Group builder: Copy no longer crashes looking up the saved group it just left
6782f3d24 Docs: parts that a class of ground units needs, and those that hide others
519cdb54a Ground unit designer: the only part of a needed kind is added by itself, and a part of which there is one hides the others
e6a8a5ae6 Docs: ground designs that are obsolete, deleted, hidden or wait for research
ea82d1a94 Ground designs: mark obsolete, delete with a question, hide stock, and design with parts one step before their research
688c6e0f4 Ground designs: one that is deleted leaves the profile library, whatever else is saved there
4eee67f75 Docs: crew jobs, the field of view on the move and the loader
b44160839 Ground combat: the size of a vehicle's crew says who drives, shoots, loads and looks round
6b8c2a301 Power armour cutaway: the half of the pilot behind the cut is seen from within, upright in the shell
6b41f1c74 Power armour: a class of ground units between soldiers and vehicles, with a light exoskeleton and a sealed suit
3a15e770e Colony ground: the ground of a site drawn from a texture baked from the battle map's paint, smooth and smoothly lit, in one call of its own
277b1a53e Ground combat: a shore the enemy holds fires on the landing craft, and the flotilla fights back
52e31cade Ground combat: the brain is flatter and higher in the skull, and the front of the helmet sits higher over the brow
9c56a30ac Colony ground: each facility and the runway fitted to its site's ground, off the water and steep slopes, the ground's roads led into the colony's streets
a2a36794b Ground attack: lead the site with the body's true spin, and aim finely before the air
0f6056b39 Colony ground: a preview sheet of the quickstart colony on its ground, and a note of what is left
841f08e42 Colony ground patch: the colony stands on its site's battle ground, its pads levelled in, fading into the planet at the edge
75ae63988 Ground unit designer: a soldier from outside is a posed figure with the armour, weapon and packs of the design
31458fc60 Ground combat: helmets on the skull, hard plates on the chest, vests to the belly, and a flatter brain
9ee339c04 Colony ground: the owner is sent the ground of its colony's site, the battle terrain a fight there gets
55d39cc8d Docs: boarding times, what breaks them off, and how computer factions cross the sea
f56093d15 Ground combat: computer factions invade over the sea, and raise a transport flotilla for it
86cc12e0d Ground combat: going aboard and ashore takes hours, can be attacked and called off, and is shown on the panel and map
7d12e402b Colonies: a site picked on a world with an ocean is on the ocean's shore
a953d4c4d Ground combat: vessels raised at an inland colony are launched at the nearest shore of the largest sea
bd83f324c Ground Forces: sea crossings on the panel and map, Embark and Disembark, and what flotillas and formations carry
15dfb1088 Ground combat: a flotilla fetches an army, takes it across the sea and puts it ashore, by itself or by hand
06c4abab9 Ground combat: a vehicle deck for vessels and hovercraft, and the Basic Landing Ship with its Transport flotilla
16aaddffa Launch window split out of Production, function bar grouped
9afbf3510 Ground combat: hovercraft wait for Vectored Lift, as the ducted-fan pods do
eaa276a78 Ground combat: boats, hovercraft and swimming carriers, with water depths on battle maps
e615dc8c8 Ground combat: parts, templates, calibres and hull materials need research
8b52aae53 Main menu: the Ground combat test row is gone; that start is picked from the scenarios in New game
d91f37985 Ground design docs: overwriting one's own designs and weapons
20b2c7501 Ground unit and kit designers: Save says Overwrite over one's own, and stock names are explained
d49d490e3 Faction profile: an overwritten ground design or weapon replaces its entry, and saved units follow its ammunition
761184993 Ground designs: a faction can save over its own unit designs, weapons and engines
61a552366 Ground unit designer: walker legs tuck in beside the hull
a44122075 Ground unit designer: the camera stays near an aircraft going from the cutaway to the outside in its paint
35eb392c2 Ground unit designer: the benchmark looks at aircraft from near by, and notes on the speed and the far camera
4694d06f4 Ground unit designer: the painter looks only at the triangles in each band of rows, and a dragged design fills the lists of the one before
f6edb7f39 Ground unit designer: paint and plate names without garbage for every triangle
6fa8557e5 Ground unit designer: what a hull shows is counted by its edges, and stats need no hash of the scene
179fba377 Ground unit designer: a benchmark of its frames, and pictures with digests to compare two builds
45586bb65 Ground hull: no stub wing crash when a ducted-fan pod's duct reaches over the body
36b6585cf Ground battle maps: tests, previews and documents
08c1efb17 Ground battle window: the 2D and 3D map draw roads, bridges, fords, shores, lava and woods
d7de3ee11 Ground battles: the ground hangs on the place alone, with hills, zones, rivers, roads, bridges and fords
c18eacaa5 Documents: the outside of a ground unit in the designer
7114bd4fc Ground unit designer: the outside in paint, with real wings, tails, struts, round aircraft bodies and fittings on vehicles
944cfd744 Navigator: lists of their own for asteroids and sensor contacts
a66c371a0 Navigator: slides in and out at the right edge, redrawn with the widget kit
28dc7f9f2 Documents: walker legs, rotors, fan pods, ornithopter wings and parts that need research
4f875de91 Ground unit designer: 3D models of legs, tail rotor, ducted fans and beating wings, and sliders for how many
c5f2201c1 Ground parts: walker legs, up to six rotors, ducted-fan pods and ornithopter wings
```
