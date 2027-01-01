# gk-content

Original Keepverse content: names, flavour text, narrative, and the authored
registries that describe the game's own world.

- **Working rules:** [AGENTS.md](AGENTS.md)

## What belongs here

| Path | What it is |
|---|---|
| `packs/keepverse/**` | The original content pack. Empty at the start. |
| `content/**` | Authored display content: names, descriptions, almanac entries. |
| `**/_registry/**` | Hand-authored registries. |
| `**/_exemplars/**` | Hand-authored exemplars. |

## What does NOT belong here

- **The PvZ-Fusion corpus** → `gk-data`. That is derived content from another
  game; this is ours.
- **Numbers a balance pass changes** → `gk-core/data/tuning`.
- **Generator code** → `gk-forge`. A generator that emits content lives with the
  generator, not with its output.

## Two hard boundaries

1. **Never hand-edit generated content.** Anything carrying
   `_meta.model` / `promptVersion` / `batch` provenance is a generator's output.
   Fix the generator, regenerate, commit the diff. Editing it forks the corpus
   from its source and the next run reverts you.
2. **This repo is public and carries the game's written identity.** Its
   original authored content is not derived from any third-party game.

## Licence

**AGPL-3.0, deliberately not MIT.** MIT would let anyone reuse the game's names
and text commercially. (`gk-assets` carries MIT — that is a separate, recorded
risk, and the plan does not depend on it.)

## Contributing

Issues and pull requests are welcome: [contributing guide](https://github.com/keepverse/gestatome-workspace/blob/main/CONTRIBUTING.md).
