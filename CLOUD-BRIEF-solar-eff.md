# Cloud brief: Pulsar4X solar efficiency scaling and prefab bands

You are working in the cloud on branch `solar-eff-base` of AdaSoren/Pulsar4x, a snapshot of team DevBranch at `a22177c20`. Work on a new branch `solar-eff` off it.

## Rules
- Read `AGENTS.md` (repo root) first. Match the surrounding code, prefer plain code, and remove code that this change replaces.
- `git fetch origin solar-eff-base && git switch -c solar-eff origin/solar-eff-base`. Commit often as AdaSoren <ada-se5a@mail.grokbot.com>, with **no Co-Authored-By or other AI trailers**. When done, push `solar-eff` to `origin`. If pushing fails (403 or workflow scope), run `git bundle create /tmp/solar-eff.bundle solar-eff-base..solar-eff` and attach the bundle, listing the commits in your final message.
- You are explicitly asked to commit and push this work branch, which overrides the general note in AGENTS.md for this task only. Do not merge, and do not push to `solar-eff-base`, DevBranch, Master or any repository other than AdaSoren/Pulsar4x.
- Do NOT edit `.github/`, `Pulsar4X/lib/DamageSim3D` or `Pulsar4X/lib/OrbitalMath`.
- NPCs follow the same rules as the player (Thrumbbrood solar organs in `GameEngine/Thrumbbrood/ThrumbbroodSettings.cs` included). One shared calculation.
- Before changing a number or a test, check how the system actually works. Flag overlapping or contradictory systems in the report instead of stacking fixes.
- Save compatibility is not needed.
- Tests: Release builds, focused tests for the code you changed plus `--filter "TestCategory=FastCheck"`. Don't run the whole suite. Run dotnet from a directory outside the repo. Report all failures, including ones that look pre-existing. Don't disable tests.
- JSON mod data: basemod plus scenario solar component designs that need it. Leave sol-trade unchanged.
- Update `Pulsar4X/docs/agent-notes.md` (collaborative "we" language).
- Don't stall on small questions: pick a default, note it, and list questions with defaults in the final summary.
- Delete temporary measurement code before finishing. Remove the root file `CLOUD-BRIEF-solar-eff.md` in your final commit.

## Background
The previous change (solar L3) made absorbed power = Area × Σ ∫ star(λ) × eff(λ) dλ, with a trapezium efficiency shape (`EnergySolarGenerationAtb.EfficiencyAt`, `FlatTop`, in `Pulsar4X/GameEngine/Energy/`; integral in `EnergySolarGenProcessor.cs` `AbsorbedPower`). The designer graph uses the same code.
The efficiency numbers are still the old tech formulas with a hard cap, e.g. in `Pulsar4X/GameData/basemod/TemplateFiles/energy.json`:
- Solar array Best Efficiency: `Min(100, 3.74 * TechData('tech-panel-efficiency') * ((TechData('tech-panel-bandwidth') * 0.5) / PropertyValue('Bandwidth')))`, Worst = Best × 0.5.
- Prefab/fold-out solar (`DBargsSolar`, about lines 2173 and 3107, also installations.json construction office/prefab habitat): `Min(100, 2.03 * TechData('tech-panel-efficiency') * ((TechData('tech-panel-bandwidth') * 0.5) / 300))` with a fixed 300 nm band.
- `tech-panel-efficiency` data = `12 + 3 × Level` (max level 25), `tech-panel-bandwidth` = `200 + 100 × Level`. At level 5 of both techs the best array already roughly doubled its old output, and the cap is hit at quite low levels.
- Solar farm: default band 300 nm falls below the bandwidth slider's minimum from bandwidth tech level 5.

## What we want
1. **No clamping.** Compute the panel's theoretical maximum (all the star's light that falls inside its band, i.e. ∫ star(λ) over the band), and multiply by an efficiency factor. The efficiency factor (and the trapezium shape under it) must be **below 100% by construction**, not by `Min(100, …)` / `Math.Min` / `Clamp`. Remove those caps.
2. **Tech scales towards a ceiling.** Efficiency tech should raise the factor with diminishing returns towards a realistic ceiling below 100% (pick a sensible ceiling, e.g. somewhere in the 60–90% range for the top level; choose and justify it against real multi-junction cells). Consider changing `tech-panel-efficiency` data to be the efficiency fraction/percent itself rather than a raw number multiplied by constants like 3.74 and 2.03. The bandwidth trade-off (wider band lowers peak efficiency) must also never push the factor to or past 100%, including on the narrowest allowed band. Check whether the bandwidth factor still makes sense now that a wider band genuinely collects more light; flag or adjust it.
3. **Prefabs get more general as we tech up.** Prefab / fold-out panels' band should widen with Solar Panel Bandwidth tech instead of staying fixed at 300 nm, so prefabs become more reusable and less specialised. Fix the solar farm default band falling below the slider minimum the same way (default follows tech).
4. **Balance.** Keep stock panels at starting tech in Sol within about 5% of today's output, and starting colonies' solar about the same. The Warp Tech Freighter must keep its item 73 margin (needs 164.5 kW, currently 183.0 kW; `Item73FreighterPowerTests`). Keep a smooth progression between levels. Report output at levels 0, 5, 10 and 25 before and after.
5. Update tech and component descriptions (no "never above 100 %" if it's now structural; describe the ceiling). Search for other hardcoded solar efficiencies and `Min(100` around solar.

## Tests
- A test that no panel at any tech level, at the narrowest and widest allowed bands, reaches 100% efficiency.
- A test that prefab band widens with bandwidth tech.
- Focused tests (`SolarAt1AUTests`, `SolarSpectrumTests`, `SolarDesignCapabilityTests`, `Item73FreighterPowerTests`, `EnergyTechTests`, and related) plus FastCheck.

## Final summary
- Branch and commits, or the bundle path.
- The new efficiency model and ceiling, with before/after tables: stock panels at 1 AU, tech values, and output by tech level (0/5/10/25).
- Freighter output and margin; starting colonies' solar before and after.
- Test counts and failures; overlapping systems found; what to test; questions with defaults.
