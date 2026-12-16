# Function library and pipelines

Every transformation link in `knowledge-graph.json` is written with a small set of basic functions, in the spirit of basic Grasshopper components. Each built case can then be read as a short program: 2D prototype → steps → In-Between States → Materialize → built case.

- **Two kinds of function.**
  - *Connectivity* changes the topology (which nodes there are, which members join them): **DivideEdge** (new nodes along a member), **SplitNode** (one node into two, joined by a member), **Connect** (a new member between two nodes), **ExtendToSupport** (a member grown along a reaction or a load), **Ring** (radial members become a ring), **Branch** (a tip forks into k new members), **Duplicate** (one copy, 1 → 2), **Array** (more than two copies), **Move**, **Rotate**, **Flip** (mirror; the original goes) and **Merge** (joins parts from other circles as they stand). Move, Rotate and Flip act on a whole part.
  - *Parameter* keeps the topology. Geometry: **Asymmetric** (move a node off symmetry, usually with an intent) **Scale** (even, all or along one axis) and **Unparallel** (a pair of parallel bars turned unparallel). Force: **ChangeForce** (a member from − to + or back) and **Load**.
- **CEM after every step.** Every circle on a pipeline is a result in equilibrium, found by CEM (Combinatorial Equilibrium Modeling). Signs (+ tension, − compression) and curved shapes are CEM results written on the circle, not steps.
- **Grasshopper or CEM check.** Each step's note ends with `[check in: Grasshopper]` when it only copies, places or extends parts already in equilibrium (geometry only), or `[check in: CEM — …]` naming what to set in CEM (loads, a sign, node position / trail length, deviation force, new members, new supports, parts merged). In the JSON each step also has `tool`: `GH` or `CEM`.
- **Single functions where possible**; chain up to three with → only when a step needs them together (e.g. `DivideEdge → Connect → Load`). One call can act on several objects, separated by `;`.
- **Duplicate or Array only when the copies end up in the same circle.** When a part comes from another circle, link that circle: the link already brings a fresh copy (one more T1 into SM1).
- **Boundaries between look-alike functions:** Scale if every length changes by one factor per axis, otherwise Asymmetric; Unparallel when a pair of parallel bars stops being parallel; Move for a whole part moved rigidly, Asymmetric for single nodes; ExtendToSupport when the member makes its own new end node along a reaction or a load, Connect when both nodes already exist; Duplicate for one copy, Array for more than two; SplitNode turns a node into two, DivideEdge adds nodes along a member; Ring when radial members become a ring; Branch when a tip forks into new members.
- **Joins:** a part placed by Move, Rotate or Flip (after Duplicate or Array, or from another circle) shares the nodes it lands on, so no Merge is needed. Merge only joins parts from different circles as they stand.
- `?` is a value still to fill; `≈` is a measured value. `[intent: type]` marks a step chosen for an architectural reason. `+=` means a circle has a second incoming link. Each step has a `why:` line.
- **Related links** (thin lines) are relations, not steps, e.g. `Flip(XY, loads)` between the basic shapes. **Alternative routes** (dashed) reach a circle another way and are listed after their pipeline. **Side links** (dotted) show how the members of a step come in before they carry force (grey 0); they are not steps.
- The page's **Copy pipelines for an LLM** button produces this same text for the graph as it currently stands.

