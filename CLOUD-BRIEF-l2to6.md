# Cloud brief: Pulsar4X overlap audit L2, L4, L5 and L6

You are working in the cloud on branch `audit-l2to6-base` of AdaSoren/Pulsar4x. It is a snapshot of team DevBranch at `fbf6569f2`. Work on a new branch `l2to6` off it.

**Leave L3 (solar panels and the spectrum) out.** It is still waiting for a decision.

Another cloud job (m5m6l1) also changes storage transfer and ordnance attributes. Keep your changes focused so the two can be merged.

## Rules
- Read `AGENTS.md` (repo root) first. Match the surrounding code, prefer plain code, and remove code that this change replaces.
- Work on a new branch `l2to6` off `audit-l2to6-base`. Create it with `git fetch origin audit-l2to6-base && git switch -c l2to6 origin/audit-l2to6-base`. Commit often as AdaSoren <ada-se5a@mail.grokbot.com>, with **no Co-Authored-By or other AI trailers**. When done, push `l2to6` to `origin`. If pushing fails (403 or workflow scope), run `git bundle create /tmp/l2to6.bundle audit-l2to6-base..l2to6` and attach the bundle, listing the commits in your final message.
- You are explicitly asked to commit and push this work branch, which overrides the general note in AGENTS.md for this task only. Do not merge, and do not push to `audit-l2to6-base`, DevBranch, Master or any repository other than AdaSoren/Pulsar4x.
- Do NOT edit `.github/`, `Pulsar4X/lib/DamageSim3D` or `Pulsar4X/lib/OrbitalMath`.
- NPCs follow the same rules as the player. Use one shared calculation rather than a separate NPC version.
- Before changing a number or a test, check how the system actually works. Flag any overlapping or contradictory systems in the report instead of stacking fixes.
- Save compatibility is not needed; don't spend effort keeping old saves loading.
- Tests: Release builds, focused tests for the code you changed plus the FastCheck category. Don't run the whole suite. Run dotnet from a directory outside the repo:
  - `dotnet test <repo>/Pulsar4X/Pulsar4X.Tests/Pulsar4X.Tests.csproj -c Release --filter <ClassName>`
  - `dotnet test <repo>/Pulsar4X/Pulsar4X.Tests/Pulsar4X.Tests.csproj -c Release --filter "TestCategory=FastCheck"`
  - Report all failures, including ones that look pre-existing. Don't disable tests to get a pass.
- JSON mod data: edit basemod only. Leave sol-trade unchanged.
- Mark related open notes in `Pulsar4X/docs/agent-notes.md` as fixed, and add a short open note for anything relevant that remains. Write notes in collaborative language ("we").
- Don't stall on small questions. Pick a sensible default, note that it is a default, and put remaining questions in the final summary, each with its default.
- Delete temporary measurement tests before finishing. Remove the root file `CLOUD-BRIEF-l2to6.md` in your final commit so it isn't imported with the change.

## L2. Removing a part recalculates before the part is gone
### Current behaviour
- `Entity.RemoveComponent` (`Pulsar4X/GameEngine/Engine/Entities/Entity.cs`, around lines 183–196) calls each attribute's `OnComponentUninstallation` (`IComponentDesignAttribute`), then `ComponentInstancesDB.RemoveComponentInstance`, then `ColonyLayouts.Removed` and `ReCalcProcessor.ReCalcAbilities`.
- Transfer and storage recalculation happens inside uninstall hooks (`CargoTransferAtb.OnComponentUninstallation` calls `StorageSpaceProcessor.RecalcVolumeCapacityAndRates`), while the part is still listed. The cached capacity and rates therefore keep the removed part until something else recalculates. A colony whose Spaceport is destroyed keeps its transfer rate and range, and a ship that loses a cargo hold can keep its capacity.

