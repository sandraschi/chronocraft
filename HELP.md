# ChronoCraft Help & User Guide

## Get Started

**What is ChronoCraft?**
ChronoCraft is a 3-tier Pure-Rust System-Dynamics and Monte Carlo Scenario
Simulator. You draw stocks (quantities that accumulate) and flows (rates that
fill or drain them), link stocks back into flow rate expressions as feedback,
and integrate the model forward with an RK4 solver. A seeded Monte Carlo engine
replays the model up to 10,000 times with random shocks and paints p10/p50/p90
percentile bands on a fan chart.

It provides 6 integrated sub-app workbenches in the left sidebar:
1. **Canvas Studio** -- drag stocks and flows, link feedback, seed presets
   (`population`, `inventory`, `epidemic_sir`).
2. **Sliders & Parameters** -- lumped parameters with min/max sliders.
3. **Fan-Chart Viewer** -- Monte Carlo p10/p50/p90 bands on a native fan chart.
4. **Runs & Scenarios** -- save, list, and compare scenarios plus
   one-parameter sensitivity sweeps.
5. **Assistant Chat** -- local-first chat over the automation interface.
6. **Help (F1)** -- 6-tab interactive documentation.

### First steps

1. **Start the app.** Double-click `start.bat` (or run `.\start.ps1`).
2. **Load a model.** In Canvas Studio, seed the `population` preset: logistic growth toward a
   carrying capacity. Stocks and flows appear on the canvas.
3. **Change a parameter.** In Sliders & Parameters, move the `growth` slider; the run follows the
   new value.
4. **See the spread.** Open the Fan-Chart Viewer and run Monte Carlo: the p10, p50 and p90 bands
   show how far the outcome moves under random shocks.
5. **Compare.** In Runs & Scenarios save the model as `baseline`, change a parameter, save it as
   a variant and compare the two end states.

## Functions

- **Model presets**: `population` (logistic growth with carrying capacity),
  `inventory` (stock with inflow orders and outflow demand), `epidemic_sir`
  (susceptible/infected/recovered feedback loop).
- **Rate expressions**: variable lookup (stock ids, parameter names, `t` for
  time), `+ - * /`, `min(a,b)`, `max(a,b)`, `clamp(x,lo,hi)`,
  `step(t,level)`, `pulse(t,start,width,height)`.
- **SQLite Persistence**: Auto-saves stocks, flows, links, parameters, and named
  scenarios to `%LOCALAPPDATA%\chronocraft\chronocraft.db` (or `--db <PATH>`).

## Usage

### In the window

Seed `epidemic_sir` in Canvas Studio, set the infection parameter in Sliders & Parameters, run
the Fan-Chart Viewer, then save the result as a scenario in Runs & Scenarios. Every step has a
CLI and MCP equivalent below.

### CLI
```powershell
chronocraft-mcp status --json
chronocraft-mcp run-simulation --steps 200 --dt 0.05
chronocraft-mcp run-monte-carlo --runs 1000 --seed 42
chronocraft-mcp sensitivity --param growth --from 0.05 --to 0.2 --steps 5 --target stock_population
chronocraft-mcp save-scenario --name baseline
chronocraft-mcp compare --baseline baseline --variant challenge
```

### MCP Server (`2026-07-28` stdio)
```powershell
chronocraft-mcp --mcp
```
Exposes 11 MCP tools: `chrono_status`, `chrono_summary`, `run_simulation`,
`run_monte_carlo`, `list_scenarios`, `save_scenario`, `compare_scenarios`,
`sensitivity_sweep`, `set_param`, `add_stock`, and `add_flow`.

## Tips

- Rate expressions can read any stock id, any parameter name, and `t` (model
  time). A flow with no source stock draws from outside the model; a flow with
  no target stock drains to outside the model.
- Keep `dt` small relative to your fastest rate (try `dt 0.01` for stiff
  feedback loops) and check the analytic decay test tolerance if unsure.
- Press `Ctrl+K` for the Command Palette, `F1` for Help, and `Ctrl+MouseWheel` to zoom the UI.
- Use the same `--seed` to get the same Monte Carlo bands again; change it to see how stable
  the bands are.
- Save a scenario before you experiment; `compare` then shows exactly what your change did.
- `sensitivity` sweeps one parameter across a range in one command, faster than moving a slider
  by hand.

## Other Crafts

ChronoCraft is part of the `sandraschi` Pure-Rust ArtCraft ecosystem alongside
`graphcraft`, `mathcraft`, `robotcraft`, `smbcraft`, `gamecraft`, and `lenscraft`.

- No data is exchanged with these crafts yet (as of 2026-12-13); ChronoCraft works on its own
  database.

## Common Pitfalls & Safety

- **A model, not a forecast.** The fan chart shows how your model spreads under random shocks.
  It says nothing about the real world beyond what you put into the stocks, flows and
  parameters.
- **Too large a time step gives wrong curves.** If a run oscillates or explodes, halve `dt`
  (`--dt`) and run again; when the result no longer changes, the step is small enough.
- **Changes are saved at once.** Stocks, flows, links and parameters go straight into
  `%LOCALAPPDATA%\chronocraft\chronocraft.db`. Save a scenario first if you want to get back.
- **Agents can change the model.** Over MCP, `set_param`, `add_stock`, `add_flow` and
  `add_link` edit the same kind of model; save a baseline scenario before letting an agent
  work on it.
- **Big Monte Carlo runs take time.** 10,000 runs of a large model keep the CPU busy; try 1,000
  first.

## Planned Extensions

No feature roadmap in this repo (as of 2026-12-13). The open items in
`mcp-central-docs/projects/chronocraft/README.md` are repo chores: a CI workflow and packaging.
