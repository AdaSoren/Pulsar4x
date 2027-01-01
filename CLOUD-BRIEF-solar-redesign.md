# Cloud brief: Pulsar4X solar panel redesign (TRIAL)

You are working in the cloud on branch `solar-redesign-base` of AdaSoren/Pulsar4x, a snapshot of team DevBranch at `1d863c0de` plus this brief. Work only on a new branch `solar-redesign` off it.

This is a **trial**. We are redesigning solar panels from scratch (agreed 1 Jan 2027). We want real design trade-offs, and the rules should make sense to someone who knows how solar panels work. Keep the result on `solar-redesign`; do not merge it anywhere.

## Rules
- Read `AGENTS.md` (repo root) first. Match the surrounding code, prefer plain code, and remove code that this change replaces.
- Work only on `solar-redesign`: `git fetch origin solar-redesign-base && git switch -c solar-redesign origin/solar-redesign-base`. Commit often as AdaSoren <ada-se5a@mail.grokbot.com>, with **no Co-Authored-By or other AI trailers**. You are explicitly asked to commit this work, which overrides the general note in AGENTS.md for this task only.
- Do not merge, and do not change `solar-redesign-base`, DevBranch, Master or any repository other than AdaSoren/Pulsar4x.
- Do NOT edit `.github/`, `Pulsar4X/lib/DamageSim3D` or `Pulsar4X/lib/OrbitalMath`.
- NPCs follow the same rules as the player. Use one shared calculation for players, NPCs, ships, colonies, prefabs and the designer.
- Check how the system actually works before changing a number or a test. Flag any overlapping or contradictory systems in the report instead of stacking fixes or silently changing them.
- No save compatibility is needed; don't spend effort keeping old saves or old saved designs loading.
- Build and test in Release (`-c Release`). Run focused solar, energy and designer tests plus FastCheck (`--filter "TestCategory=FastCheck"`). Don't run the whole suite. Run dotnet from a directory outside the repo:
  - `dotnet test <repo>/Pulsar4X/Pulsar4X.Tests/Pulsar4X.Tests.csproj -c Release --filter <ClassName>`
  - `dotnet test <repo>/Pulsar4X/Pulsar4X.Tests/Pulsar4X.Tests.csproj -c Release --filter "TestCategory=FastCheck"`
  - Report all failures, including ones that look pre-existing. Don't disable tests to get a pass.
- JSON mod data: basemod plus scenario solar component designs and scenario tech lists that need updating. Leave sol-trade unchanged.
- Write design docs and `Pulsar4X/docs/agent-notes.md` in collaborative language ("we", "if we want").
- Don't stall on small questions: pick a sensible default, note that it is a default, and list questions with defaults in the final summary.
- Delete temporary measurement code before finishing. Remove the root file `CLOUD-BRIEF-solar-redesign.md` in your final commit.

## Current code
Paths below are relative to `Pulsar4X/`. Line numbers are approximate and refer to the base.

- `GameEngine/Energy/EnergySolarGenerationAtb.cs`: the panel has `AbsorptionWaveformCapability` (peak wavelength and bandwidth), `BestEfficiency`, `WorstEfficiency`, `FlatTop` and `Area_m2`. `EfficiencyAt` is a trapezium.
- `GameEngine/Energy/EnergySolarGenProcessor.cs`: `EnergyGenHotloopProcessor.SolarAt` sums the panels; `LightAt` collects light from every `SensorProfileDB` emitter, scales it with `SensorTools.AttenuationFactor(distance)` and ignores light under 100 W/m². `AbsorbedPower` integrates light × efficiency using the panel band.
- `GameEngine/Energy/ColonyPowerProcessor.cs`: `SolarPanelOutput` reuses `SolarAt`; colony output is multiplied by `SolarAtmosphereFactor` (`1 / (1 + 1.5 × pressure)`), health and `SunlitShare` from `GameEngine/Energy/ColonySunlight.cs` (day and night).
- `GameEngine/Sensors/SensorRecever/SensorTools.cs`: `StarWaveform`, `BlackbodyWaveform`, `SpectrumAt`, `AttenuationFactor`, `AttenuatedForDistanceList`. Sensors share these.
- `GameEngine/Ships/ShipDesign.cs`, `GetSolarCollectionArea`: validates the old band and efficiency fields. Update its validation to the new data.
- `GameData/basemod/TemplateFiles/energy.json`:
  - Solar Array (`solarArray`, around line 1200; wavelength starts at 1244): `Ideal Absorption Wavelength` (fixed 300–2000 nm) and `Bandwidth` sliders, Best/Worst Efficiency and Flat Top. Mass comes from `tech-panel-density`.
  - Solar Farm (`solar-farm`, around 1973–2020): half the array's efficiency.
  - Prefab Power Generator (`prefab-power`, `DBargsSolar` around 2188): fixed 550 nm centre and half efficiency.
