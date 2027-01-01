# Cloud brief: Pulsar4X item 75, belt armour and thinner stock armour

You are working in the cloud on branch `item75-base` of AdaSoren/Pulsar4x. It is a snapshot of team DevBranch at `fbf6569f2` and includes the item 47 R4 hull contouring. Work on a new branch `item75` off it.

## Rules
- Read `AGENTS.md` (repo root) first. Match the surrounding code, prefer plain code, and remove code that this change replaces.
- Work on a new branch `item75` off `item75-base`. Create it with `git fetch origin item75-base && git switch -c item75 origin/item75-base`. Commit often as AdaSoren <ada-se5a@mail.grokbot.com>, with **no Co-Authored-By or other AI trailers**. When done, push `item75` to `origin`. If pushing fails (403 or workflow scope), run `git bundle create /tmp/item75.bundle item75-base..item75` and attach the bundle, listing the commits in your final message.
- You are explicitly asked to commit and push this work branch, which overrides the general note in AGENTS.md for this task only. Do not merge, and do not push to `item75-base`, DevBranch, Master or any repository other than AdaSoren/Pulsar4x.
- Do NOT edit `.github/`, `Pulsar4X/lib/DamageSim3D` or `Pulsar4X/lib/OrbitalMath`.
- NPCs follow the same rules as the player. Use one shared calculation rather than a separate NPC version.
- Before changing a number or a test, check how the system actually works. Flag any overlapping or contradictory systems in the report instead of stacking fixes.
- Save compatibility is not needed; don't spend effort keeping old saves loading.
- Tests: Release builds, focused tests for the code you changed plus the FastCheck category. Don't run the whole suite. Run dotnet from a directory outside the repo:
  - `dotnet test <repo>/Pulsar4X/Pulsar4X.Tests/Pulsar4X.Tests.csproj -c Release --filter <ClassName>`
  - `dotnet test <repo>/Pulsar4X/Pulsar4X.Tests/Pulsar4X.Tests.csproj -c Release --filter "TestCategory=FastCheck"`
  - Report all failures, including ones that look pre-existing. Don't disable tests to get a pass.
- JSON mod data: edit basemod only, plus any scenario design files named in this brief. Leave sol-trade unchanged.
- Mark related open notes in `Pulsar4X/docs/agent-notes.md` as fixed, and add a short open note for anything relevant that remains. Write notes in collaborative language ("we").
- Don't stall on small questions. Pick a sensible default, note that it is a default, and put remaining questions in the final summary, each with its default.
- Delete temporary measurement tests before finishing. Remove the root file `CLOUD-BRIEF-item75.md` in your final commit so it isn't imported with the change.

## Background
Overlap audit M3 changed armour mass and material cost to come from the layout skin. That made thickly armoured ships much heavier and cut their Δv. R4 then smoothed the hulls and shifted armour mass again. Keep M3 and rebalance by thinning armour.

