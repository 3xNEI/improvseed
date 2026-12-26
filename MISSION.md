# ImprovSeed: mission and philosophy

*Draft 5, 14 Dec 2026 (the family of engines is named ImprovSeed; adds ImprovPlace). Pedro's to edit.*

## Mission

**Grow game content from an artist's own drawings, under the artist's own editorship: an alternative to diffusion that keeps authorial intent intact.**

ImprovSeed is built on one method, **Pollination**. The artist plants ground truth, the system grows candidates from it, strict verification prunes them, and the survivors are grafted wherever they're needed. The artist sets the ground truth at the start and keeps the final say over everything that's published at the end.

## The goal: a semantic engine

ImprovSeed is building toward a **semantic engine**: a model that orchestrates game logic and scene composition as one act, without the old conventions of game engines and rigs.

- **No rig.** The joints and sockets are measured from the drawings themselves. Parts keep a stable identity across all eight views.
- **No keyframe timeline.** Motion comes from rules and the evolution over them, checked and kept as clips the artist can read.
- **No game engine in the middle.** The scene is a semantic graph: parts, contact and occlusion policies, states and transitions, the artist's exemplars, graft points, invariants and condensed traces. The graph is both the game logic and the composition: who moves, how, in which view, in what order, how the crowd answers, how the frame is composed. Everything runs in a browser page and exports to plain files any runtime can read.

Each round adds to that graph. The clips that survive, the checks that catch faults and the artist's ratings all teach the model, until it can complete the graph on its own: the next pose, a missing transition, a whole scene, flawlessly and in the artist's hand.

## Pollination, not diffusion

Diffusion models learn a distribution from large image collections, then sample new pixels out of noise to match a prompt. They can resemble an artist's style, but every frame is a fresh guess. Consistency across frames and angles has to be fought for, provenance is opaque, and the artist's intent is approximated rather than kept.

Pollination starts from the opposite end:

| | Diffusion | Pollination (ImprovSeed) |
|---|---|---|
| Starts from | a model trained on many images | the artist's own drawn parts, in eight views |
| Generates | new pixels | motion: how the drawn parts move. No pixel is invented. |
| Consistency | sampled, frame by frame | built in: every frame is the same drawing, posed |
| Provenance | opaque | every clip traces back to its rule, seed, round and check results |
| Who decides | the prompt and the sampler | the artist, on top of strict automatic checks |

Pollination has four stages. Here they are as ImprovPose, the first module, runs them:

1. **Ground truth.** The artist draws each character as plain GIMP layers: one group per view, one layer per part, no rig. Placements, canon poses and the notes left in layer names are ground truth too. Only the artist changes ground truth. The machines adapt to the drawing, never the drawing to the machines.
2. **Seed.** A small, structured, readable set of motion rules: gaits, moods, reactions, each character's signature. LLM agents help write and tune it, but it stays short enough for a person to read.
3. **Grow and prune.** Each round grows tens of thousands of candidate clips from the seed. autoQC prunes them with named, measured checks: joint gaps, feet below the ground, sliding feet, pops, loop seams. Planted faults test the checks themselves, and the misses are published.
4. **Graft.** Survivors bind into an animation tree per character. What works for one character is grafted to the others: mood walks, retract walks, turns. Then it's grafted to other domains: the crowd stage, games, reels.

## Evolution over the artist's atoms

Under the hood, Pollination works like a genetic algorithm, with one crucial difference: **the genes are motion and the body is always the artist's own drawing.**

- **Atoms.** The artist's drawn parts (head, torso, upper arm, forearm, thigh, shin, wings, shell) in each of the eight views. They're never redrawn, blended or generated. Every frame of every clip is built only from them.
- **Genome.** A small set of motion parameters per family: stride, bounce, lean, tempo, how far the body sinks, arm swing. A genome is reproducible: the same seed always grows the same clip.
- **Population and mutation.** Each round breeds tens of thousands of genomes. About 70% stay inside the ranges that have worked so far, and 30% explore up to 40% past them.
- **Fitness and selection.** autoQC scores every clip with measured checks, and the artist's ratings outrank every score. The best clips are queued and bound into the tree.
- **Inheritance.** After each round, the ranges re-centre on what survived, so the next round breeds from the winners. Your reviews always win.
- **Grafting, our crossover.** Traits that prove themselves cross over to other views, other characters and other domains: a side-view walk is carried onto all eight views, and the mood walks and retract walks spread across the cast.

Because the phenotype can only ever be the artist's own parts, the population can't drift off-model. Evolution explores how a character moves, never what it looks like.

### Cascading art direction

The artist directs every step through notes the pipeline reads. Direction flows downstream, and the closer note wins where two disagree:

1. **Upstream, in the .xcf itself.** Revision notes live in layer names and in a NOTES group. For example: "when the arm rises past 45°, it goes in front of the neck fur". They become layer-order and socket rules.
2. **Per character.** The profile, body-language canon, rig style (secondary motion on wings, hair, shells) and crowd signature: who shoulders through, who orbits the lamp.
3. **Per family.** Ranges per gait and mood: how far Samu glides, how hard Clammy hugs the edges.
4. **Per clip.** Reviews: 1–5 stars, ship / fix / redo, gold / anti, named defects. A clip the artist keeps goes straight into the tree, and one the artist rejects never enters it.
5. **Per publication.** Every reel, post, reply, page and code release waits for the artist's OK.

