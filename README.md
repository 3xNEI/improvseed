# ImprovSeed

**Grow game content from your own drawings. No diffusion, no rig.**

ImprovSeed is a framework for one method, **Pollination**. You draw the parts by hand. ImprovSeed grows thousands of candidates from them, an automatic judge (autoQC) prunes the broken ones, and the survivors are grafted where they're needed: a walk cycle, a flower field, a street. Every frame, plant and wall it shows is built only from the parts you drew. Nothing is painted by a model.

Mission and philosophy: [MISSION.md](MISSION.md).

## Pollination

1. **Ground truth.** The artist draws the atoms: a character's parts in eight views, a flower's petals and stems, a street's walls, doors and windows. Only the artist changes ground truth.
2. **Seed.** A short, readable set of rules: gaits and moods, how petals make a flower, how walls make a street.
3. **Grow and prune.** Each round grows thousands of candidates from the seed. autoQC prunes them with named, measured checks, and planted faults test the checks themselves.
4. **Graft.** The survivors are bound where they're needed, then carried to other characters, species and places.

It works like a genetic algorithm whose body is always the artist's own drawing, so it can explore how things move and combine, never what they look like. The artist stays editor-in-chief: one human rating outranks every automatic score.

## Modules

| Module | Grows | Status | Repo |
|---|---|---|---|
| [ImprovPose](modules/pose) | movement for cut-out characters drawn in 8 views: walks, jogs, runs, turns, dances | in production since Nov 2026 | [improvpose](https://github.com/3xNEI/improvpose) |
| [ImprovPlant](modules/plant) | plants from drawn petals, stems and leaves, assembled bottom-up and grouped into fields | experimental | [improvplant](https://github.com/3xNEI/improvplant) |
| [ImprovPlace](modules/place) | streets from drawn walls, doors and windows, in true perspective | early | [improvplace](https://github.com/3xNEI/improvplace) |

Each module is its own repository, linked here as a git submodule. The modules share the method and its rules, not code.

## Get it

```sh
git clone --recursive https://github.com/3xNEI/improvseed
```

Already cloned without `--recursive`? Run `git submodule update --init`. Each module also clones on its own, and its README says how to run it: one command, a browser tab, no install.

## The Orchard

The Orchard is ImprovSeed's ongoing implementation: one world where the plants and characters live together, running live in the browser at [3xnei.games](https://3xnei.games). Its eight characters, its plants and its buildings are drawn by hand by Pedro, the artist behind 3xNEI. They aren't in these repositories: the code is open, the art stays the artist's.

## Draw your own orchard

1. **Draw your atoms.** Characters as GIMP `.xcf` files (one group per view, one layer per part) for ImprovPose. Plants as `.psd` files with their parts on separate layers for ImprovPlant. Walls, doors, windows and floors as `.png` files for ImprovPlace.
2. **Run a module** on them and let it grow a round.
3. **Rate what it grows.** Your ratings outrank autoQC, and the next round breeds from what you kept.

What you draw, and everything grown from it, is yours: see [ARTISTS.md](ARTISTS.md).

## Add a module

A module applies Pollination to a new kind of content. It needs:

| Piece | What |
|---|---|
| `README.md` | what it grows, and how to run it with one command |
| `SPEC.md` | the artist's rules (which override everything), the data contracts, the pipeline |
| a generator | grows candidates from the artist's atoms |
| an autoQC | prunes them with named checks, and planted faults that measure those checks |
| `.gitignore` | keeps the artist's art and generated data out of git |

The code runs from its own folder, with no absolute paths and no character-specific code.

## How it's made

ImprovSeed is built by one artist with a staff of AI agents from several model makers. They write code, run rounds and check each other's work, and every commit names the agent, the exact model and the tools it had. The artist decides what ships. Contributions from people and agents are welcome; a human reviews what merges.

Earlier working names for the framework were ImprovBlueprint and ImprovDNA.

## Licence

- **Code:** [Apache License 2.0](LICENSE). Keep [NOTICE](NOTICE) with any redistribution.
- **Art and orchards:** [ARTISTS.md](ARTISTS.md). Your drawings, and everything grown from them, belong to you.
