# RelentlessOldMan

Just some personal tools I felt like sharing — free, as-is, use them however you like. 🪝

### Dev / AI
- 🪝 **[Hooker](https://github.com/RelentlessOldMan/Hooker)** — a pixel-mascot taskbar widget that auto-approves Claude Code prompts per session and shows, at a glance, which one needs you.
- 👁️ **[ClaudeWatch](https://github.com/RelentlessOldMan/ClaudeWatch)** — a tiny colored HUD for Claude Code: model, context usage, directory, and current tool at a glance.
- 🧭 **[CodeCompass](https://github.com/RelentlessOldMan/CodeCompass)** — a fully-local code search & navigation engine that cuts the tokens an AI coding agent spends finding code: lexical + symbolic + semantic, memory-mapped, no GPU or cloud.
- 🔪 **[CodeCarver](https://github.com/RelentlessOldMan/CodeCarver)** — *(WIP, not yet real-world tested)* carves a huge, messy repo down to only the code needed to build & run one thing: reachability slicing generalized to any language and your build config, at both file and function level.
- 🧬 **[CodeSpawner](https://github.com/RelentlessOldMan/CodeSpawner)** — a deterministic generator of synthetic code corpora for stress-testing indexers, search, and carvers at 100 GB+ scale (giant >1 GB headers amid tens of thousands of tiny files), with a machine-checkable ground-truth manifest. Feeds CodeCompass and CodeCarver.
- 🔀 **[CodeDiffer](https://github.com/RelentlessOldMan/CodeDiffer)** — an agent-first 2-/3-/n-way diff tool for VERY large trees (~100 GB, >1 GB files, local or over a network share): a walk→hash→reason→hunks cost funnel with block-level giant-file diffs and bounded, paged output, verified against a CodeSpawner ground-truth contract.
- 📡 **[Discordinator](https://github.com/RelentlessOldMan/Discordinator)** — a CLI + MCP server that relays messages between AI coding sessions on different machines through a private Discord server: one bot, per-project channels, new-only handoff, and ✅ read-acks.
- 🚦 **[ComputeWarden](https://github.com/RelentlessOldMan/ComputeWarden)** — a machine-wide coordination service over MCP that stops multiple AI agents and build tools from saturating one machine at once: cooperative, lease-based reservations plus auto-detected heavy processes, via a local daemon and a thin MCP adapter.
- 🧰 **[ToolBelt](https://github.com/RelentlessOldMan/ToolBelt)** — a zero-dependency, cross-platform C# utility library: 180+ small, heavily-tested drop-in helpers across 22 focused divisions (collections, numerics, text, graphs, intervals, async, signal, statistics, and more).
- 📶 **[SignalForge](https://github.com/RelentlessOldMan/SignalForge)** — signal generation, DSP and measurement, built twice (Python and C#) and checked against shared test vectors.
- 🧾 **[TranscriptAnalyzer](https://github.com/RelentlessOldMan/TranscriptAnalyzer)** — find out what running Claude Code sessions in parallel really costs, from your own transcripts: every request priced at API list rates, and the cache-rebuild cost split by cause.

### Dev / AI Demos
- 🎬 **[DemoForge](https://github.com/RelentlessOldMan/DemoForge)** — capture what a Claude agent actually did on a real task, freeze it, and render it into records, slides, and a narrated, captioned video, without re-running the agent or inventing a single action. Ships with ClaudeDemoKit: ten engineering demos (MATLAB/Octave, Python, logs, spreadsheets, specs) built around one Kalman-filter story.
- 🐾 **[FunctionTraceDemo](https://github.com/RelentlessOldMan/FunctionTraceDemo)** — automatic compiler-based function tracing for C/C++ (Clang/LLVM): enter/exit, parameters, and return values injected at build time with zero source changes, built up as `-finstrument-functions`, a custom LLVM pass, and a libclang descriptor generator.
- 🔌 **[ChatbotAddonDemo](https://github.com/RelentlessOldMan/ChatbotAddonDemo)** — a reference demo of adding AI to a legacy Windows desktop tool (.NET/WPF): an opt-in chat assistant with approvals for anything that writes files or drives hardware, MCP access for coding agents via the console tool, and the customer paying for their own tokens, with diagrams and decision records explaining why.

### Hardware Fiddling
- 🔧 **[SeggerJlinkDemo](https://github.com/RelentlessOldMan/SeggerJlinkDemo)** — run unmodified Lauterbach PRACTICE (`.cmm`) debugger scripts on a SEGGER J-Link. `cmmrun scan` turns any script collection into an anonymized, shareable report (commands, call graph, where dynamic macros get their values), and `cmmrun check` says which scripts, call trees included, could run and what blocks the rest. Interpreter and J-Link backend in progress.

### Music
- 〰️ **[Subtap](https://github.com/RelentlessOldMan/Subtap)** — a single-file, dependency-free desktop tool for retiming song captions (`.srt`) by ear: waveform, tap-sync, and per-line deltas.
- ▶️ **[Subsync](https://github.com/RelentlessOldMan/Subsync)** — a single-file, dependency-free Windows tool that plays a song's captions (`.srt`) back as keystrokes, driving a lagging synced-lyric display back into time by hand. Sibling to Subtap.

### Rhythm Gaming
- 🎮 **[NoteSight](https://github.com/RelentlessOldMan/NoteSight)** — an offline auto-charter that turns audio into playable charts for StepMania/ITGmania (`.sm`) and Beat Saber by detecting onsets and beat grids. Local, Python-only, no external system dependencies.
- 💖 **[SimplyLoveMods](https://github.com/RelentlessOldMan/SimplyLoveMods)** — quality-of-life mods for the Simply Love StepMania theme: a one-press "Just Play" start, a speed mod that sticks, a pause menu, live projected and max-possible score that light up at star pace, and session step stats.

### Magic: The Gathering
- 🃏 **[Cardinator](https://github.com/RelentlessOldMan/Cardinator)** — a single-file, no-install Windows app for making custom Magic-style cards: look a card up on Scryfall for its text and real art (or make your own), drop in art, pick a frame — including full-art — and export print-ready PNGs and 3×3 print sheets.

### Fitness
- 💓 **[HeartRateMonitor](https://github.com/RelentlessOldMan/HeartRateMonitor)** — your live heart rate from a Bluetooth chest strap as a big always-on-top number over your game: zone colors, a live graph, and CSV/TCX recording.

### Video Game Optimization
- 🟡 **[Pacman Pattern Finder](https://github.com/RelentlessOldMan/PacmanPatternFinder)** — finds memorable, timing-tolerant Pac-Man patterns by letting MAME play the game headless under Lua control: a beam search over no-reverse routes, then every turn replayed 1–4 frames late to keep only the forgiving ones. Includes a 5–20 pattern and a level 21+ full clear with both fruits.
- 💊 **[Dr. Mario Combo Finder](https://github.com/RelentlessOldMan/DrMarioComboFinder)** — finds the biggest single-pill combos in NES Dr. Mario that don't break the game: a beam search over pill placements plus a 6502 timing model of the big-combo glitches, every winner proven in Mesen 2. Records: 13 kills with no second controller, 20 with standard pad values on controller 2, 23 (594,600 points) with any value.
- 🎯 **[OverwatchStadiumCalc](https://github.com/RelentlessOldMan/OverwatchStadiumCalc)** — tells you what to buy in Overwatch Stadium for the money you have: every legal build searched against item stats and prices read from the in-game armory, for max DPS, the 0.5 s Super Visor burst, or max Weapon Power, Ability Power or Attack Speed, with fire rate and reload timed from a recording of the ammo counter. Soldier: 76 for now.

### Tabletop Game Simulation
- 🎲 **[FarkleSim](https://github.com/RelentlessOldMan/FarkleSim)** — finds the best way to play Farkle with exact math and millions of simulated games, then boils it down to four rules you can remember (577.8 points a turn against 580.9 for perfect play), with the odds of a Farkle, of making 500, and of winning from any score.
- 🎴 **[FlipSevenSim](https://github.com/RelentlessOldMan/FlipSevenSim)** — finds a simple, card-counting-free strategy for Flip 7 by simulating millions of games to 200: a stop number for each table size, adjustments for the score, and where your Flip Three should go, boiled down to six rules (54.2% of 2-player games won against a fixed stop number).

### Elsewhere
- 🌐 [RelentlessOldMusic.com](https://relentlessoldmusic.com/)
- 🎵 [RelentlessOldMusic (YouTube)](https://www.youtube.com/@RelentlessOldMusic)
- 💼 [LinkedIn](https://www.linkedin.com/in/barney-anda-9655a3277/)
