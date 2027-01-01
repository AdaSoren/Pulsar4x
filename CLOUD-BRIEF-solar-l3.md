# Cloud brief: Pulsar4X overlap audit L3, solar panel spectrum

You are working in the cloud on branch `solar-l3-base` of AdaSoren/Pulsar4x. It is a snapshot of team DevBranch at `fbf6569f2`. Work on a new branch `solar-l3` off it.

## Rules
- Read `AGENTS.md` (repo root) first. Match the surrounding code, prefer plain code, and remove code that this change replaces.
- Work on a new branch `solar-l3` off `solar-l3-base`. Create it with `git fetch origin solar-l3-base && git switch -c solar-l3 origin/solar-l3-base`. Commit often as AdaSoren <ada-se5a@mail.grokbot.com>, with **no Co-Authored-By or other AI trailers**. When done, push `solar-l3` to `origin`. If pushing fails (403 or workflow scope), run `git bundle create /tmp/solar-l3.bundle solar-l3-base..solar-l3` and attach the bundle, listing the commits in your final message.
- You are explicitly asked to commit and push this work branch, which overrides the general note in AGENTS.md for this task only. Do not merge, and do not push to `solar-l3-base`, DevBranch, Master or any repository other than AdaSoren/Pulsar4x.
- Do NOT edit `.github/`, `Pulsar4X/lib/DamageSim3D` or `Pulsar4X/lib/OrbitalMath`.
- NPCs follow the same rules as the player. Use one shared calculation rather than a separate NPC version.
- Before changing a number or a test, check how the system actually works. Flag any overlapping or contradictory systems in the report instead of stacking fixes.
- Save compatibility is not needed; don't spend effort keeping old saves loading.
- Tests: Release builds, focused tests for the code you changed plus the FastCheck category. Don't run the whole suite. Run dotnet from a directory outside the repo:
  - `dotnet test <repo>/Pulsar4X/Pulsar4X.Tests/Pulsar4X.Tests.csproj -c Release --filter <ClassName>`
  - `dotnet test <repo>/Pulsar4X/Pulsar4X.Tests/Pulsar4X.Tests.csproj -c Release --filter "TestCategory=FastCheck"`
  - Report all failures, including ones that look pre-existing. Don't disable tests to get a pass.
- JSON mod data: edit basemod only, plus scenario solar component designs that need the same efficiency adjustment. Leave sol-trade unchanged.
- Mark related open notes in `Pulsar4X/docs/agent-notes.md` as fixed, and add a short open note for anything relevant that remains. Write notes in collaborative language ("we").
- Don't stall on small questions. Pick a sensible default, note that it is a default, and put remaining questions in the final summary, each with its default.
- Delete temporary measurement tests before finishing. Remove the root file `CLOUD-BRIEF-solar-l3.md` in your final commit so it isn't imported with the change.

## L3. Solar panels compute the share of the spectrum they cover, then ignore it
### Current behaviour
`EnergyGenHotloopProcessor.AbsorbedPower` (`Pulsar4X/GameEngine/Energy/EnergySolarGenProcessor.cs`) is used both by the game and by the designer's `SolarAt1AU` (`Pulsar4X/Pulsar4X.Client.Host/Designer/SolarAt1AU.cs`). It computes `overlapFraction` and never uses it. Each star emission's whole magnitude is multiplied by an efficiency interpolated from the distance between the overlap centre and the panel peak. A panel touching only a sliver of the band therefore takes the whole flux.

### 1. New absorption model
- Like the sensor graph, treat each star emission as a **triangle spectrum** (`WavelengthMin`, `WavelengthAverage`, `WavelengthMax`; `EMWaveForm`). It is zero at min and max, peaks at the average, and its **area equals its Magnitude in W/m²**, so the peak height is `2 × Magnitude / (WavelengthMax − WavelengthMin)`.
- The panel's efficiency curve is a triangle on a base over its absorption band: **BestEfficiency** at its `WavelengthAverage` (peak), falling linearly to **WorstEfficiency** at `WavelengthMin` and at `WavelengthMax`, and **zero outside** the band. Use the actual distance from the peak to each edge, which also handles an off-centre peak. Efficiencies are stored as percentages.
- **Absorbed power = Area_m2 × Σ over emissions ∫ star(λ) × eff(λ) dλ.**
- Integrate exactly (both curves are piecewise linear; split at every breakpoint) or numerically with enough steps. Keep it cheap, since this is in a hot loop: avoid allocations, and cache per panel and star if needed. If caching, account for efficiency changes and for the flux changing with distance.
- Handle zero-width or one-sided degenerate bands sensibly.
- Check how the sensor code does its triangle overlap. `SensorTools.InBandShare` (`Pulsar4X/GameEngine/Sensors/SensorRecever/SensorTools.cs`) computes the share of a triangle signal inside a receiver band. `SensorTools.DetectonQuality` uses that share and takes the receiver's threshold at the overlap centre, which is not the same as integrating a product. Reuse a shared helper if one exists rather than writing a second one, or extract a small shared piece if it fits naturally. Don't change sensor behaviour. **Flag the overlap** in your report.
- The game and the designer must continue to use this single calculation. Remove the unused `overlapFraction`.

