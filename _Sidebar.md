**[Home](Home)**

**The program**

- [Overview](Overview): the game, the parts of the program and what each one does,
  which systems are built and which are designed.
- [Architecture](Architecture): the rules the code obeys, the layers, `World` and the flow
  of a turn, threads and the GPU.
- [API reference](API-reference): every public type and call in `peo::core`.
- [Tunables](Tunables): every lever in one table.

**Systems**

- [Time and turns](Time-and-turns): substeps, actions, updates, the Dead's slots,
  speculate and commit, input pacing.
- [Scent](Scent): the geodesic field, ageing, rounds, wind, the exact patch.
- [The Dead](The-Dead): units, spawning, the desire field and the weighted draw, crowding.
- [World generation](World-generation): stages, geography, water, settlement sites.
- [Sight and memory](Sight-and-memory): shadowcasting, map memory, Look.
- [Persistence](Saves-and-revisits): the save container and sections, the clock since the
  Event, aftermath curves, revisits.
- [Content](Content): the TOML catalogue and the Python tools that check and derive it.
- [Frontend](Frontend): the SDL3 app, drawing, input, the speculation thread, tilesets.

**The project**

- [Build and test](Build-run-and-test): toolchain, presets, the game's flags and keys, test
  tiers, on-demand suites, `verify.py`, CI, hooks.
- [Development process](Development-process): the Architect and Builder roles, the work
  queue, briefs, reviews, decisions, skills and guard rails.
- [Glossary](Glossary).
