# Cloud brief: Pulsar4X overlap audit M5, M6 and L1

You are working in the cloud on branch `audit-m5m6l1-base` of AdaSoren/Pulsar4x. It is a snapshot of team DevBranch at `fbf6569f2`. Work on a new branch `m5m6l1` off it.

## Rules
- Read `AGENTS.md` (repo root) first. Match the surrounding code, prefer plain code, and remove code that this change replaces.
- Work on a new branch `m5m6l1` off `audit-m5m6l1-base`. Create it with `git fetch origin audit-m5m6l1-base && git switch -c m5m6l1 origin/audit-m5m6l1-base`. Commit often as AdaSoren <ada-se5a@mail.grokbot.com>, with **no Co-Authored-By or other AI trailers**. When done, push `m5m6l1` to `origin`. If pushing fails (403 or workflow scope), run `git bundle create /tmp/m5m6l1.bundle audit-m5m6l1-base..m5m6l1` and attach the bundle, listing the commits in your final message.
- You are explicitly asked to commit and push this work branch, which overrides the general note in AGENTS.md for this task only. Do not merge, and do not push to `audit-m5m6l1-base`, DevBranch, Master or any repository other than AdaSoren/Pulsar4x.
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
- Delete temporary measurement tests before finishing. Remove the root file `CLOUD-BRIEF-m5m6l1.md` in your final commit so it isn't imported with the change.

Do the three fixes below, preferably as separate commits. Short code paths starting with `GameEngine/` are under `Pulsar4X/`.

## M5. Ordnance racks count as shuttlebays
### Current behaviour
- The basemod `ordnance-cargo-hold` template carries a `Pulsar4X.Storage.CargoTransferAtb` (`DBArgsXfer` in `Pulsar4X/GameData/basemod/TemplateFiles/ordnance.json`).
- Several systems treat any part with a `CargoTransferAtb` as a shuttlebay: `StorageSpaceProcessor.CalcRateAndRange` / `Combine` (`Pulsar4X/GameEngine/Storage/StorageSpaceProcessor.cs`), `SalvageOps.ShuttleRangeOf`, `CargoShuttles.BaysOf`, and `ShipCrew` (work crew).
- A missile magazine therefore also counts as a cargo shuttlebay, and it turns off the no-bay fallback (`CargoStorageDB.DefaultTransferRate`, 1 kg/s). A warship whose only "bays" are two 2.5 t racks transfers cargo at about 0.056 kg/s; the same ship without the racks gets 1 kg/s. The map also draws a shuttlebay for it, and salvage gives it a shuttle range.

### Fix
- Give the ordnance rack its own reload attribute instead of `CargoTransferAtb`, so it no longer counts as a shuttlebay **anywhere**:
  - `StorageSpaceProcessor.CalcRateAndRange` / `Combine`, including the no-bay 1 kg/s fallback (`WorkingBays`, `DesignBays`);
  - `SalvageOps.ShuttleRangeOf`;
  - `CargoShuttles.BaysOf`;
  - `ShipCrew` work crew;
  - the map's shuttlebay drawing (`GameEngine/Damage/ShipMapModels.cs`, `GameEngine/Ships/Hulls/HullShipModel.cs`, etc.).
  - Search all code for `CargoTransferAtb` to find further consumers (designer, packing, layout footprints, API). The new attribute must not inherit from `CargoTransferAtb` in a way that lets those checks still pick it up.
- Magazine reloading must keep working. Trace both how launchers reload from magazines and how missiles are transferred into a ship.
- Existing tests: `Pulsar4X/Pulsar4X.Tests/Storage/OrdnanceRackTransferRateTests.cs`. `RackOnlyShip_LoadsMissilesAtItsKgPerSecond` loads missiles between ships using the racks' general cargo transfer rate, and `ShipWithRacksAndAShuttlebay_SumsTheirKgPerSecond_AndTakesTheLongestRange` adds rack rates to shuttlebay rates. Update the old expectations to the new behaviour, while keeping coverage that missiles can still be loaded and magazines reloaded.
  - Default: ordinary cargo on a rack-only ship uses the 1 kg/s no-bay fallback. If loading missiles between ships still needs the rack's own rate, use the new reload attribute for that missile-only path; choose the simplest consistent rule and explain it. General cargo must remain 1 kg/s.
  - Update designer descriptions and labels that say the rack adds to the ship's cargo transfer rate. Keep the kg/h to kg/s conversion where the rack's own rate is still used.
- Add a test: **a warship whose only racks are ordnance racks transfers cargo at 1 kg/s and has no shuttle range**. Also check that it has no cargo shuttle bays, and keep a test for a ship with a real shuttlebay.
- Related open note: "Ordnance racks count as shuttlebays…" in `Pulsar4X/docs/agent-notes.md`.

## M6. Ground Training Base ignores its own power and staff
### Current behaviour
- Industry, mining, research, water and air scale output by power × staff × needs. `ProductionEfficiency` (`Pulsar4X/GameEngine/Industry/ProductionEfficiency.cs`) uses `ColonyPowerProcessor.Satisfaction`, `Workforce.Share` and `ColonyNeeds.OutputFactor`; `ResearchProcessor.ResearchPowerEfficiency` does similar.
- `GroundTraining.RunDays` (`Pulsar4X/GameEngine/GroundCombat/GroundTraining.cs`) uses only `TrainingPlaces`, `CourseMonths`, the target and the civilians. Yet the base draws 10 kW and books 20 staff. During a blackout or in an occupied colony, soldiers keep graduating at full speed while factories next door slow down or stop.

