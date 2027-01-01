# gk-content — agent guide

Original Keepverse content: names, flavour, narrative, and the authored
registries. **Private.**

Workspace rules: `../AGENTS.md`. Docs: `../docs/`.

## Rules specific to this repo

- **This repo is private, always.** It carries the game's written identity and is
  outside any "make this public" gate. That is a decision, not an oversight.
- **Never hand-edit generated content.** Anything with `_meta.model` /
  `promptVersion` / `batch` provenance is a generator's output — the generator
  lives in `gk-forge`. Fix it there, regenerate, commit the diff.
- **Author by hand only where the shape says so:** `**/_registry/**`,
  `**/_exemplars/**`, and hand-authored kinds.
- **The PvZ-Fusion corpus does not belong here.** It is `gk-data`. This repo is
  ours; that one is derived from another game.
- **Numbers a balance pass would change do not belong here** — they are
  `gk-core/data/tuning`.
- **A pack is not a licence to invent vocabulary.** A new content kind is a
  reviewed change to a closed enumeration, with its own test, exactly like a code
  enum.

## Licence

**AGPL-3.0, deliberately not MIT.** MIT would let anyone reuse the game's names
and text commercially. (`gk-assets` carries MIT — a separate, recorded risk.)
