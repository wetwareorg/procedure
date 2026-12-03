# procedure

**The local cell-side loop for Thinking Reactors: an autonomous biomedical procedure graph (`.pro`) over a discrete Lie group and hardware sheaf.**

> Academic research material. `ACT` returns a `.pro` specification and never drives a stage, executes a wet-lab protocol, or authorizes clinical use. (Full text: [`DISCLAIMER`](DISCLAIMER).)

## Role in the Reactor Networking Protocol (`P == NP`, HOTL — Human Out of the Loop)

- **Local loop:** Each `Loop(SENSE, graph.∆Transform, ACT)` cycle senses `(updates, constraints, operators, hardware)` and one proposal, admits at most one plunger-conserving transform (`V4`), and appends an immutable version (`procedure.md` axioms 4–8).
- **HOTL (Human Out of the Loop) boundary:** Thinking Reactors execute autonomously with zero human intervention in the runtime loop; operator coverage and policy constraints are deterministic local environment predicates—never wire credentials. A nucleotide sequence is not a coordinate (`procedure.md` axiom 10), and `ACT` returns a specification only (axiom 9).
- **Network integration:** Proposals and resulting verdicts travel across the network as unowned `msg/1` / `git/1` / `port/1` messages via [`wetwareorg/helix`](https://github.com/wetwareorg/helix), bounded by [`wetwareorg/popper`](https://github.com/wetwareorg/popper) autonomous additive-grant charters.

Normative specification (with embedded Lean 4 and TLA+ proofs): [`procedure.md`](procedure.md).

## Reactor Networking Stack

| Repository | Role |
|---|---|
| [`wetwareorg/catalog`](https://github.com/wetwareorg/catalog) | Normative primitives (`git/1`, `bit/1`, `port/1`, `netmap/1`), Lean 4 proofs, and golden vectors |
| [`wetwareorg/web`](https://github.com/wetwareorg/web) | Bounded `web1` shallow neural networks, Q30 `exact_forward`, `deep1`, `kline1`, `surface1`, `port1` |
| [`wetwareorg/helix`](https://github.com/wetwareorg/helix) | Open-web `msg/1` reactor networking protocol and live endpoint (`getwetware.xyz`) |
| [`wetwareorg/janeway`](https://github.com/wetwareorg/janeway) | Interactive falsification and sandboxed verification boundary |
| [`wetwareorg/popper`](https://github.com/wetwareorg/popper) | Autonomous HOTL (Human Out of the Loop) bounded charter and 1-bit verdict auto-research loop |
| [`wetwareorg/procedure`](https://github.com/wetwareorg/procedure) | Local cell-side Thinking Reactor loop (`.pro`, axiom 9 specification-only output) |
| [`wetwareorg/research`](https://github.com/wetwareorg/research) | Protocol doctrine, open problems, and executable falsification checks |

## Licence

MIT, see [`LICENSE`](LICENSE).