- `GameData/basemod/TemplateFiles/installations.json`: Prefab Infrastructure (`infrastructure`, `DBargsSolar` around 3121) and Prefab Construction Office (`local-construction`, `DBargsSolar` around 3969), the same as the prefab power generator.
- `GameData/basemod/TemplateFiles/techs.json`: `tech-panel-efficiency` (`85 - 184 / (3.7 + [Level])`, max level 25), `tech-panel-bandwidth` (`200 + [Level] * 100`, max 10) and `tech-panel-density`. Electrical Engineering unlocks them. Scenario colonies in `GameData/scenarios/early-tech/colonies.json` and `warp-tech-start/colonies.json` list these techs; check every scenario.
- Thrumbrood solar organs: `GameEngine/Thrumbrood/ThrumbroodOrgans.cs` (around 140) builds panels from fixed values in `GameEngine/Thrumbrood/ThrumbroodSettings.cs` (550 nm, 300 nm band, 24.4 % / 12.2 %, giving 12 % of the Sun's light). Organs grow without tech. Check `SolarTargetOutput_kWPerKg` there and in `ThrumbroodGrowth.cs`.
- Designer: the chart is `Pulsar4X.Client.Host/Designer/SolarSpectrumGraph.cs` (`SolarSpectrum` and `SolarSpectrumView`, currently a green absorbed area). It is shown by `ComponentDesignDisplay.cs` (`GuiSolarGraph` around 700, `GuiSolarLight` with "Tune to star" around 938). Also `SolarAt1AU.cs`, `TargetBodyPreview.cs` (`SolarRows`, `SolarWavelength`), and the star presets in `SensorDesignPreview.cs`. Check the generic designer inputs (`GameEngine/Api/DesignerInputs.cs`, `GameEngine/Engine/Components/ComponentDesigner.cs`) and any browser designer that shows the same component properties.
- Stock designs: `GameData/scenarios/warp-tech-start/designs/componentDesigns.json` (`default-design-solar-farm-6`, `default-design_solarpanel`, `default-design_solarpanel-half`, `default-design_solararray-2/3/4`), used by several scenarios. They set only area and panel count and otherwise take template defaults.
- NPC designs: we found no NPC code that sets panel wavelength or bandwidth itself. NPCs use catalog designs through `GameEngine/Factions/NpcCatalogDesigns.cs`, `GameEngine/Factions/Ai/AiShipDesignSource.cs`, `FactionSpawner.cs` and `GameEngine/Engine/Components/ComponentDesignFromJson.cs`. Check these and search for any other path.

## What we want

### 1. Physics
- Each cell material has a cutoff wavelength (its bandgap). Light redder than the cutoff is lost; light bluer than it is absorbed but only keeps (λ / cutoff) of its energy.
- Each layer's spectral efficiency is therefore a straight ramp from zero at 0 nm up to its maximum at the cutoff, then drops straight to zero. Draw it as a plain lopsided triangle.
- The star spectrum stays the existing blackbody and distance scaling. **See the spectrum discrepancy below before implementing this.**

### 2. Layers (multi-junction)
- Up to 4 layers. The top layer takes light bluer than its cutoff; the rest passes down to the next layer.
- The game sorts the layers automatically, blue (shortest cutoff) on top. The player never orders them.

### 3. Wiring
- **Series** is the default. Stack current = the smallest layer photon current; power = that current × the sum of each layer's bandgap energy (∝ 1/cutoff).
- **Separate wiring** (four-terminal) is an option that costs more and weighs more: each layer contributes its own current × its bandgap energy.
- Reference ideal numbers (before quality) from our model, under a red dwarf at 3200 K / Sol at 5800 K / a blue star at 10000 K:

| Panel | Red dwarf | Sol | Blue star |
|---|---|---|---|
| 1 layer, tuned for Sol (cutoff ~1150 nm) | 31 % | 44 % | 37 % |
| 1 layer, all-rounder (~1275 nm) | 35 % | 44 % | 34 % |
| Series, 3 layers, tuned for Sol (700/1100/2000 nm) | 18 % | 69 % | 21 % |
| Series, 3 layers, tuned for red (1200/1800/2850 nm) | 68 % | 20 % | 5 % |
| Series, 2 layers, tuned for Sol (825/1625 nm) | 23 % | 60 % | 22 % |

- Add a unit test that roughly reproduces these numbers, using the same production calculation as the game.

### 4. Efficiency ceiling
- The efficiency ceiling comes from the physics: never over 100 %, with no clamps.
- Actual efficiency = ideal × cell quality. Quality = material quality × a tech factor from Solar Panel Efficiency (`tech-panel-efficiency`) that approaches about 0.95 without reaching it.
- Materials in one stack can have different qualities. Apply quality once and consistently, and document how (default: each layer's photon current is scaled by that layer's material quality and the tech factor).

### 5. Materials and tech
- Materials come from a list and are unlocked by tech. Replace Solar Panel Bandwidth with a materials tech line. Choose a sensible tech structure, including how the number of layers is unlocked, and note it in the docs and the report.
- Suggested set, with real approximate cutoffs:
  - amorphous silicon ~730 nm (cheap thin film, low quality)
  - CdTe ~855 nm (cheap thin film)
  - crystalline silicon ~1110 nm (starting material)
  - GaAs ~870 nm
  - InGaP ~670 nm
  - germanium ~1850 nm
  - tunable perovskite ~540–830 nm
  - tunable InGaAs ~890–1650 nm
- Each material defines its cutoff (or range), quality, cost per m², mass per m², and rare minerals for the III-V materials. Put these definitions in mod data. Basemod minerals include `silicon` and `rare-earth-elements`; check which existing minerals suit the III-V materials before adding any.
- Tunable alloys are tuned automatically. No manual sliders.
- Keep Solar Panel Density (`tech-panel-density`) in mind: decide how it combines with material mass without applying the same reduction twice, and note the choice.

### 6. Designer UI
- A dropdown for the layer 1 material.
- A second dropdown below it, defaulting to None, greyed out while only one material is researched.
- Further dropdowns appear as more materials are researched, up to 4 and up to the number of layers tech allows.
- Later dropdowns hide materials already used.
- A **"Tuned for"** choice: this star (the designer's selected star), Red dwarf, Sun-like, Blue star, All-rounder. Tunable layers and the converter are optimised for it. Store the optimised values in the design so the panel keeps them when the ship travels.
- A front **down-shift converter** checkbox: unlocked by tech, some cost, loses some light, shifts UV/blue light toward the top cell, and is auto-optimised. Conserving energy is required. Show its cost and its gain under the chosen star. A rear up-converter is later tech, not now.
- A **Wiring** choice: Series (default) / Separate (costlier).
- Remove the Ideal Absorption Wavelength and Bandwidth sliders, and the old "Tune to star" button for solar panels (leave the sensor version alone).
- Chart: the star spectrum, each layer's triangle in its own colour, and the power taken as stacked coloured areas. Each layer absorbs its own slice, so in series scale or otherwise show the current-limited output so that the coloured areas add up to the power the engine computes.
- A bar per layer for its current under the chosen star, with the limiting layer highlighted.
- An output line showing efficiency under a red dwarf, a Sun-like star and a blue star.
- Game and designer must use the same calculation.

### 7. Ground farms and prefabs
- Remove the arbitrary half efficiency: it doubled up with day/night and atmosphere.
- Farms and prefabs instead default to cheap thin-film material. Make at least one cheap thin-film material available at the start so they can default to it.
- Keep day/night (`SunlitShare`, `ColonySunlight`) and `SolarAtmosphereFactor` as they are.
- Prefabs get whatever materials tech allows, becoming more reusable as tech rises. Default: prefabs automatically choose an all-round combination from the unlocked materials and layers.

### 8. Later, not now
- Cell heat losses and the rear up-converter. Do not implement them; note them in the design doc.

### 9. Balance
- The starting Freighter must still power itself at Sol, 1 AU (today 183.1 kW made vs 164.5 kW needed; see `Pulsar4X.Tests/Item73FreighterPowerTests.cs`). Calibrate the starting material and tech so early output is about the same.
- Update stock designs and NPC design code to the new inputs; NPCs follow the same rules as players.
- Thrumbrood solar organs: convert them to the new model, keeping their current output (no improvement). Check other stars as well and report any differences there.
- Flag overlapping systems rather than silently changing them. Known examples: the 100 W/m² cutoff in `LightAt`, and `SensorReceiverAtb.IsEnergyGen`, an older way to make a solar panel out of a sensor, which no basemod part uses (several sensor checks still read the flag). `TargetBodyPreview` uses the fixed `ColonyPowerProcessor.SolarDayFraction` for its ground preview; report it if it disagrees with `SunlitShare`.
- No save compatibility is needed.

### 10. Docs
- Update the solar design doc and any in-game descriptions (templates, techs, tooltips). We didn't find a dedicated solar design doc: the current model is described in `docs/agent-notes.md` ("Solar panels…", 2027-01-01) and parts of `docs/plans/thrumbrood.md` and `docs/plans/designer-log-sliders.md`. Create `Pulsar4X/docs/design/solar-panels.md` if there is none, link it from `docs/master-plan.md`, and update the stale descriptions in the other docs.

## Spectrum discrepancy found while preparing this brief
The reference numbers above come from a true Planck blackbody. The game does not currently use one:
- `SensorTools.StarWaveform` gives a normal star a **triangle** from 300 nm below its Wien peak to 600 nm above it. `SensorTools.SpectrumAt` draws that triangle.
- Sol (5800 K) therefore emits only between about 200 and 1100 nm; the red dwarf (3200 K) about 606–1506 nm; the blue star (10000 K) about 29–890 nm.
- On that spectrum the reference designs give very different results, and the reference series stacks give **0 %** under Sol and under the blue star, because one or more layers receive no light at all. For example, the 1150 nm single layer gives about 70/35/18 % instead of 31/44/37 %.

Default for this trial: solar calculation, automatic tuning and the solar chart use a normalised Planck blackbody at the same star temperature, keeping the same total flux, the existing distance scaling and the existing light cutoffs. Leave the sensors' waveforms and `SensorTools.SpectrumAt` behaviour for sensors unchanged. Handle the other emissions that panels already collect (torches, reflected light, pulsar and accretion-disk emissions) without losing energy, preferably keeping their existing shapes. If this turns out to be impractical, keep the existing spectrum, make the reference unit test use Planck spectra directly, and explain what you did. Either way, put the spectrum choice first in your final summary and in the questions.

Two more things to account for:
- The suggested materials end at 1850 nm (germanium). The reference red-dwarf stack goes to 2850 nm. Decide whether red dwarfs need an additional infrared material or a wider tunable range, and note it.
- If crystalline silicon and a thin film are both available at the start, two materials are researched from the beginning. Still gate extra layers by tech, and grey out the second dropdown while only one layer is allowed.
- Today `SolarAt` computes power separately for each emitter and each emission. Series current limiting is not additive that way. Decide whether to combine the light reaching a panel before taking the minimum (default: combine it), and document it.
- Solar power runs in a hot loop. Optimise designs when they are created or changed, not every tick, and avoid allocations or cache results per panel.

## Tests
- The reference-number unit test described above.
- Tests for automatic layer ordering, series versus separate wiring, material and layer unlocks, automatic tuning staying within material ranges, efficiency staying below 100 % naturally across tech levels, farms and prefabs using thin film without an extra half factor, unchanged day/night and atmosphere, NPC designs following player rules, and designer/game agreement.
- Update existing tests that describe the old trapezium to the new model, keeping the behaviour they were meant to protect.
- Focused tests: `SolarSpectrumTests`, `SolarAt1AUTests`, `SolarDesignCapabilityTests`, `ColonySolarDayNightTests`, `Item73FreighterPowerTests`, `EnergyTechTests`, `TargetBodyPreviewTests`, `ColonyPowerTests`, `EnergyGenFuelTests`, `PrefabAuditTests`, `DesignerSliderTemplateTests`, `TechTreeFoundationTests`, `ThrumbroodTests`, `ThrumbroodSlice2Tests`, and others affected by your changes (also search for `AbsorptionWaveformCapability`, `Ideal Absorption`, `tech-panel-bandwidth`, `solarArray`). Then `--filter "TestCategory=FastCheck"`.
- Known failures on DevBranch: seven tests, six `ColonyBatteryBeforeFuelTests` (the thermal plant gives nothing) and `EmbodiedEnergyTests.Freight_ForAStockShip_FromTheMoveCostHook`. Some other tests also fail: `Day_SpareSolar_StillChargesTheBatteries_WithoutFuel` (`ColonyBatteryBeforeFuelTests`), `AsDesigned_TheSensorAndTheSolarPanel_HaveSupports` and `SolarPanelMovedAft_BesideThe_IsStillHeld` (`Layout/TugDesignerFixesTests`), and two Thrumbrood no-solar tests, `ACreatureWithNoSolarAndNoStore_StarvesInTheDailyPass` and `AYoungCreatureWithNoSolar_StarvesToo` (`Thrumbrood/ThrumbroodSliceATests`). Run these when they touch your changes and note which still fail.

## Balance measurements
For the before/after numbers, record the starting values before changing the calculation, for example with a small temporary measurement test at the start. Only measure the panels and ships needed; don't run the whole suite.

## Screenshots
- Take two screenshots of the actual Solar Array designer: one at starting tech, and one at high tech with 3 layers.
- Use the client's dev autotest under a virtual display, or the tests' headless client. Examples: `Pulsar4X/Pulsar4X.Client.Host/DevTools/DevAutotest.TargetBody.cs` (`--dev-autotest <folder> --dev-autotest-target-body`) already opens the Solar Array and Solar Farm in the Component Designer and saves shots; `Pulsar4X/Pulsar4X.Tests/GroundCombat/HeadlessClient.cs` draws client windows without a display. Check how the existing flags are combined before running.
- Look at the screenshots yourself and fix anything unreadable or cut off.
- Commit the PNGs under `notes/screenshots/solar-redesign/` and include them in the bundle; we will remove that scratch folder later.

## Finish with a git bundle
Pushing is expected to fail with 403. Always finish by creating a bundle:
`git bundle create /tmp/solar-redesign.bundle solar-redesign-base..solar-redesign`
(use `origin/solar-redesign-base` or the base commit if there is no local `solar-redesign-base`, keeping the same range). Verify it with `git bundle verify`, attach the bundle, and list the commits in your final message.

## Final summary
- Branch and commits, and the bundle path.
- What changed: the spectrum choice, the model, materials, tech structure, wiring costs and designer.
- Numbers for stock ships before/after (solar made and power needed), especially the starting Freighter; stock panels, farms and prefabs at Sol 1 AU; Thrumbrood organs; a few panels at higher tech under different stars.
- Screenshot paths with captions.
- Test counts and failures, saying which known failures still fail and which are new.
- Overlapping or contradictory systems found.
- A short what-to-test list.
- Questions, each with its default (up to about 5).