```text
# Knowledge Graph pipelines: 2D prototype → transformations → In-Between States → Materialize → built case

Axes and node names: X = span, Y = depth, Z = up (as in Rhino). 2D prototypes are drawn in the XZ plane, so a turn inside the drawing is a rotation about Y. Node names are fixed from the prototypes and kept through every step: apex or tip A, supports or base corners B (left) and C (right). Members are named by their end nodes (AB, AC, BC). DivideEdge numbers its nodes from the first-named end (BC1, BC2 …; BCi = each of them); copies get primes (A′, A″); a ground node takes the name of the node above it with g (Ag).

How a link is written: 1. Two kinds of function. Connectivity decides which nodes there are and what connects to what (the topology): DivideEdge, SplitNode, Connect, ExtendToSupport, Ring, Branch, Duplicate, Array, Move, Rotate, Flip, Merge. Parameter keeps the topology and changes either the geometry (Asymmetric, usually with an intent; Scale, even; Unparallel, a pair of parallel bars) or the forces (ChangeForce, Load). 2. Every circle on a pipeline is a result in equilibrium found by CEM (Combinatorial Equilibrium Modeling). Signs (+ tension, − compression) and curved shapes are CEM results written on the circle; they are not a step. 3. Write a step as single functions where possible. Chain up to three with → only when the step needs them together, e.g. DivideEdge → Connect → Load. 4. One call can act on several objects, each with its own values, separated by ;  e.g. Asymmetric(A, d1=?; A′, d2=?). 5. A special case is the same function with a special value (DivideEdge n=2 = the middle node; Rotate θ=180°), so equal templates show the family across cases. 6. Order: the symmetric connectivity first, then the asymmetry, then what closes it. 7. [intent: type] after a function marks a step chosen for an architectural reason (use, span, light, form, site, construction). 8. Write ? for a value still to fill and ≈ for a measured one; name every number (n=, θ=, d=, s=, F=). 9. Duplicate (or Array) only when the copies end up in the same circle; when a part comes from another circle, link that circle — the link already brings a fresh copy (one more T1 into SM1). Where parts join: a part placed by Move, Rotate or Flip (after Duplicate or Array, or from another circle) shares the nodes it lands on, so no Merge is needed; Merge is only for parts from different circles joined as they stand, and each such link names the node pairs; Connect adds new members. 10. Each link has a note: what this step does in this case. 11. An alternative route (dashed link) reaches the same circle another way; it is a substitute, not a step, and is listed after the pipeline. 12. A side link (dotted) shows how the members of a step come in before they carry force (grey 0); it is not a step, and its circle is not on the pipeline. 13. Boundaries between look-alike functions: Scale if every length changes by one factor per axis, otherwise Asymmetric; Unparallel when a pair of parallel bars stops being parallel; Move for a whole part moved rigidly, Asymmetric for single nodes; ExtendToSupport when the member makes its own new end node along a reaction or a load, Connect when both nodes already exist; Duplicate for one copy, Array for more than two; SplitNode turns a node into two, DivideEdge adds nodes along a member; Ring when radial members become a ring; Branch when a tip forks into new members.

## Functions
### Connectivity
F1 DivideEdge(member, n): Add n − 1 new nodes on a member, splitting it into n parts. The new nodes are then connected or loaded.
   1. Pick the member by its end nodes, e.g. BC (or AB, AC for two at once).
   2. Add the nodes BC1 … BC(n−1), numbered from the first-named end (B). BCi means each of them.
   3. Special value: n = 2 gives one node, BC1, the midpoint.
   Grasshopper: Divide Curve. Equilibrium: The new nodes are straight-through joints until they are connected or loaded.
   Values used so far: n: 2 ×2, ?, 8
F2 SplitNode(node, k, d): Turn one node into k nodes, set them apart by d and join them with a new member: the split already includes the connection between the two points (cuts an apex off, P1 → T1). Boundary with DivideEdge: SplitNode turns an existing node into two joined by a member; DivideEdge adds new nodes along a member.
   1. Pick the node, e.g. A.
   2. Write k (usually 2) and the distance d between the new nodes A′ and A″.
   3. The member A′–A″ comes with the split; the old members stay with the copy on their side.
   Grasshopper: Duplicate point + Line. Equilibrium: A new member and a new node change the load paths: CEM finds the new form.
   Values used so far: k: 2 ×4 · d: ? ×4
F3 Connect(node pairs): Join two existing nodes with a new member: close a shape, brace it, hang it, tie copies together. Boundary with ExtendToSupport: both nodes must already exist (from DivideEdge, SplitNode, a copy or the prototype); a member to a new node along a reaction or load is ExtendToSupport.
   1. Name each pair by its nodes, e.g. B-C or BCi-arch.
   2. Several pairs are separated by ;
   Grasshopper: Line. Equilibrium: A new member is a new load path.
F4 ExtendToSupport(node, direction, d | to ground): Grow a new member from a node to a new node in the vertical direction of a support reaction or of an external force: either to the ground (a support, a leg, a pier) or by d (a hanger that carries the load the same way). Boundary with Connect: ExtendToSupport makes the new end node itself, along the vertical of a reaction or a load; Connect only joins nodes that already exist.
   1. Pick the node(s), e.g. A or B, C.
   2. Write the direction (−Z = down) and either d or to ground.
   3. The new end node takes the name of the node with g on the ground (Ag) or h for a hanger end (Bh).
   Grasshopper: Line SDL. Equilibrium: The reaction now runs through the new member.
   Values used so far: d: ?
F5 Ring(radial members; ring: nodes): Turn radial members that meet at a centre into a ring through their outer nodes: the radial members are taken out and the loop is closed in one step. The radial forces become ring forces (KB2 → KB3, SM2 → SM3).
   1. Name the radial members (e.g. BC, B′C′ or cross ties).
   2. Name the ring nodes in order (e.g. B, C′, C, B′) or the levels.
   Grasshopper: Cull + Polyline (closed). Equilibrium: The ring carries the outward (or inward) pull of the members that meet it.
F17 Branch(tips, k=2, θ): Grow k new members (usually 2) from the free end of a member, spreading by θ: the tip becomes a fork and the loads move to the new tips (ST2 → ST2b). Boundary with ExtendToSupport: Extend grows one member along a support or load direction; Branch grows a fork. Boundary with SplitNode: SplitNode turns a node into two joined by a member.
   1. Name the tip node(s), e.g. B, C.
   2. Write k (usually 2) and the spread angle θ = ?.
   3. The new tips are B1, B2 (C1, C2…), and the loads move to them.
   Grasshopper: Line SDA (two directions). Equilibrium: Each fork splits the load path in two; CEM finds the angles of the branches.
   Values used so far: k: 2 · θ: ?
F6 Duplicate(part, n=2): Make one copy of a part, so there are two in the same circle. The copy is placed by Move, Rotate or Flip; nodes that land on each other are shared, so no Merge is needed. When a part comes from another circle, link that circle instead: the link already brings a fresh copy. Boundary with Array: one copy (two in all) is Duplicate; more than two at an equal step is Array.
   1. Pick the part, e.g. P1 or a frame.
   2. The copy gets primes (A′, B′, C′).
   Grasshopper: Copy. Equilibrium: The two parts carry the load together through the nodes they share.
   Values used so far: n: 2 ×10
F7 Array(part, n, axis, d | θ): Make more than two copies at an equal step: along an axis by d (a row, a stack), around an axis by θ (a ring) or along a curve. Nodes where copies meet are shared, so no Merge is needed.
   1. Pick the part.
   2. Write n, the axis, and d (linear) or θ (polar).
   Grasshopper: Linear Array / Polar Array. Equilibrium: The copies share the nodes where they meet and carry the load as one structure.
   Values used so far: n: 6, 3 ×2, ? ×6, 7, 13 · θ: 60° · d: ? ×4
F8 Move(part, direction, d): Move a whole part (a copy, a frame) rigidly by d; its shape stays, and nodes that land on existing nodes are shared. To move single nodes off symmetry, use Asymmetric; to change sizes evenly, use Scale. Boundary with Asymmetric: Move shifts a whole part rigidly and its shape stays; moving single nodes is Asymmetric.
   1. Pick the part (usually the copy just made).
   2. Write the direction (X, Y, Z, ±) and d = ?.
   Grasshopper: Move. Equilibrium: A rigid move keeps the part in equilibrium.
   Values used so far: d: ? ×4
F9 Rotate(part, axis, θ): Turn a whole part about an axis by θ.
   1. Pick the part and the axis (X, Y, Z or a named line).
   2. Write θ = ?; ± for copies turned opposite ways.
   Grasshopper: Rotate Axis. Equilibrium: The loads stay vertical, so a turned part can take a new form.
   Values used so far: θ: 90° ×3, ±?, ? ×3
F10 Flip(part, plane, loads): Mirror a part across a plane. The original is replaced; to keep both, Duplicate first. With loads, the loads are mirrored too.
   1. Pick the part and the plane (XY = top to bottom, YZ = left to right).
   2. Add loads if the loads flip with it.
   Grasshopper: Mirror. Equilibrium: Flipped with its loads the signs stay; flipped alone every sign changes (arch ↔ cable).
F11 Merge(node = node): Make two nodes into one shared node. Use Merge only for a combination that Move, Rotate or Flip cannot make: parts from different circles joined as they stand (KB8, MA5, SP5); in Sendai the Merge also names the joints of the stacked prototypes (SM1). After Duplicate or Array, the copies are placed by Move, Rotate or Flip, and nodes that land on each other are shared without a Merge.
   1. Name each pair, e.g. C = B′.
   2. Members that land on top of each other become one.
   Grasshopper: Combine & Clean. Equilibrium: Shared nodes pass force between the parts.
   Values used so far: KB3: ?: ? · ?: ? · B: C, B · C: C′, C · SP4e: feet: wall corners · A1′: A1 · A2′: A2
### Parameter · geometry
F12 Asymmetric(node, direction, d): An asymmetric operation: move one node (or a few, by different amounts) so the form is no longer symmetric; the topology stays. Usually with an [intent] tag (WI2 → WI2a). Boundary with Scale: if any node moves differently from the rest (one side, one node, off-centre, different amounts), it is Asymmetric, even when the change is small.
   1. Pick the node(s), e.g. C or A, A′ with different values.
   2. Write the direction and d = ?.
   Grasshopper: Move (points). Equilibrium: The form changes; CEM finds the new equilibrium.
   Values used so far: d: ? ×5
F13 Scale(part, axis, s): Change the size evenly, in every direction or along one axis (X, Y or Z): every length that way times s; the topology stays (T2 → WI1, flatter). Boundary with Asymmetric: if every length changes by one factor per axis (the same s for all lengths along X, along Y, along Z), it is Scale.
   1. Pick the part.
   2. Write the axis (or none for all) and s = ?.
   Grasshopper: Scale. Equilibrium: The angles change with the proportions, so CEM finds the new forces.
   Values used so far: s: ? · s1: ? · s2: ? · s3: ?
F16 Unparallel(member pair, θ): Turn one pair of parallel members (e.g. two stays of a cable fan) so they are no longer parallel, by an angle θ; the topology stays (MI1 → MI2). Boundary with Asymmetric: Unparallel is for a pair of parallel bars; other uneven node moves are Asymmetric.
   1. Name the pair of parallel members.
   2. Write the angle θ = ? between them after the change.
   Grasshopper: Rotate (line). Equilibrium: The pair now meets at an angle, so the forces in the two bars change; CEM finds the new form.
   Values used so far: θ: ?
### Parameter · force
F14 ChangeForce(member, − → + | + → −): Change the force type of a member: compression to tension or back (the middle post, MA3 → MA4). CEM then finds the form that fits.
   1. Pick the member, e.g. middle post.
   2. Write the change: − → + (compression to tension) or + → −.
   Grasshopper: CEM: trail / deviation sign. Equilibrium: The new sign changes the form: a ridge, a sag.
F15 Load(nodes, F, direction): Add or change a load at nodes. F = 0 takes a load away.
   1. Pick the node(s), e.g. C or roof nodes.
   2. Write the size F = ? and the direction (−Z = down).
   Grasshopper: Vector (CEM load). Equilibrium: The form follows the loads: a funicular curve, a tilted column.
   Values used so far: F: ? ×6, 0 ×2 · F1: ? · F2: ?
Materialize: from the last diagram to the built case (material, sections, joints). Not a geometric function.

## HSBC Main Building, 1985
P2 = Triangular tent   # 2D prototype · signs: AB +, AC +, BC −
HS1 = DivideEdge(BC, n=2) → Connect(A-BC1) → ExtendToSupport(BC1, −Z, to ground) on P2   # Umbrella
      why: Divide the base at its middle, connect it to the apex, and extend it down to the ground: the mast that holds the umbrella. [check in: CEM — new member is a new load path; new supports change the reactions]
HS2 = Duplicate(HS1, n=2) → Move(X, d=?) on HS1   # Twin umbrellas
      why: Two umbrellas side by side; moved by one width, the copy’s corner B′ lands on C and is shared. [check in: Grasshopper]
HS3 = ExtendToSupport(B, C, C′, −Z, d=?) on HS2   # Hung floors
      why: Extend a hanger down from each base corner (B, the shared corner C = B′, and C′), along the hung load: the hangers that carry the floors. [check in: Grasshopper]
HS5c = Array(HS3, n=?, Z, d=?) on HS3   # Separate tiers
      why: Stack copies of the tier; they share the masts, and every tier hangs from its own hat truss. [check in: Grasshopper]
HS6 = Asymmetric(hat apexes, X, d=?) on HS5c   # Stacked tiers
      why: An asymmetric operation: the apex of every hat truss moves to one side. [check in: CEM — origin-node position / trail length]
HS7 = Array(HS6, n=?, Y, d=?) → Connect(ties: zero force) on HS6   # Bays in depth
      why: Copies of the stacked tiers side by side, joined by ties that carry no force (0): the building in depth. [check in: Grasshopper]
CASE = Materialize on HS7   # HSBC Main Building, 1985
      why: [check in: Grasshopper]

## Millau Viaduct, 2004
P2 = Triangular tent   # 2D prototype · signs: AB +, AC +, BC −
HS1 = DivideEdge(BC, n=2) → Connect(A-BC1) → ExtendToSupport(BC1, −Z, to ground) on P2   # Umbrella
      why: Divide the base at its middle, connect it to the apex, and extend it down to the ground: the mast that holds the umbrella. [check in: CEM — new member is a new load path; new supports change the reactions]
MI1 = Array(HS1, n=3, in place) → Scale(about BC1, s1=?; s2=?; s3=?) → Merge(masts; decks) on HS1   # Cable fan
      why: Three copies of the umbrella, scaled to three sizes about the foot of the mast, share the mast and the deck: the stays nest from three heights of the mast to three widths of the deck — a cable fan. [check in: CEM — trail lengths; joined parts share forces]
MI2 = Unparallel(stay pair, θ=?) on MI1   # Tall pylon
      why: One pair of parallel stays is turned so the two are no longer parallel: the cable fan changes and the pylon takes its tall form. [check in: CEM — deviation force (angle of the pair)]
MI3 = Array(MI2, n=7, X, d=?) on MI2   # Seven pylons
      why: Seven copies of the pylon along the deck; each deck end lands on the next one (C = B′), so the deck is continuous. [check in: Grasshopper]
CASE = Materialize on MI3   # Millau Viaduct, 2004
      why: [check in: Grasshopper]

## Serpentine Gallery Pavilion, 2002
SP1 = Two-bar strut   # 2D prototype · signs: AB −, AC −
P1 = Connect(B-C) on SP1   # Triangular arch · signs: AB −, AC −, BC +
      why: Close the ^ with a member between its feet: the two struts push their supports outward, so B–C is a tie (+) — the triangular arch P1. [check in: CEM — new member is a new load path]
SP1b = Asymmetric(A, −X, d=?) on SP1   # Variant b (leaning ^)
      why: The apex A moves sideways towards B: one bar steep, one shallow. Both bars stay in compression. [check in: CEM — origin-node position / trail length]
SP1c = Asymmetric(A, −X, d=?) on SP1   # Variant c (strut + tie)
      why: The apex A moves further, past the support B: the bars lie on one side, so one stays a strut (−) and the other becomes a tie (+). [check in: CEM — origin-node position / trail length]
KB2 = Duplicate(P1, n=2) → Rotate(Z, θ=90°) on P1   # Crossed triangles
      why: A copy of P1 turned 90° about the vertical axis through the apex: the two triangles cross at 90° and share the apex; four legs. [check in: Grasshopper]
SP3 = Array(SP1b, n=?, X, d<w) on SP1b   # Overlapping band
      why: Type b: a row of the leaning ^ — its part of the band. [check in: Grasshopper]
SP3 += Array(SP1c, n=?, X, d<w) on SP1c
      why: Type c: a row of strut + tie — its part of the band. [check in: Grasshopper]
SP3 += Array(SP1, n=?, X, d<w) on SP1
      why: Type a: a row of the basic ^, spaced closer than its width so the copies overlap — its part of the band. [check in: Grasshopper]
SP4d = Asymmetric(A, X, −Z, d=?) on KB2   # Flat crossed frames
      why: An asymmetric operation: the apex moves down and off-centre, so the crossed frames are almost flat and uneven, and fit within the depth of the roof. [check in: CEM — origin-node position / trail length]
SP4e = ExtendToSupport(B, C, B′, C′, −Z, to ground) on SP4d   # Crossed frames
      why: Extend a leg down from each corner to the ground, along its reaction. These are the roof frames; in SP5 their legs land on the wall corners. [check in: Grasshopper]
SP5 = Merge(SP4e: feet=wall corners) on SP4e   # Folded lattice box
      why: The crossed roof frames land with their feet on the corners of the four facades, which constrain them. [check in: CEM — joined parts share forces]
SP5 += Duplicate(SP3, n=2) → Rotate(Z, θ=?) → Merge(corners) on SP3
      why: The band is copied and turned about the vertical axis to close the square plan; the bands meet at the corners. (Fill θ, and whether the band wraps two sides.) [check in: CEM — joined parts share forces]
CASE = Materialize on SP5   # Serpentine Gallery Pavilion, 2002
      why: [check in: Grasshopper]

## Khudi Bari, 2020
SP1 = Two-bar strut   # 2D prototype · signs: AB −, AC −
P1 = Connect(B-C) on SP1   # Triangular arch · signs: AB −, AC −, BC +
      why: Close the ^ with a member between its feet: the two struts push their supports outward, so B–C is a tie (+) — the triangular arch P1. [check in: CEM — new member is a new load path]
KB2 = Duplicate(P1, n=2) → Rotate(Z, θ=90°) on P1   # Crossed triangles
      why: A copy of P1 turned 90° about the vertical axis through the apex: the two triangles cross at 90° and share the apex; four legs. [check in: Grasshopper]
KB5a = Duplicate(P1, n=2) → Rotate(X, θ=±?) on P1   # Leaning frames
      why: Copy P1 and lean the two frames apart, each in its own plane N. [check in: CEM — loads stay vertical on the turned part]
KB3 = Ring(BC, B′C′; ring: B, C′, C, B′) on KB2   # Subsystem 1
      why: The two ties that cross under the apex become a ring through the four feet (ring +). [check in: CEM — ring deviation edges + their forces]
KB6 = Connect(pairs) → Load(A, F1=?; A′, F2=?) on KB5a   # Subsystem 2
      why: Tie the two leaning frames together in pairs, then load the two apexes differently: CEM moves them, and the frames take the form of subsystem 2. [check in: CEM — loads; new member is a new load path]
KB8 = Merge(KB3: ?=?, ?=?) on KB3   # Combined frame
      why: Subsystem 1 (KB3) joins the two subsystem-2 frames at its corners (fill the node pairs). [check in: CEM — joined parts share forces]
KB8 += Duplicate(KB6, n=2) → Rotate(X, θ=?) on KB6
      why: Subsystem 2 and its copy turned about X (subsystem 3): the two sit on subsystem 1 in the combined frame. [check in: CEM — loads stay vertical on the turned part]
CASE = Materialize on KB8   # Khudi Bari, 2020
      why: [check in: Grasshopper]

## Stuttgart Airport terminal, 1991
SP1 = Two-bar strut   # 2D prototype · signs: AB −, AC −
ST1 = Flip(XY, loads) on SP1   # V-strut
      why: Turn SP1 upside down with its loads: the apex becomes the bearing node A, the feet become the loaded tips; the bars stay in compression. [check in: Grasshopper]
ST2 = ExtendToSupport(A, −Z, to ground) on ST1   # Y-strut
      why: Extend A down to the ground along its reaction: the trunk. [check in: Grasshopper]
ST2b = Branch(B, C, k=2, θ=?) on ST2   # Branched tree
      why: Each arm tip forks in two; the loads move to the four new tips. [check in: CEM — new trails from the tips + deviation forces]
ST3 = Connect(B1-B2; C1-C2) on ST2b   # Y-branch tree
      why: Tie the two tips of each fork: the small Vs close with ties (+). [check in: CEM — new member is a new load path]
ST4 = Duplicate(ST3, n=2; top Vs, n=2) → Rotate(Z, θ=90°; branch axes, θ=90°) on ST3   # Regular branches
      why: Rotate twice: a copy of ST3 turned 90° about the trunk, sharing it; then the same for the top V of each branch, turned 90° about the branch and sharing the branch node. A regular tree in 3D. [check in: CEM — branch Vs turned about inclined axes]
ST5 = Load(roof nodes, F=?, −Z) on ST4   # Tree under a sloped roof
      why: An uneven load on the roof: the regular tree becomes asymmetric — the new shape. [check in: CEM — loads]
CASE = Materialize on ST5   # Stuttgart Airport terminal, 1991
      why: [check in: Grasshopper]

## David S. Ingalls Rink, 1958
SP1 = Two-bar strut   # 2D prototype · signs: AB −, AC −
P1 = Connect(B-C) on SP1   # Triangular arch · signs: AB −, AC −, BC +
      why: Close the ^ with a member between its feet: the two struts push their supports outward, so B–C is a tie (+) — the triangular arch P1. [check in: CEM — new member is a new load path]
T3 = DivideEdge(AB, AC, n=?) → Load(arch nodes, F=?, −Z; A, F=0) on P1   # Tied arch
      why: Divide the two sides and spread the load over the new nodes: CEM gives the funicular arch, tied by BC. [check in: CEM — loads]
IG3 = Array(T3, n=3, along curve) on T3   # Three arches
      why: Three arches arrayed along a curve between the same two ends, which they share: the middle one is the spine, the outer two the edges. [check in: CEM — arches turned about the line of their ends]
IG4 = Connect(cables: arch nodes i – arch′ nodes i) on IG3   # Cable net
      why: Connect the nodes of the two arches with cables: the roof net. [check in: CEM — new member is a new load path]
IG5 = ExtendToSupport(lower arch nodes, −Z, to ground) on IG4   # Net tied to ground
      why: From each node of the lower arch, a tie down to the ground along its reaction. [check in: CEM — new supports change the reactions]
IG6 = Load(roof nodes, F=?, −Z) on IG5   # Curved cables
      why: The roof load on the nodes of the cable net: the cables curve, and the top cable is in tension. [check in: CEM — loads]
CASE = Materialize on IG6   # David S. Ingalls Rink, 1958
      why: [check in: Grasshopper]

## Sendai Mediatheque, 2001
P3 = Triangular V-strut   # 2D prototype · signs: AB −, AC −, BC +
SP1 = Two-bar strut   # 2D prototype · signs: AB −, AC −
P1 = Connect(B-C) on SP1   # Triangular arch · signs: AB −, AC −, BC +
      why: Close the ^ with a member between its feet: the two struts push their supports outward, so B–C is a tie (+) — the triangular arch P1. [check in: CEM — new member is a new load path]
T2 = SplitNode(A, k=2, d=?) on P3   # Arch-cable inverted
      why: Split the apex into two nodes A1 and A2, d apart, joined by the new member A1–A2: the shape loses its tip and the load goes to two nodes. [check in: CEM — new deviation edge between the split nodes]
T1 = SplitNode(A, k=2, d=?) on P1   # Arch-cable trapezoid
      why: Split the apex into two nodes A1 and A2, d apart, joined by the new member A1–A2: the shape loses its tip and the load goes to two nodes. [check in: CEM — new deviation edge between the split nodes]
SM1 = Duplicate(T1, n=2) → Move(T1′, −Z, d=?) → Merge(B=B, C=C; A1′=A1, A2′=A2) on T1   # 2D column
      why: T1 is used twice: T1 stays on top and its copy T1′ moves to the bottom. T1’s wide tie merges with T2’s wide top (B, C), and T1′’s narrow top merges with T2’s narrow bottom (A1, A2): T1 / T2 / T1′. [check in: CEM — joined parts share forces]
SM1 += Move(T2, −Z, d=?) on T2
      why: T2 moves down into the middle, between T1 and its copy T1′. [check in: Grasshopper]
SM2 = Array(SM1, n=6, Z, θ=60°) on SM1   # Hexagonal column
      why: Six copies of the 2D column around the vertical axis: they share the core, a hexagonal column. [check in: Grasshopper]
SM3 = Ring(cross ties; ring: each level) on SM2   # Ringed tube
      why: At every level the ties that cross the column become a hexagonal ring: a hollow tube. [check in: CEM — ring deviation edges + their forces]
SM4 = Array(SM3, n=13, plan positions) on SM3   # Several tubes
      why: Copies of the tube at their plan positions. [check in: Grasshopper]
CASE = Materialize on SM4   # Sendai Mediatheque, 2001
      why: [check in: Grasshopper]

## Sofiero Footbridge, 2018
V1 = Two-bar hanger   # 2D prototype · signs: AB +, AC +
P4 = Connect(B-C) on V1   # Triangular cable · signs: AB +, AC +, BC −
      why: Close the v with a member between its tops: the two hangers pull inward, so B–C is a strut (−) — the triangular cable P4. [check in: CEM — new member is a new load path]
MA3 = DivideEdge(BC, n=8) → Connect(BCi-cable) → Load(BCi, F=?, −Z; A, F=0) on P4   # Beam string
      why: Divide the top strut into eight, post each node down to the cable and move the load onto the seven nodes: the cable takes their funicular shape — the beam string. [check in: CEM — loads; new member is a new load path]
SO2 = Rotate(Y, θ=?; gravity) on MA3   # Sloped beam string
      why: Tilt the beam string to follow the slope while the loads stay vertical. [check in: CEM — loads stay vertical on the turned part]
SO3 = SplitNode(BCi, k=2, Y, d=?) → Connect(cable i-BCi′; cable i-BCi″) on SO2   # Truss in 3D · signs: top chords −, Vs −, cross members +, cable +
      why: Split every deck node across the deck (±Y), each pair joined by a cross member (+); then connect each cable node up to both new deck nodes: the posts become V webs (−). [check in: CEM — new deviation edge between the split nodes; new member is a new load path]
CASE = Materialize on SO3   # Sofiero Footbridge, 2018
      why: [check in: Grasshopper]

## Winterthur station square roof, 2013
P3 = Triangular V-strut   # 2D prototype · signs: AB −, AC −, BC +
T2 = SplitNode(A, k=2, d=?) on P3   # Arch-cable inverted
      why: Split the apex into two nodes A1 and A2, d apart, joined by the new member A1–A2: the shape loses its tip and the load goes to two nodes. [check in: CEM — new deviation edge between the split nodes]
WI1 = Scale(T2, Z, s=?) on T2   # Flat trapezoid
      why: Scale T2 down in height (Z) only: the same inverted trapezoid, flatter — the flat canopy section. [check in: CEM — trail lengths]
WI2 = ExtendToSupport(A1, A2, −Z, to ground) on WI1   # Canopy on posts
      why: Extend both feet down to the ground, along their reactions: two columns. [check in: Grasshopper]
WI2a = Asymmetric(C, +X, d=?) [intent: use] on WI2   # Long arm [intent]
      why: Asymmetry first, in the section: the arm towards C becomes long so people waiting stay under the roof. The short side B now lifts. [check in: CEM — origin-node position / trail length]
WI2b = Load(C, F=?, −Z) → ExtendToSupport(B, −Z, to ground) on WI2a   # Tied down at B
      why: The bigger load at the end of the long arm comes first: it is why B lifts. Extend B down to the ground, along its reaction: B is tied straight down. [check in: CEM — loads]
WI2c = DivideEdge(B-Bg, n=2) → Connect(T-A1) [intent: use] on WI2b   # Tied down at T [intent]
      why: Intent, not structure: a post at the edge is in the way of people waiting. Divide B’s tie at T and connect T to A1; CEM moves T a little to the right to find the new reaction, so the tie lands under the roof. [check in: CEM — new member is a new load path]
WI5 = Duplicate(WI2c, n=2) → Move(Y, d=?) → Connect(B-B′; C-C′; A1-A1′; A2-A2′; T-T′) on WI2c   # Joined frames
      why: Two copies of the section along the roof, joined node to node: the frames work together. [check in: Grasshopper]
CASE = Materialize on WI5   # Winterthur station square roof, 2013
      why: [check in: Grasshopper]

Alternative route to WI1 (a substitute for WI1 from T2, not a step of the pipeline):
WI1 = SplitNode(A, k=2, d=?) on P3   # Flat trapezoid
      why: Alternative route: split the tip of the V straight into the two feet A1 and A2 of a flat trapezoid. [check in: CEM — new deviation edge between the split nodes]

## Chiasso shed (Robert Maillart), 1924
P3 = Triangular V-strut   # 2D prototype · signs: AB −, AC −, BC +
V1 = Two-bar hanger   # 2D prototype · signs: AB +, AC +
MA1 = ExtendToSupport(A, −Z, to ground) on P3   # Y-column
      why: Extend the tip down to the ground, along its reaction: the column. [check in: Grasshopper]
P4 = Connect(B-C) on V1   # Triangular cable · signs: AB +, AC +, BC −
      why: Close the v with a member between its tops: the two hangers pull inward, so B–C is a strut (−) — the triangular cable P4. [check in: CEM — new member is a new load path]
MA2 = Load(C, F=?, −Z) on MA1   # Tilted Y-column
      why: An extra vertical load at the top corner C (F is a sample value). The column is no longer symmetric, so it tilts. [check in: CEM — loads]
MA3 = DivideEdge(BC, n=8) → Connect(BCi-cable) → Load(BCi, F=?, −Z; A, F=0) on P4   # Beam string
      why: Divide the top strut into eight, post each node down to the cable and move the load onto the seven nodes: the cable takes their funicular shape — the beam string. [check in: CEM — loads; new member is a new load path]
MA2b = Duplicate(MA2, n=2) → Flip(YZ, at mid-span) on MA2   # Twin columns
      why: Copy the tilted column and mirror the copy to the other end of the span. [check in: Grasshopper]
MA4 = ChangeForce(middle post, − → +) on MA3   # Lens truss
      why: The middle post changes from compression to tension; CEM finds the new form: the top chord rises to a ridge. [check in: CEM — sign of the member]
MA5 = Merge(B=C, C=C′) on MA4   # Lens on Y-columns
      why: The ends of the lens truss (B, C) land on the tops of the two columns (C, C′): the node pairs of this join. [check in: CEM — joined parts share forces]
MA5 += Merge(with MA4) on MA2b
      why: The twin columns join MA4 at the node pairs given on MA4 → MA5. [check in: CEM — joined parts share forces]
MA6 = Array(MA5, n=?, Y, d=?) → Connect(apexes) on MA5   # Bays in 3D
      why: Copies of the frame along the shed, joined at their apexes into a ridge. [check in: Grasshopper]
CASE = Materialize on MA6   # Chiasso shed (Robert Maillart), 1924
      why: [check in: Grasshopper]

## Related links (not steps)
P1 — P2: loads reversed   # Related, not a step: P2 is P1 with its loads reversed — every member swaps tension and compression.
P3 — P4: loads reversed   # Related, not a step: P4 is P3 with its loads reversed — every member swaps tension and compression.
P1 — P3: Flip(XY, loads)   # Related, not a step: P3 is P1 flipped top to bottom with its loads flipped too — the signs stay the same.
P2 — P4: Flip(XY, loads)   # Related, not a step: P4 is P2 flipped top to bottom with its loads flipped too — the signs stay the same.
MA4 — MA2   # A constraint, not a transformation: the slope of MA2's tie matches the end of the lens truss MA4.
T1 — T2: Flip(XY, loads)   # Related, not a step: T2 is T1 flipped top to bottom with its loads flipped too — the signs stay the same, as P1 – P3.
```