### Fix
- In `GroundTraining.RunDays`, multiply `ratePerDay` by the same three factors as `ProductionEfficiency`: **power satisfaction for the base's power tier × Workforce.Share × ColonyNeeds.OutputFactor**.
- `ColonyNeeds.OutputFactor` already includes `ColonyOccupations.OutputShare`. Do not multiply by occupation a second time.
- The `ground-training-base` template in `Pulsar4X/GameData/basemod/TemplateFiles/installations.json` has `PowerConsumerAtb` with tier **2 = PowerTier.Control**. Use the base's actual power tier rather than industry's. Use the staff tier at which the base's staff are actually booked (check `Workforce`; the base's power tier suggests `StaffTier.Control`). Each base row stores `ComponentId`, which can be used to look up the installed component.
- Don't add industry-only factors (infrastructure, sectors, practice, crew). Keep enrollment and graduation behaviour otherwise unchanged. If the UI separately reports an expected training rate, make it agree.
- Add tests showing that **training slows in a blackout** and **training slows in an occupied colony**. Existing tests are in `Pulsar4X/Pulsar4X.Tests/GroundCombat/GroundTrainingAndUpkeepTests.cs`.
- Related open note: "A Ground Training Base trains without power or staff".

## L1. Fuel density lives in two places
### Current behaviour
- Cargo volume uses the processed material's `VolumePerUnit` in `Pulsar4X/GameData/basemod/TemplateFiles/materials.json`:
  - `rp-1`: 0.0009446885, i.e. 1,058.5 kg/m³;
  - `fissile-fuels`: 0.0000531915, i.e. 18,800 kg/m³.
- Damage scenes fill tanks by PartMat densities (`Pulsar4X/GameData/basemod/TemplateFiles/particleMaterials.json`): RP-1's kerosene/LOX mix is about 1,027.8 kg/m³, and `fissile-fuels` links to `uranium-oxide` (10,970 kg/m³). A full RP-1 tank holds slightly more fuel by cargo volume than its damage-scene contents.
- Methalox and `ntp` were already aligned.

### Fix: derive from part material
- Derive `VolumePerUnit` for fuel resources from their linked PartMat(s) **at load time**, so one source of truth remains. Remove the hand-entered values for derived fuels, or replace them if removal is impossible and explain why.
- Include every fuel cargo resource in `fuel-storage`: `rp-1`, `methalox`, `hydrolox`, `ntp`, `fissile-fuels`, `xenon-propellant` and `argon-propellant`. Check other fuel resources such as `fusion-fuel` too and report what you did with them.
- For a single linked material, use `ProcessedMaterialBlueprint.PartMatUniqueID`: `VolumePerUnit = MassPerUnit / density`.
- For a mixture (`Composition`, mass fractions), add the volumes: `VolumePerUnit = MassPerUnit × sum(fraction_i / density_i)`, normalised as `ShipSceneBuilder.StoredGoods` does. Don't use a mass-weighted average of densities.
- Check that methalox (currently about 819.5 kg/m³) and `ntp` (70.85 kg/m³) come out the same, apart from rounding.
- Known overlap: `xenon-propellant` and `argon-propellant` have no PartMat link of their own. `Pulsar4X/GameEngine/Ships/Shapes/ContentsMaterials.cs` maps them to liquid xenon (2,942 kg/m³) and argon (1,395 kg/m³), but says the density is replaced by the cargo's own. Cargo densities are 2,000 and 1,388.9 kg/m³; xenon is described as compressed. Deriving xenon from liquid xenon would be a large gameplay change. Default for xenon: add a compressed-xenon PartMat with the current 2,000 kg/m³ density and link to it, keeping one source of truth without changing xenon storage; derive argon from liquid argon. Report this and list it as a question with that default.
- Apply the derivation after mods and scenarios have merged, so files loaded in any order work, and before faction cargo libraries copy the materials. Starting points: `Pulsar4X/GameEngine/Engine/Modding/ModLoader.cs` (around `ApplyModGeneric<ProcessedMaterial>`), `ModDataStore.ProcessedMaterials`, and `Pulsar4X/GameEngine/Factions/FactionDataStore.cs`. Check validation that requires a volume, remote-client data and any serialization back to JSON.
- Add a test tagged `[Category("FastCheck")]` that **every fuel's cargo density equals its PartMat density**.
- Changing fuel density changes full-tank fuel mass and Δv. Another cloud job (item 75) is rebalancing armour against pre-M3 Δv; don't retune armour here. Report the Δv effect instead.
- Related open note: "Fuel resource densities that do not match their PartMats".

## Final summary
- Branch and commits, or the bundle path.
- What changed for M5, M6 and L1.
- For L1, a table of every fuel: previous cargo density, new cargo density, PartMat density, and notable effects on stock ships.
- For M6, which power and staff tiers were used.
- Test counts and any failures.
- Overlapping or contradictory systems found.
- Anything not done, a short what-to-test list, and questions with a default for each.