### 2. Designer graph
- Add a sensor-style graph to the **solar panel component designer** (`Pulsar4X/Pulsar4X.Client.Host/Designer/ComponentDesignDisplay.cs`, near `GuiSolarRows`). Show:
  - the star's spectrum triangle, for Sol or the designer's reference star;
  - the panel's efficiency triangle;
  - the shaded product/overlap;
  - the resulting absorbed **W/m² at 1 AU**.
- Match the look of the existing sensor graph, `Pulsar4X/Pulsar4X.Client/Interface/Widgets/SensorTriangleView.cs`, drawn for sensors in the same `ComponentDesignDisplay.cs`. Reuse its drawing code where practical. Use a legend and clear units, since flux density and efficiency have different units. Draw the solar efficiency triangle pointing upward, as the new model defines it.
- Use the same spectrum and integration data as the calculation. `SolarAt1AU` uses the main star of the system being viewed, else the capital's system; if there is none, fall back to Sol (`SensorDesignPreview.Presets` has a Sun-like preset).
- If you can render a screenshot of the graph, include it and look at it yourself.

### 3. Balance
- Rescale the solar panel efficiencies so **stock panels in Sol keep about today's output (within about 5%)**. Adjust templates, the component template defaults, and any tech that unlocks or improves panels. We also need **any tech and other related values tweaked as needed**.
- Starting points:
  - `Pulsar4X/GameData/basemod/TemplateFiles/energy.json`: `solarArray`, `solar-farm`, `prefab-power`.
  - `Pulsar4X/GameData/basemod/TemplateFiles/installations.json`: prefab infrastructure and construction office, which also create `EnergySolarGenerationAtb`.
  - `Pulsar4X/GameData/basemod/TemplateFiles/techs.json`: `tech-panel-efficiency` (currently `12.0 + [Level] * 3.0`, max level 25), `tech-panel-bandwidth` (`200 + [Level] * 100`), `tech-panel-density`, and the techs that unlock solar panels. The current formulas multiply efficiency by a factor involving bandwidth: `TechData('tech-panel-efficiency') * ((TechData('tech-panel-bandwidth') * 0.5) / bandwidth)`. Check whether that factor double-compensates under the new model, and flag or adjust it.
  - Stock component designs in scenarios, for example `Pulsar4X/GameData/scenarios/warp-tech-start/designs/componentDesigns.json`, and colony data for early-tech, warp-tech-start and hostile-neighbour.
  - Thrumbbrood solar organs have their own efficiencies in `GameEngine/Thrumbbrood/ThrumbbroodSettings.cs`; NPCs follow the same rules.
  - Search for other hardcoded solar efficiencies, including NPC design generation and UI descriptions.
- Check panels at starting and higher tech levels, not only the default level. Preserve the progression between levels. If a resulting efficiency would exceed 100%, report it and say what you did.
- Check that the **Warp Tech Freighter still has its item 73 margin**: it needs 164.5 kW and had 182.8 kW in Sol (11% margin). See `Pulsar4X/Pulsar4X.Tests/Item73FreighterPowerTests.cs`.
- Check that the **starting colonies' solar output doesn't shift much**.
- Related open note is in `Pulsar4X/docs/agent-notes.md` (2026-12-24, job star-types-1224); mark it fixed.

### Tests
- An exact-value test of the new integral for a simple case.
- A test that a narrow panel on the star's tail makes much less than one at the peak.
- A test that the designer and the game agree.
- Then run focused tests (for example `SolarAt1AUTests`, `SolarDesignCapabilityTests`, `Item73FreighterPowerTests`, `EnergyTechTests`, `TargetBodyPreviewTests`) plus FastCheck.

Measure the "before" values with a small temporary metrics output; don't run the whole suite as a baseline.

## Final summary
- Branch and commits, or the bundle path.
- What changed in the calculation, reuse of sensor code, any caching, and the designer graph (with screenshot path if any).
- **Before/after table of every stock panel's output at 1 AU**, and of **any tech values changed**, including other efficiency values changed.
- Warp Tech Freighter output and margin, and starting colonies' solar before and after.
- Test counts and any failures.
- Overlapping or contradictory systems found.
- Anything not done, a short what-to-test list, and questions with a default for each.