## The artist: ground truth and editor-in-chief

The artist holds two roles, and no automation takes either one away.

- **Ground truth.** The drawings and the artist's corrections are the reference everything is measured against. Nothing in the pipeline may overwrite them.
- **Editor-in-chief of the whole publishing endeavour.** That means more than which clips enter a tree. It covers what the site shows, which reels go out, what is posted and replied to, and what is released as code. Agents research, generate, check, edit, queue and draft. Nothing reaches the public without the artist's OK. One human rating outranks every automatic score.

The agents are staff, not authors. They come from any model maker, they can be swapped, and they're accountable in a plain-text log that anyone can read.

## What we believe

1. **Authorship stays with the author.** A tool that improves the work but takes it from the artist has failed.
2. **Rules, not keyframes; motion, not pixels.** Change one rule and the whole orchard regrows, still in the artist's own lines.
3. **Verify everything, including the verifier.** A check without a measured catch rate is a guess.
4. **Honest numbers.** Every figure comes from the run logs and carries its time.
5. **No vendor owns the work.** Every workload is a prompt file plus plain files and a browser tab, so it runs on a laptop and hosts anywhere.

## Open source, from day one

If people like what they see, they'll try to take it apart anyway. We'd rather hand them the real thing, documented, so other artists can pollinate their own work and stay its editor-in-chief.

**What's open:**
- ImprovPose: the posing app, the motion generators, autoQC and its planted faults, the tree spec and builder, and the round runner
- ImprovPlant: the bottom-up plant assembler, its Pollination loop and the field views
- ImprovPlace: the street generator and its side view
- the reel recorder, and later the visualization page and the agent workload prompts

**What stays the artist's:**
- The art. Pedro's characters, plants and buildings, and the pilot orchard grown from them, are shown at [3xnei.games](https://3xnei.games) but aren't covered by the code licence. Bring your own characters: the engine has no character-specific code.
- What you grow is yours. Clips, trees, sprites, graphs, scenes and games grown from your drawings belong to you, and the editorial calls are yours too. [ARTISTS.md](ARTISTS.md) sets this out next to the engine's [Apache License 2.0](LICENSE).

**How we work in the open:**
- A change to a check comes with planted-fault numbers, before and after.
- A new generator ships with the QC that keeps it honest.
- The engine stays free of any one character, runs offline, and keeps its state in plain files.
- Agents are welcome contributors. A human reviews what merges.

## How the work is organised (03 Dec 2026)

**ImprovSeed** is the family of Improv engines (its working names were ImprovBlueprint and ImprovDNA). Each engine is a **module** that applies Pollination to a new kind of content:

| Module | Grows |
|---|---|
| **ImprovPose** | animation for hand-drawn, 8-view cut-out characters |
| **ImprovPlant** | plants assembled bottom-up from drawn atoms: petal → flower → stem → group → tuft → field |
| **ImprovPlace** | streets from drawn walls, doors and windows, in true perspective |
| next | the same method on new domains: a module, its artist's rules (SPEC), a generator, an autoQC |

The modules share the method and the rules below, not a game engine or a rig.

**LLM-agnostic by design.** No part of the project depends on one AI vendor.
- All state lives in plain files: plan, handoff, log, workloads and prompts.
- One LLM is the **orchestrator**. It holds the plan, assigns workloads, merges work and brings the human only the decisions that are theirs.
- Handing the role to another LLM means updating the handoff file and logging it. Any model that can read files, run a shell and drive a browser can take any workload.
- Other LLMs join as **guests**: a prompt, one output folder, an end date. An external auditor from another vendor is the first example.

**Signed work.** Every change carries its author, as in a real organisation.
- Each commit and log row names the agent, the exact model, the tool it ran in and the capabilities it had active, or "human".
- This makes the history a record of who did what, and makes the work of different models comparable over time.

**Many machines, one hub.** The work is spread over nodes.
- A **hub** runs the orchestrator.
- **Workers** each own whole modules, with their own agent, data and status signal.
- **Displays** (a TV, a tablet, a screen) show the result live.
- A **phone** is the command channel.
- Modules are offloaded by sending signed packages, never by editing another machine's files. Bulky data stays where it was made, or goes to cloud storage.

**Voice first.** The goal is for the artist to run everything by voice from a phone. For example: "run a platformer simulation on the TV with our preset, gamepad on". The hub does the rest, with the result on screen in a minute or two. Walking between machines is the cost this removes.

## The pilot orchard: The Orchard

The Orchard is ImprovSeed's ongoing implementation: one world where the plants and characters live together. Eight characters drawn by Pedro: Brocco, Clammy Hape, Freestyle Quack, Gary Watt, Phoebe Dashh, Samu Heart, Stingy Tulip and Voidya Moth. On 27 Nov 2026 they had grown 4.6 million clips over 245 rounds, pruned into one animation tree per character. Not a single pixel was generated that Pedro didn't draw. Watch them walk, jog, run and react in a crowd, among fields of his hand-drawn plants, at [3xnei.games](https://3xnei.games).
