# Archived games

Hearthfield, Infiltration, Lantern and Tideworn, moved here unchanged on
2026-11-21 at the owner's request. Only `coin_rush` is built and kept current.

**They do not build.** Their last change was on 2026-09-23. Since then the
engine split `scene` from what it draws, moved headers to `aether/spawn`, and
added a recast dependency to `nav`. aether's `dm:dis-0708` lists the errors seen
on 2026-11-16.

Their capture oracles, cost budgets, model contract and asset rules moved here
too, verbatim, so nothing runs them:

- `capture_rules.json`, from `tools/capture_rules.json`
- `model_contract.json`, from `tools/model_contract.json`
- `asset_rules.moved.json`, the archived games' rules from the root file

**To bring a game back:** move its folder to the repository root, add its
`add_subdirectory` line to `CMakeLists.txt` and its name to `GAMES` in
`tools/dev.py`, return its rules to the files above, then fix its build against
the current engine.