### Fix
- Recalculate once **after** the instance is removed, either through a post-remove hook or by having those attributes defer their recalculation. Keep one recalculation when a part has several storage/transfer attributes.
- Check **every** uninstall hook for the same pattern (search for `OnComponentUninstallation`), and fix the ones that recalculate from the entity's component list. Some hooks intentionally uninstall or remove their own state and may need the instance to still be present, so don't blindly move all of them. List what you checked and changed in the summary.
- Overlap found on this base: `CargoStorageAtb.OnComponentUninstallation` is currently empty. After a destroyed hold is removed, `DamageResultApplier` and `MagazineCookOff` separately call `StorageSpaceProcessor.ShrinkAfterHoldLost`, which dumps cargo that no longer fits as salvage crates. Make sure ordinary removal and destruction both end with the correct capacity, without double-subtracting or losing the existing salvage behaviour for destroyed holds. Flag any other workaround that becomes redundant.
- Add tests: **a ship that loses a cargo hold loses its capacity**; **a colony that loses its Spaceport loses its transfer rate and range**. Check the values immediately after removal, without a manual recalculation.
- Related open note: "Removing a component recalculates before the part is gone". Existing related tests include `CargoMaxVolumeShrinkTests`, `CargoSpaceTests`, `CargoTransferRateTests` and `SpaceportShuttlebayTests`.

## L4. A dead second migration path
- Colonists now move only through `ColonyMigrationDB` / `MigrationBook.Refresh` and the Passengers goals.
- `MarketListing.Relocation` (`Pulsar4X/GameEngine/Logistics/MarketBook.cs`) still has checks in about 13 GameEngine files (about 39 uses: `MarketBook`, `RunMarketPlan`, `GameProjector`, `PriceIntel` and others), but nothing posts such a listing any more.
- Remove the dead flag and all its branches. Treat it as false wherever a branch remains. Also remove its mirrored API field (`Relocation` in `Pulsar4X/Pulsar4X.Api/Snapshots.cs`) and the client branches that only exist for market relocation listings, if they derive from this flag.
- Check before deleting: not every occurrence of "relocation" is necessarily this flag. Keep the live migration system and any UI badges or text it still uses (`Pulsar4X/Pulsar4X.Api/MigrationLabels.cs`).
- Remove tests that only test the dead flag, and keep the live-behaviour assertions in tests that mix both (for example `MarketHistoryTests`, `PassengerTransportTests`, `WarehousePhase2Tests`). Run the market, migration and passenger tests affected by the change.

## L5. Morale recovery between clashes is written twice
- `ClashState` (`Pulsar4X/GameEngine/GroundCombat/ClashState.cs`, around line 3032) and `InteriorClash` (`Pulsar4X/GameEngine/GroundCombat/InteriorClash.cs`, around line 725) each contain the same end-of-clash morale recovery step:
  `GroundRations.AfterRest(…, Math.Clamp(Morale + morale, 0, 100), HungryDays, Rules.Battle)`
- Pull that step into **one shared function used by both**, for example in `GroundRations`. This is a refactor: behaviour must stay the same.
- The two places calculate `morale` somewhat differently beforehand (quiet beats, steady beats, rally). Check whether any more of the surrounding code is truly shared, and flag remaining differences instead of silently changing behaviour. `GroundBattle` also calls `GroundRations.AfterRest` for nightly rest; leave that alone unless it is clearly the same step.
- Run focused tests for open and interior ground clashes.

## L6. Stale open notes
In `Pulsar4X/docs/agent-notes.md`, mark these two open notes done, following the file's existing convention for done notes:
- **"Manoeuvre burns do not count for sensors or the hit replay"**: `EngineThrottle.Of` now reads `NewtonSimpleMoveDB`. The remaining part belonged to overlap audit M4 (damage facing), which has already been fixed.
- **"Cargo transfer: bays' whole-number rates add, their ranges average"**: `StorageSpaceProcessor.Combine` now sums double rates and takes the longest range.
Verify each briefly against the code before marking it done.

## Final summary
- Branch and commits, or the bundle path.
- What changed for L2, L4, L5 and L6, including the uninstall hooks checked for L2.
- Test counts and any failures.
- Overlapping or contradictory systems found.
- Anything not done, a short what-to-test list, and questions with a default for each.
