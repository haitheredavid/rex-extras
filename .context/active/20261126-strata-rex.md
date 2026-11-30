# strata as a Rex extra: findings

Question: how much of `~/projects/strata` (Vite/React/three.js Databricks lineage visualizer) can become a Rex extra written only in Lua, focused on Databricks work and spatial views of the data?

Scope fixed by the user:

- **Purity:** Lua plus external CLIs we don't ship (`databricks`, `stty`, `curl`, `date`, `open`). No compiled binary of our own.
- **Data:** live queries through the `databricks` CLI, and strata's existing `*.snapshot.json` files.
- **Deliverable:** this findings doc. No code.

## Summary

- About 70% of strata's logic is pure TypeScript and ports to Lua 5.1 almost line for line: the model, the Databricks ingest and mapping, the graph algorithms, the day simulator, the Spark/utilization simulation.
- The three.js scene, the React UI and the `d3-force` layout don't port.
- Spatial views become text: a 2D Diagram layout on a character grid, braille overviews, gantt and flame bars drawn with block characters.
- Lost: 3D Flow/Stack/Orbit, smooth zoom, animation tweens, perceptual colour gradients.
- Rex supplies what strata had to build itself: windows, splits, overlays, the palette, status, agent-drivable actions. The port splits strata's single screen into Rex blocks instead of rebuilding panels inside one TUI.

## What Rex gives a Lua-only extra

|Capability|Rex surface|Consequence|
|---|---|---|
|Run CLIs, capture output|`rex.exec(argv, {cwd, env, stdin, timeout})` → `{code, stdout, stderr, ok, timed_out}`. Works in config and scripts; in a config action it doesn't block the server, in a script it blocks the script.|`databricks … -o json` output comes back through `rex.json.decode`.|
|Streaming, parallel processes|`rex.exec.start(argv, {stdout=fn, stderr=fn, stdin=true, detach=true})` → handle with `wait/write/close_stdin/kill`.|Parallel `jobs list-runs` fetches (strata uses a pool of 8); the keyboard-reader child (see Component split).|
|Timers|`rex.every`, `rex.after`: `rex do` scripts only, missing in config.|Playback, polling and repaint live in scripts.|
|Files and processes|Full `io`/`os` in scripts; `io.popen` and `os.execute` raise errors.|All process work goes through `rex.exec`.|
|Language|`_VERSION` is `Lua 5.1`, not LuaJIT; also accepts `goto`. No `bit`/`bit32`, no `Intl`, no HTTP client. `table.concat` and `unpack` fail with `registry overflow` on large lists (P0 results).|See Hard limits.|
|Action budget|Actions have 30 s.|Actions only place blocks and ask questions. Fetching never runs in an action.|
|Asking the person|`rex.ui.pick` (≤ 2,000 items; `title/subtitle/detail/icon`), `rex.ui.input`.|Icons `database`, `server`, `clock`, `branch`, `tag` fit tables, warehouses, runs, pipelines, medallion layers.|
|Status|OSC 7501 (`state=idle\|working\|done\|blocked\|error`, `progress`, `app=strata`).|Drives tab spinners, the session picker, the Dock badge, notifications.|
|Placement|`rex.session.new_window/new_split/new_layer/zoom_block`, `rex.layout.block`.|Each strata panel is its own block.|
|Talking to other blocks|Terminal block `write` writes bytes "as if typed"; `format` reads a screen; labels show in `session.view`.|Basis of the state-bus nudge.|
|Events|`rex.on` only in `rex do` scripts. No Databricks events exist.|Watching Databricks means polling the CLI from a script timer.|

Sources: `.context/reference/rex-extension-model.md`; Rex docs `/rex/docs/reference/lua` (`rex.exec`, `rex.exec.start`, "Where each function works").

## Hard limits and how far they bite