## (a) Belt armour
- Give ship armour two thicknesses of the same material: **side (belt)** and **top/bottom (dorsal/ventral)**.
- Pick the thickness per hull panel from its normal. In the ship frame, +X is the nose, +Y is port and +Z is dorsal. If the panel faces mostly up or down, use the top/bottom thickness; otherwise use the side thickness. Default rule: if the unit normal has `abs(n.Z) >= sqrt(1/2)` (within 45 degrees of vertical), it is top/bottom; every other panel, including bow and stern caps, is side. Use one shared classifier everywhere.
- Combat hits arrive in the map plane: `Pulsar4X/GameEngine/Damage/ShipFacing.cs`, `ShipFacing.ImpactFrom`, drops Z (`ToShipFrame`). Top and bottom are therefore rarely hit.
- The ship designer gets exactly two armour thickness numbers. Both default to the **current single value**, so a ship whose two values are equal behaves and weighs the same as now. Data that specifies only one thickness likewise uses that value for both.
- Armour mass stays the M3 calculation, now per panel: **sum over panels of (layout skin area × that panel's thickness × density)**. See `ShipDesign.LayoutArmorMass` and `ShipDesign.HullSkinAreaM2` in `Pulsar4X/GameEngine/Ships/ShipDesign.cs`; `ShipDesign.ArmorDensity` gives the density. Material cost must follow the same mass. Reuse the same skin panels rather than adding a second area calculation.
- Both thicknesses must reach combat, not just mass. Check every affected consumer: design data and cloning (`ShipDesign.Armor`, `ShipDesign.Clone`, `ShipDesignEdit`), designer and API, damage scene and its cache/hash (`ShipSceneCache`), damage and breaches, aerobraking, salvage and UI stats.
- Known overlap to check: `ShipSceneBuilder.AddArmor` builds plan armour, and `ShipSceneBuilder.Geometry3D` currently builds upright plates for each outline edge; `ShipSceneBuilder.ZoneOf` only assigns bow, broadside and stern. The default damage engine is the vendored DamageSim3D plugin. `Pulsar4X/lib/DamageSim3D/README.md` says armour is taken per zone from `Geometry3D` plates, and a zone with no plates (dorsal and ventral today) takes the thickest zone's armour. It may already support dorsal and ventral `HullZone` plates. Verify by firing at top/bottom and side panels with both DamageSim3D and the simple damage engine. If the vendored plugin cannot represent the split exactly, get as close as the existing contract allows and report the limitation; don't edit the vendored library.
- Check edge cases such as zero on one of the two values (`ShipDesign.IsUnarmoured` currently looks only at the single thickness), and aerobraking, which reads one thickness (`GameEngine/Ships/AerobrakeHeatLimit.cs`). Pick sensible defaults and report them.
- Add tests for panel classification, per-panel mass and cost, equal values matching the old single-thickness result, and combat using the two thicknesses.

## (b) Thin the stock armour
- Thin the Warp Tech Starship's 13 mm steel (stored as 12.75 mm; `default-ship-design-starship` in `Pulsar4X/GameData/scenarios/warp-tech-start/designs/shipDesigns.json`) and all nine Expanse warships' armour (`Pulsar4X/GameData/scenarios/expanse-flashpoint/designs/shipDesigns.json`).
- Use belt armour where it helps: keep the sides stronger and make the top and bottom thinner. Keep some meaningful armour on both.
- Each of those ships' Δv should land within about **15%** of its pre-M3 value below. Prefer keeping as much side protection as fits within that range.
- Change armour thickness only; don't add fuel, swap materials or change engines to hit the target. Leave other stock ships' values alone unless their data needs a mechanical conversion.
- If a target can't reasonably be reached, report that.

### Pre-M3 Δv
Measured by running stock metrics at `a0fe87c7d`, immediately before the M3 merge `13e8716cb`. The values are the designer's full-tank Δv: the last positive-count Newtonian engine's exhaust velocity × ln((dry mass + fuel capacity) / dry mass), as in `ShipDesignWindow`, using `ShipDesign.MassPerUnit` and `StorageSpaceProcessor.CalculatedMaxStorage`. Sensor Sat has no Newtonian engine.

| Scenario | Ship (design id) | Armour | mm | Dry mass (kg) | Armour mass (kg) | Pre-M3 Δv (m/s) | Target ±15% (m/s) |
|---|---|---|---:|---:|---:|---:|---:|
| Early Tech | Starship (early-ship-design-starship) | stainless-steel-armor | 0 | 16,019 | 0 | 11,858 | leave alone |
| Early Tech | Newton Tug (early-ship-design-newton-tug) | plastic-armor | 1 | 41,324 | 45 | 14,728 | leave alone |
| Early Tech | Lunar Prospector (early-ship-design-lunar-prospector) | plastic-armor | 1 | 37,090 | 74 | 15,794 | leave alone |
| Warp Tech | Cargo Courier (default-ship-design-courier) | plastic-armor | 1 | 53,139 | 135 | 13,653 | leave alone |
| Warp Tech | Freighter (default-ship-design-freighter) | plastic-armor | 1 | 89,581 | 227 | 9,722 | leave alone |
| Warp Tech | Colony Ship (default-ship-design-colony-ship) | plastic-armor | 1 | 76,298 | 134 | 10,266 | leave alone |
| Warp Tech | Tanker (default-ship-design-tanker) | plastic-armor | 1 | 114,242 | 135 | 12,670 | leave alone |
| Warp Tech | Sanctum Adroit Gunship (default-ship-design-gunship) | plastic-armor | 3 | 129,636 | 682 | 3,597 | leave alone |
| Warp Tech | Ob'enn Dropship (default-ship-design-dropship) | plastic-armor | 3 | 134,598 | 656 | 3,489 | leave alone |
| Warp Tech | Starship (default-ship-design-starship) | stainless-steel-armor | 13 | 41,345 | 6,264 | 12,382 | 10,525–14,240 |
| Warp Tech | Surveyor (default-ship-design-surveyor) | plastic-armor | 1 | 59,577 | 173 | 9,730 | leave alone |
| Warp Tech | Miner (default-ship-design-miner) | plastic-armor | 1 | 57,006 | 400 | 9,879 | leave alone |
| Warp Tech | Sensor Sat (default-ship-design-sensorsat) | plastic-armor | 1 | 296 | 19 | 0 | leave alone |
| Warp Tech | Prospector (ship-design-lode-prospector) | plastic-armor | 1 | 51,634 | 304 | 10,603 | leave alone |
| Warp Tech | Crust Surveyor (default-ship-design-geo-surveyor) | plastic-armor | 1 | 50,973 | 154 | 10,649 | leave alone |
| Expanse | Truman-class Dreadnought (flashpoint-ship-truman) | stainless-steel-armor | 20 | 366,381 | 64,763 | 7,665 | 6,515–8,814 |
| Expanse | Leonidas-class Cruiser (flashpoint-ship-leonidas) | stainless-steel-armor | 22 | 114,480 | 18,711 | 11,679 | 9,928–13,431 |
| Expanse | Xerxes-class Destroyer (flashpoint-ship-xerxes) | stainless-steel-armor | 15 | 76,239 | 10,001 | 10,659 | 9,060–12,258 |
| Expanse | Donnager-class Battleship (flashpoint-ship-donnager) | aluminium-armor | 34 | 319,143 | 42,990 | 8,119 | 6,901–9,337 |
| Expanse | Tachi-class Corvette (flashpoint-ship-tachi) | aluminium-armor | 40 | 89,736 | 13,895 | 10,086 | 8,573–11,599 |
| Expanse | Morrigan-class Patrol Destroyer (flashpoint-ship-morrigan) | aluminium-armor | 50 | 85,515 | 12,182 | 10,255 | 8,716–11,793 |
| Expanse | Tynan-class Heavy Gunship (flashpoint-ship-tynan) | stainless-steel-armor | 15 | 232,228 | 41,888 | 9,193 | 7,814–10,572 |
| Expanse | Pella-class Raider (flashpoint-ship-pella) | stainless-steel-armor | 13 | 73,356 | 9,902 | 10,795 | 9,176–12,415 |
| Expanse | Skiff-class Gunboat (flashpoint-ship-skiff) | stainless-steel-armor | 12 | 64,391 | 7,893 | 9,829 | 8,355–11,304 |

### Restore the Δv check
In `Pulsar4X/Pulsar4X.Tests/ExpanseCombatScenarioTests.cs`, `EveryStockWarship_HasThickenedArmour_ThatCostsUnderFivePercentDeltaV` currently only asserts `loss > 0`, and still requires each ship to have at least its old thickened armour. Restore a meaningful Δv check for all nine warships against the pre-M3 table (within 15%), rename the test as needed, and replace the obsolete minimum-thickness assertions with checks that the ships still carry armour. Also cover the Warp Tech Starship's Δv in a focused test.

Note an existing difference: that Expanse test measures spawned ships with the fuel they start with. Some Expanse ships start with more fuel than the designer formula counts (pre-M3 Donnager: designer 8,119 m/s, spawned 10,355 m/s), and some spawned ships have a different dry mass. Compare like with like: use the designer calculation above for the table. Report this overlap.

## (c) Closed bay doors
- Closed bay doors count as armour. Verify that the damage/combat side treats them as armour too, and **fix it if not**.
- Starting points: `Pulsar4X/GameEngine/Ships/Layout/BayDoorSpans.cs`, `ShipSceneBuilder.AddArmor`, `ShipSceneBuilder.Geometry3D`, `ShipArmorBreaches`, and `DesignModel3D` (which draws each closed door as an armour plate, `DoorPlateName`). The plan and 3D scene currently cut armour away over bay door spans, while M3's mass still counts the whole skin. Check whether this leaves an unprotected gap in combat for both the default DamageSim3D engine and the simple engine.
- A closed door should use the same material and the thickness of the panel it sits on. Track its damage without double-counting armour mass. Default: ships in combat have closed doors unless an existing gameplay state says otherwise. Add a test that fires at a closed bay door and shows it stops or slows the hit like the surrounding armour.

## Final summary
- Branch and commits, or the bundle path.
- What changed for (a), (b) and (c), including whether bay doors already worked in combat.
- A **before/after table for every stock ship** (Early Tech, Warp Tech and Expanse): mass, armour mass and Δv. "Before" is this base branch; "after" is your result. Also list the chosen side and top/bottom thicknesses and the percentage difference from pre-M3 Δv for the rebalanced ships. Measure "before" only with the same small metrics output you use for "after"; no baseline test run is needed.
- Test counts and any failures.
- Overlapping or contradictory systems found.
- Anything not done, a short what-to-test list, and questions with a default for each.
