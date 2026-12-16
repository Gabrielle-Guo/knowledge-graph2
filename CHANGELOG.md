# Changelog

The knowledge graph (`knowledge-graph.html`, `knowledge-graph.json`) and its function library (`FUNCTIONS.md`). Newest first. Each entry names the library version the graph uses, so a version can be cited.

## 2026-12-16 · library v26

- **Grasshopper or CEM check on every step.** Each step's note ends with `[check in: Grasshopper]` (copies, places or extends parts already in equilibrium) or `[check in: CEM — …]` naming what to set in CEM: loads, a sign, node position / trail length, deviation force, new members, new supports, merged parts. In the JSON each step has `tool`: `GH` (30) or `CEM` (41).
- Renamed: Divide → **DivideEdge**, Split → **SplitNode**.
- New **Branch** (F17): a tip forks into k new members. Stuttgart rebuilt from the sketch: SP1 → ST1 Flip, ST1 → ST2 ExtendToSupport, ST2 → ST2b Branch, ST2b → ST3 Connect, then ST4, ST5.
- Millau: MI1 is three HS1 at three sizes, `Array → Scale → Merge`. Side circle MI1a deleted.
- Sendai: T1 → SM1 `Duplicate → Move → Merge`; T2 → SM1 Move.
- Serpentine: SP3 is the Array result of SP1, SP1b and SP1c; SP3 → SP5 `Duplicate → Rotate → Merge`.
- Khudi Bari: KB7 deleted; KB6 → KB8 `Duplicate → Rotate`; KB3 merges straight into KB8.

## 2026-12-16 · library v23

- ExtendToSupport covers both cases: to the ground, or by d for a hanger in the support direction.
- T1 – T2 related by `Flip(XY, loads)`, the same wording as P1 – P3.
- Chiasso: the merge pairs are stated once, on MA4 → MA5; MA2b → MA5 says `Merge(with MA4)`.
- New geometry parameter **Unparallel** (F16): a pair of parallel bars turned unparallel. MI1 → MI2 now uses it.
- No Merge after Duplicate, Array, Move, Rotate or Flip: placed parts share the nodes they land on. Merge only joins parts from different circles as they stand (KB8, SP5, MA5, Sendai).
- New **Ring** (F5): radial members become a ring in one step (KB2 → KB3, SM2 → SM3). **Remove** deleted.
- Renamed: Connective way → **Connectivity**; Extend → **ExtendToSupport**.
- Side circles MA3a and ST3a deleted; MI1a stays as the one side link.

## 2026-12-15 · library v17 · tag `v2026.12.15`

- **Two kinds of function, 15 in all.**
  - **Connective way** changes the topology: Divide, Split, Connect, Extend, Remove, Duplicate, Array, Move, Rotate, Flip, Merge.
  - **Parameter** keeps the topology. Geometry: Asymmetric, Scale. Force: ChangeForce, Load.
- **CEM after every step.** Every circle on a pipeline is a result in equilibrium; signs and curved shapes are CEM results, not steps.
- **Single functions where possible**; chain up to three only when a step needs them together.
- **Rules added:**
  - Duplicate or Array only when the copies end up in the same circle.
  - Where parts join, each link says how it joins (Merge or Connect); no `base`.
  - Boundaries between look-alike functions (Scale / Asymmetric, Move / Asymmetric, Extend / Connect, Duplicate / Array, Split / Divide).
- **Side links** (dotted) show how members come in before they carry force: MA3a, ST3a, MI1a. The main steps go straight.
- **Cases restructured:**
  - Ingalls: divided arch, Array of three arches, cables, Extend, Load.
  - Khudi Bari: P1 straight to KB5a; KB5a → KB6 by Connect and Load.
  - HSBC: HS3 → Array → HS5c → Asymmetric → HS6.
  - Sendai: T1 + T2 → SM1a, then one more T1 → SM1.
  - Chiasso: twin columns MA2b; MA3 → MA4 by ChangeForce.
  - Winterthur: T2 → WI1 by Scale, with P3 → WI1 kept as an alternative route; WI2b → WI2c by Divide → Connect.
  - Sofiero: SO2 → SO3 Split → Connect (V webs).
- The legend lists every function with its meaning, the boundaries and the CEM rule.
- `knowledge-graph2` is now the main repository; `knowledge-graph` is no longer updated.

## 2026-12-14 · library v10

- Every step checked against its drawings; missing functions added (Merge where copies share nodes, Load as its own step, apex moves).
- Six new in-between circles; corrections to MI1 → MI2, HS1 → MI1, T1 → SM1, IG1.

## 2026-12-10 · library v10

- Winterthur: load first, then the tie-down at B, then the tie moved under the roof at T.
- Serpentine: roof frames from KB2 on four legs.
- Chains Split → Move → Merge and Load → AddNode → Connect allowed.

## 2026-12-08 · library v9

- Library cut to 11 functions in three groups: collective way, parameter, force. No CEM function: every circle is CEM-checked.
- Removed: Extend, Truncate, Branch, PolarArray, Array, Lengthen, Mirror, Close, Ring, CEM, Scale, FlipLoad.
- Basic shapes P1–P4 related by `Flip(XY, loads)` and "loads reversed".

## 2026-12-05

- Pipeline highlight for each case and a Comment button.

## 2026-12-04

- Submissions: a reviewer's graph arrives as a pull request with a file in `submissions/`, checked by `scripts/diff_graph.py`.

## 2026-12-02 · library v6

- Split routes as main steps, Merge routes as dashed alternative routes; Ingalls reorganised.

## 2026-11-26 to 11-30

- Every link written as functions from a library, with templates and values to fill; three new cases; layout passes; Split and Orient functions.

## 2026-11-11 to 11-25

- Graph editor, photo fetch workflow, Equilibrium Case Lab, and the blank Knowledge Graph page.