|Limit|strata feature hit|Lua-port answer|
|---|---|---|
|No graphics, WebGL, images or custom block types|All of `src/scene/`, `src/world/`, `src/theme/`: 3D Flow, Stack, Orbit, 2D↔3D animation, pulses on wires, build-up time-lapse.|Diagram mode only, on a character grid. Build-up becomes an optional upstream-first reveal on `rex.every`. Pulses become a moving glyph on the selected path only.|
|ANSI colours 0–15 only (`building-with-rex.md` § Design system: truecolor may be remapped, themes can't be read)|Viridis/Magma schemes; 32-colour pipeline palette.|About 12 usable hues plus bold/dim. Lineage depth uses a 5-step ANSI ramp and a legend. Pipelines past 12 share hues by domain, as strata already does past 12.|
|Cell grid ≈ 2×4 braille dots per cell|Large workspaces (608-table shape) don't fit as cards.|Semantic zoom, 3 levels: braille density overview, domain boxes with counts, cards. `hops` focus+context is the main way in.|
|No mouse guarantee|Picking nodes by click.|Keyboard-first: search, next/prev neighbour, hop depth. SGR mouse is a bonus: the terminal accepts modes 1000 and 1006 (DECRQM reports them set). Click delivery itself was not exercised.|
|Lua 5.1 has no bit ops|`src/sim/rng.ts` (`hash32`, mulberry32).|~40 lines of arithmetic `band/bxor/shr/imul32` helpers keep simulated days identical to the web app. Prefer this over a new RNG.|
|No `Intl`/IANA time zones|`src/ingest/databricks/time.ts` (`dayStart`, `dayLength`); `src/sim/schedule.ts` `clock`.|Day boundaries from SQL in the same warehouse: `unix_millis(to_utc_timestamp('<day>', '<tz>'))` for the day and the next. Fallback with `TZ=<tz>`: macOS `date -j -f '%Y-%m-%d %H:%M:%S' '<day> 00:00:00' +%s`; GNU `date -d '<day> 00:00:00' +%s` (no `-j`). Pick by `rex.exec({"uname"})`.|
|No HTTP client|The exporter downloads `EXTERNAL_LINKS` result chunks with `fetch`.|`disposition: "INLINE"` with `format: "JSON_ARRAY"`, plus the existing `inLists` chunking (200–500 ids per statement), so no chunk nears the ~25 MiB inline cap. `rex.exec({"curl", "-sf", url})` for oversized results.|
|Actions have 30 s|The exporter runs for minutes.|Fetches run as a `rex do` script in a block, or detached via `rex.exec.start{detach=true}`, reporting through OSC 7501.|
|No YAML/DBML libraries|Snapshot v1 stores `dbml` and `workflows` (YAML) as strings.|Subset parsers covering only what strata's exporter emits: DBML from `ucToDbml` (~150 lines), block-style YAML from `jobsToWorkflows` with `lineWidth: 0` (~250 lines). Snapshots the extra writes hold `graph` and `workflows_json` as JSON.|
|No sidebar or tab-bar extension|The Navigator can't live in Rex's sidebar.|The Navigator is its own block; status shows through labels and OSC 7501.|
|Lua runtime speed and stack|Layout and render of large graphs.|Plain interpreter: a 1e7-iteration arithmetic loop takes 0.68 s (~15M simple ops/s). The 608-table layout (fkDepth, barycenter sweeps) is O(n·sweeps), well under 100 ms. `table.concat` fails above ~2,550 pieces and `unpack` somewhere between 4,000 and 7,900 values: build each row with its own `table.concat`, join rows in chunks of ≤ 2,000, never `unpack` model lists. Repaint only changed rows.|

## What ports, module by module

Paths under `~/projects/strata/`; LOC excludes tests.

|Verdict|strata path|LOC|Note|
|---|---|---|---|
|Direct|`src/model/types.ts`, `src/model/workflow.ts`|131, 71|Model.|
|Direct|`src/parse/notes.ts`|65||
|Direct|`src/ingest/snapshot.ts`|43|tz check changes.|
|Direct|`src/ingest/databricks/buildSnapshot.ts`|52|Drop the YAML round-trip.|
|Direct|`src/ingest/databricks/ucToDbml.ts`|78|Emit a Graph directly.|
|Direct|`src/ingest/databricks/runsToSchedule.ts`, `nodeUsage.ts`, `statements.ts`, `sql.ts`|108, 47, 34, 35||
|Direct|`scripts/exportArgs.ts`, `scripts/retry.ts`|91, 30|Exporter helpers.|
|Direct|`src/view/deriveView.ts`, `hops.ts`, `paths.ts`, `lineageDepth.ts`, `runOrder.ts`|275, 50, 77, 54, 26||
|Direct|other `src/view/*`|~528||
|Direct|`src/layout/depth.ts`, `src/layout/modes/diagram.ts`|66, 65||
|Direct|`src/sim/schedule.ts`, `spark.ts`, `volume.ts`, `heap.ts`, `runIndex.ts`|342, 277, 135, 52, 58||
|Simplify|`src/layout/modes/flow.ts`|238|Keep `flowBase`/`flowBaseUnit` ordering (fkDepth sub-columns, alternating barycenter sweeps, `splitByHeight`); map to cells.|
|Simplify|`src/ingest/databricks/jobsToWorkflows.ts`|239|Build `Workflows` directly, no YAML.|
|Simplify|`src/ingest/databricks/time.ts`|49|See Hard limits.|
|Simplify|`src/parse/workflows.ts`|362|Logic ports; input is JSON or the YAML subset.|
|Simplify|`src/parse/dbml.ts`|100|Subset parser.|
|Simplify|`scripts/export-databricks.ts`|448|Sequential or `exec.start` pool, INLINE results, `--resume` via the partial JSON.|
|Simplify|`src/sim/rng.ts`|18|Arithmetic bit ops.|
|Simplify|`src/layout/geometry.ts`, `src/layout/gridHash.ts`||Sizes in cells.|
|Replaced|`src/scene/`, `src/world/`, `src/theme/`||Rendering in Rex blocks.|
|Replaced|`src/ui/*.tsx`|Inspector 600, Navigator 459, Timeline 438, ComputeSection 363, …|What each panel shows becomes the spec for a text block.|
|Replaced|`src/store.ts`|608|Plain state table plus the shared state file.|
|Dropped|`src/layout/autoLayout.ts`|195|`d3-force`, Stack mode.|
|Dropped|`src/layout/modes/stack.ts`, `orbit.ts`, `jobs.ts`, `compute.ts`||3D placement.|
|Dropped|`src/layout/layoutClient.ts`, `layout.worker.ts`, `layoutWire.ts`||Web Worker.|
|Dropped|`src/ui/files.ts`|||

Total: ~2.9k TS LOC of pure logic ports. New Lua code: the terminal renderer, the key reader, block coordination, the two subset parsers.

## Databricks layer

- **Auth.** The `databricks` CLI profile only (`--profile`), as in strata's exporter. The extra stores nothing secret. The profile is chosen with `rex.ui.pick` over `databricks auth profiles -o json --skip-validate`, which returns `{profiles: [{name, host, cloud, auth_type, valid, account_id?, workspace_id?}]}`. `--skip-validate` keeps it offline; `valid` is then always `false`, so don't show it. Filter out account-level profiles: their host is `accounts.…` and they have no `workspace_id`.
- **Calls.** Keep the exporter's sequence from `~/projects/strata/scripts/export-databricks.ts`. Every call is `databricks <argv> --profile <p> -o json` through `rex.exec`, wrapped in the `withRetry` backoff (5 attempts, retry on 429/5xx):
  1. `auth env`
  2. `current-user me`
  3. `warehouses list`, then `pickWarehouse`: `--warehouse`, else the first RUNNING, else serverless, else the first.
  4. SQL slice queries.
  5. `jobs list --expand-tasks`
  6. `jobs list-runs --job-id … --expand-tasks --start-time-from/--start-time-to`
  7. `jobs get-run`, `pipelines get`, `clusters get`, `instance-pools get`, `clusters list-node-types`
- **SQL.**
  - Submit: `databricks api post /api/2.0/sql/statements --json '{warehouse_id, statement, wait_timeout:"0s", format:"JSON_ARRAY", disposition:"INLINE"}'`.
  - Poll `api get /api/2.0/sql/statements/<id>` at 250 ms doubling to 2 s, with `rex.sleep` in the script.
  - Cancel with `api post …/<id>/cancel` on timeout or when the person presses `q`.
  - Read further chunks via `api get …/<id>/result/chunks/<i>`.
  - System tables unchanged: `information_schema.tables/columns/table_constraints/key_column_usage/referential_constraints`, `system.access.table_lineage`, `system.compute.node_timeline`, `system.query.history`.
- **Two modes, one model.**
  - **Snapshot export**, a port of the exporter. Writes `~/.local/share/rex-extras/strata/snapshots/<host>-<day>.snapshot.json`. The file is a superset of strata v1 (`kind:"strata-snapshot"`, `version:1`, `dbml`/`workflows` strings kept), so the web app still opens it. It adds `graph` and `workflows_json` as JSON so the Lua side never parses YAML or DBML for its own files.
  - **Live queries** (new, not in strata): what ran or failed in the last N hours (`jobs list-runs`); lineage around one table now (one `table_lineage` query scoped to the table, ± hops); table detail (`tables get`, columns). Results merge into the open model and are cached in the same directory.
- **Reading strata's snapshots.** `rex.json.decode`, then the DBML and YAML subset parsers, only when `graph` is absent. Contract: `snapshotProblem` in `~/projects/strata/src/ingest/snapshot.ts`.
- **Privacy.** Snapshots hold workspace metadata. They live under `~/.local/share/rex-extras/strata/`, never in the repo, matching strata's `snapshots/` gitignore rule.

## Component split for Rex's multiplexer

Strata's single screen maps onto the three layers in `building-with-rex.md` (Lua module / event consumer / program in a block) and its surfaces (window = primary tool, split = companion, layer = transient overlay, palette = one choice).

```mermaid
flowchart LR
  M[lua/strata.lua] --> A[actions]
  A --> C[canvas block]
  A --> N[navigator block]
  A --> I[inspector block]
  A --> D[day block]
  A --> F[fetch block]
  C <--> S[(state-session.json)]
  N <--> S
  I <--> S
  D <--> S
  F --> X[databricks CLI]
  X --> F
  F --> K[(snapshot cache)]
  K --> C
```

|Component|Runs as|Rex surface|Owns|
|---|---|---|---|
|`lua/strata.lua`|Config module|Palette actions, keybinds via `setup{keys}`|Registration only: no API calls at load, no fetching. Titles `Strata: …`, category `Strata`.|
|Canvas|`rex do lua/strata/canvas.lua` in a terminal block, label `strata · lineage`|Centre of the `strata` window, or a split|Diagram layout and render, semantic zoom, selection, hops, join paths. OSC 7501 `idle`.|
|Navigator|`rex do` block, label `strata · navigator`|Left split|Domains and pipelines with show/hide, counts, run strips (`▁▃█`, red failures), filter.|
|Inspector|`rex do` block, label `strata · inspector`|Right split, or a layer|Detail for the selection: table, job, cluster, pipeline. Every name is a jump target.|
|Day|`rex do` block, label `strata · day`|Split under the canvas|Gantt rows per pipeline, eighth-block bars, playhead; playback on `rex.every`; keyboard span select; utilization sparklines; flame chart for the selected job.|
|Fetch|`rex do` block, label `strata · fetch`|Split or window|Exporter port. Prints progress; OSC 7501 `working` with `progress`, then `done`/`error`; closes on Enter.|
|Run watcher (optional)|Detached `rex do lua/strata/watch.lua`, started by `strata_watch`, never at load|None|Polls `jobs list-runs` every 60 s on `rex.every`. Lock per server, as `trail`'s recorder does. Exits once the server is unreachable. OS notification via `rex.exec` (`osascript`) on a new failure.|

Actions:

- `strata_open`: window labelled `strata` with canvas, navigator and inspector as splits.
- `strata_canvas_split`: the canvas beside the focused pane.
- `strata_inspect_overlay`: inspector as a layer.
- `strata_day_split`: timeline under the canvas.
- `strata_search…`: `rex.ui.pick` over cached tables, jobs, pipelines, then focus.
- `strata_focus`: typed args `id`, `up`, `down`, so agents and `rex do strata_focus id=gold.daily_sales` work headless.
- `strata_fetch…`: asks profile, catalogs, day (`rex.ui.pick`/`rex.ui.input`), then opens a fetch block.
- `strata_open_snapshot…`, `strata_watch`.

**Coordination (recommended).**

- One state file per session, `~/.local/share/rex-extras/strata/state-<session_id>.json`, is the source of truth: dataset path, selection, hops, filters, playhead, span. Written atomically (temp file, then `os.rename`).
- The block that changes state writes the file, then nudges siblings: finds them by label prefix `strata ·` in `rex.session.view` and calls `rex.block.call("com.superlogical.terminal", "write", {block_id = id, data = "\27]~"})`. The 3-byte sentinel `ESC ] ~` arrives intact at a raw-mode reader (P0 results). The receiver treats it as "re-read state".
- Palette actions (`strata_focus`, `strata_search…`) write the same file and send the same nudge. Keyboard, palette, agents and sibling blocks share one entry point; actions are the interface.

**Key input inside a `rex do` block.** Lua 5.1 has no non-blocking read.

- Each block starts `rex.exec.start({"sh", "-c", "stty raw -echo </dev/tty; exec cat </dev/tty"}, {stdout = on_keys})` and restores with `stty sane </dev/tty` on exit. Keys arrive as callbacks next to the `rex.every` timers (P0 results).
- The reader also receives terminal replies (DECRQM, mouse reports), so the input parser handles CSI and OSC sequences, not just keys. Chunks may hold several keys at once.

**Layout preset.** `strata_open` builds the window with `rex.layout`: navigator left 22%, canvas centre, inspector right 28%. `strata_day_split` adds the timeline below the canvas at 35%. Every block is labelled so agents and `session.view` can find it. No pane under 5 rows.

## Spatial visualization in text

- **Diagram.** Domains are boxed column groups ordered by `domainRank`; sub-columns follow `fkDepth`, rows follow barycenter order (`flowBaseUnit` in `~/projects/strata/src/layout/modes/flow.ts`, `placeDiagram` in `~/projects/strata/src/layout/modes/diagram.ts`). Mid zoom: one line per card, `name  B` with the medallion chip. Full zoom: a box with up to N columns (keys only / all / header).
- **Edges.** FK edges are solid box-drawing lines (`─│┌┐└┘├┤`) routed orthogonally through inter-column gutters. Lineage edges are dashed (`┄┆`) in the pipeline's hue. Jobs are a `⬡` glyph in the gutter between their reads and writes. Bundle when 6+ wires leave one side, matching strata's trunk rule.
- **Overview.** Braille density map (2×4 dots per cell) of the whole placement with the viewport outlined: the zoom-out level and the minimap.
- **Focus.** `hops(up, down)` dims everything outside the neighbourhood (SGR 2) and bolds the lit set. Join paths render as a vertical chain in the inspector and highlight on the canvas.
- **Colour.** Lineage depth: 5-step ANSI ramp (blue → cyan → green → yellow → magenta) with a legend row. Domain or pipeline: the 12 non-grey ANSI colours.
- **Day timeline.** One row per pipeline, ordered by first run. Bars use `▏▎▍▌▋▊▉█` for sub-cell starts and ends; hatched `░` for setup and queueing; red for failed runs. Playhead is a `│` column. "No runs" rows fold into one.
- **Compute.** Racks become a grid of worker cells (`■` busy, `□` idle). Utilization is a braille sparkline. The flame chart is nested horizontal bars per stage, red for spill and skew.
- **Lost for good.** 3D, camera presets, smooth zoom, tweened mode switches, story/present visuals. Optional: a story as a list of saved state-file snapshots stepped with ←/→.

## How the repo's guides shape it

- **Ladder rungs** (`building-with-rex.md` § Where a capability goes): search and profile/warehouse/day choice → rung 3 (`rex.ui.pick`/`input`); focus and open → rung 2 actions; the watcher → rung 4; canvas, timeline, inspector → rung 5 blocks.
- **Load-time safety** (§ Lua module): `setup` only defines actions and binds keys. The watcher starts from an action.
- **Errors** (§ Lua module): `error("strata: …", 0)`; check every `rex.exec` result's `ok` and every `rex.call` `nil, err`; return quietly on `cancelled`.
- **Host module rule, in Lua:** all Rex wire format in `lua/strata/rex_host.lua` (labels, nudge sentinel, OSC 7501 strings, `session.view` walking); all Databricks CLI argv and JSON shapes in `lua/strata/dbx.lua`. Model and view modules see neither.
- **Conflict with recorded architecture.** `.context/project-context.md` § Architecture: "The Lua module only registers actions and keybinds and spawns the binary; all logic lives in the binary." A Lua-only extra with logic in `rex do` scripts breaks that. Needs a new Durable Decision first: "A Lua-only extra keeps logic in `rex do` scripts under `lua/<name>/`; the config module still only registers actions." The install path `~/.local/share/rex-extras/lua/rex_extras/<name>.lua` gains a sibling `<name>/` directory.
- **Testing gap.** `.context/guides/engineering.md` covers only Rust (`cargo test`). Pure Lua modules (model, view, layout, sim, parsers) need a convention. Recommend plain Lua 5.1 test files run with `rex do lua/strata/test/<x>.lua`, so the runtime matches Rex's. Decision for the user.
- **No shared runtime code between extras** (project-context § Non-Goals). Copy the `check`/`window_of` helpers from the guide template; don't import from panoptes or trail.

## P0 spike results

Run 2026-11-26 on macOS, Rex Server current, against the live server from a terminal block.

|Question|Method|Answer|
|---|---|---|
|Key reader on `/dev/tty`|`rex do` script in a split starts the `stty raw … cat </dev/tty` child; `rex send 'ab'`, `rex send-key Up` into the pane|Yes. Callback got `"ab"`, `"\x1b[A"`; `rex.every` ticks kept running alongside. `rex.stop(0)` from the callback ends the script and the pane.|
|`write` nudge delivery|`rex block call write '{"data":"\u001b]~"}'`, then the same from Lua via `rex.session.view` label walk + `rex.block.call("com.superlogical.terminal", "write", …)`|Yes, both. Reader got `"\x1b]~"` as one chunk. Polling fallback not needed.|
|LuaJIT vs PUC|`rex do -e` probing `jit`, `_VERSION`, `loadstring` of new syntax|Neither stock: `Lua 5.1`, no `jit`, no `bit`/`bit32`, no `//`, `&`, `utf8`, `table.unpack`, but `goto` parses and `%q` emits `\x1b` escapes. Treat as Lua 5.1 + `goto`.|
|Runtime limits found|Bisecting list sizes|`table.concat` raises `registry overflow` between 2,550 and 2,600 pieces; `unpack` between 4,000 and 7,900 values. Element count in tables is unaffected (1e6 numbers, 1e5 strings fine). `rex.json.decode` of the 5.5 MB snapshot: 84 ms; `rex.json.encode` of 7 MB: 53 ms.|
|`databricks auth profiles` shape|`databricks auth profiles -o json --skip-validate`|`{profiles: [{name, host, cloud, auth_type, valid, account_id?, workspace_id?}]}`.|
|SGR mouse|DECRQM (`CSI ? Pm $ p`) after enabling 1000 + 1006|Modes 1000 and 1006 report set; 1002 and 1003 (not enabled in the spike) report reset, so Rex knows them. Clicks not injected (no CLI for it); treat mouse as a bonus until clicked by hand.|
|Linux `date`|`docker run debian:stable-slim` vs macOS, `TZ=America/Los_Angeles`, 2026-10-16|GNU needs `date -d`; `-j` is an invalid option. Both give 1792134000.|
|Found in P1|Porting the parsers|Rex's Lua is a Go implementation, likely gopher-lua (inferred from its `registry overflow` and Go nil-pointer errors). `tonumber("2e3")` is nil while `tonumber("2.0e3")` works. A generic `for` over `(s:gsub(…) .. x):gmatch(…)` crashes with a nil-pointer error; bind the string to a local first. `debug.getinfo(1, "S").source` is the plain path, without `@`.|

## Suggested path

- **P0, spikes.** Done; see P0 spike results.
- **P1, model and loading.** Model, snapshot loader (JSON plus DBML/YAML subsets), `deriveView`, `hops`, `findPaths`, `lineageDepth`. Exit: loading `~/projects/strata/snapshots/dbc-4e3f1d34-c87d-2026-10-16.snapshot.json` in a `rex do` script prints table, pipeline and job counts matching the web app. Model and loader done in `plugins/strata/`: the parsed graph equals the web app's `parseDbml` output field for field on both snapshots and both samples, and `scripts/summary.lua` counts match `buildDataset`. Loading the 5.5 MB snapshot takes ~0.5 s. `deriveView`, `hops`, `findPaths`, `lineageDepth` remain.
- **P2, canvas block.** Diagram layout and renderer; `strata_open`, `strata_canvas_split`, `strata_search…`, `strata_focus`. Exit: focus by palette and by `rex do strata_focus` moves the canvas selection.
- **P3, inspector and navigator blocks, state bus.** Exit: a selection in any block updates the other two.
- **P4, fetch block.** Exporter port. Exit: its snapshot opens in the strata web app.
- **P5, day timeline block, simulator port** (`schedule.ts`, `rng.ts`) for workspaces without a snapshot. Exit: simulated day matches the web app for the same seed.
- **P6 (optional).** Compute views, run watcher, story lists.

## Open questions

- Extra name and directory. Recommend `plugins/strata/`, actions `strata_*`.
- The Lua test convention.
- Must P4 keep web-app compatibility? Recommend yes.
