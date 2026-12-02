# Changelog

All notable changes to graph-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.2 — 2026-12-02

### Changed

- Internal: the DOT name check calls `ascii.is_digit`, `ascii.is_ident_start` and `ascii.is_ident` in place of the private `digit_byte`, `name_start` and `name_body`. No public signature and no answer changed.

This release requires novo 0.26.10 or later.

## 0.1.1 — 2026-11-29

### Changed

- grwalk and grlay call `math.min` where they held a private `smaller` (over node indices) and `fewer`.  The `smaller` over floats in grlay stays.  No signature and no answer changes.
- The toolchain floor is 0.26.3, the release that has these calls.

## 0.1.0 — 2026-11-03

### Fixed

- `grbuild.of_csr` refuses a row whose offset and length reach past the neighbour list, for an offset and a length of any size, and rows that together claim more entries than the list holds.

This release requires novo 0.23.0 or later.

## 0.1.0 — 2026-10-11

The **bodies**.  Every function declared in 0.0.1 is implemented, and
every promise that entry made about determinism, refusal and shape is
now an assertion in a suite rather than a sentence in a README.  The
stability is `experimental` and the novo floor is the compiler this
release was built and tested against.

Five suites run green — seventy-two cases — and the publish gate
reports 99% of the 1481 instrumented lines under `src/` covered; the
remainder are four regions, each excused by a `cov: skip` marker with
its argument written beside it.

### Added

- **`grbuild`** — the index model.  Directed and undirected graphs are
  one type with a kind field, `add_node` and `add_edge` append, and the
  two removals carry the two index rules: `remove_node` swap-removes
  and answers the index it moved, `remove_node_stable` leaves a hole
  `is_live` reports and `index_bound` still counts.  Adjacency is the
  value's own — `to_csr` writes the outward and inward forms, `of_csr`
  reads them back — and `check_graph` reports what a hand-built or
  decoded graph contradicts.
- **`grwalk`** — breadth first with a caller's node filter, depth
  first in both orders, Kahn's topological sort, Tarjan's strongly
  connected components and the condensation, connected components,
  layers, and a two-colouring.
- **`grpath`** — Dijkstra with several starts, A\* with the heuristic
  as a named function, all-pairs distances, and a minimum spanning
  forest over Kruskal.
- **`grlay`** — circular, circular-by-component, layered and
  force-directed layout.  The seed is a hash of the index and a run is
  a fixed step count, so a layout is a pure function of its inputs.
  Positions are geometry-nv points, and `layout_bounds`, `fit_to`,
  `edge_points`, `interpolate` and `total_displacement` are the
  arithmetic on top of them.
- **`grdot`** — the DOT writer, into a caller's cursor sized from
  `dot_bound`, with quoting checked rather than hoped for.
- **`grfault`** — the constructor family for the faults the operations
  answer, a cycle carried as its nodes.
- **`tests/graph_edge_tests.nv`** — twenty cases for the three things
  a graph package has to mean and say: direction is stated by the type
  and obeyed by every traversal, on both shapes; a self-loop and a
  duplicate edge are separate cases with the reading named; and a
  traversal over a cycle long enough to catch a recursive walk, beside
  a node no start can reach.
- **`tests/graph_guard_tests.nv`** — thirteen cases that are the calls
  which must not answer: every fault constructed and read back, the
  graphs `check_graph` reports on, every index a caller can get wrong,
  and the bounds a layout and a DOT write refuse.

### Changed

- The release is **0.1.0**, `stability = "experimental"`, and
  `novo = ">= 0.20.2"`; the `Interface only` tail left the description.
- **README**: the `NOT IMPLEMENTED` block and the
  implementation-status table are deleted, with nothing in their
  place, and the sentences the bodies made false are rewritten — the
  Tests list now names five suites, and all-pairs is described as
  Floyd-Warshall.  Each module header lost the sentence saying every
  body is a `todo()`; the design prose stays.
- **`grpath.all_pairs` relaxes an undirected edge in both
  directions.**  The matrix is seeded from the stored arcs, and the
  stored arc of an undirected edge is one direction only, so a caller's
  undirected graph used to answer an asymmetric table: one way finite,
  the way back unreachable.  Both directions now take the weight.
- **`grbuild.live_at` is total.**  It reads the live list only as far
  as the node list, so an index past the end of a live list shorter
  than the node list is not live.  Before, `check_graph` reported that
  contradiction and then read `live[index]` anyway — a runtime crash on
  the graph the report exists to describe.
- **Seventeen `== false` comparisons are spelled `not`.**  The 0.20.2
  linter raises `redundant-bool` on each and suggests exactly that
  rewrite, which is the same predicate.  Fourteen are the released
  suites': the 0.0.3 copies carry the same fourteen at the same sites
  (`grbuild_tests` 4, `grpath_tests` 6, `grlay_tests` 4), and three are
  in the new guard suite.  No assertion's meaning moved.  One of the
  `grlay_tests` sites was not reported — the line holds a string
  literal with an escaped quote and the rule skips the line — so it was
  rewritten by hand; filed as
  `tooling/redundant-bool-skips-a-line-whose-string-literal-holds-an-escaped-quote`.
- The released tests differ from 0.0.3 by the release-stamp paragraphs
  and those rewrites, and by nothing else.

### Known

- **Four regions under `src/` are excused by a `cov: skip` marker**,
  each because the guard is the same predicate a caller has already
  applied: `grwalk.ends`'s `Err` arm (the one caller walks
  `0..edge_count`, so every index is an edge), `grwalk.in_degree`'s
  `Err` arm (both callers `is_live` the same index first, and `degree`
  refuses on that predicate), `grlay.adjoint`'s `Err` arm (both doors
  hand over layers whose nodes were checked live) and `grlay.run_steps`'s
  error arm (`force_directed` checks `params_ok` and `seed_missing`
  first, and the step count starts at zero).
- **`of_csr` reads two things a writer never writes**: an entry with no
  weight is cost 0.0, and an undirected entry is taken once by the
  `i <= to` rule, so a symmetric pair is one edge rather than two.
- **`straight_line` answers 0.0 for an index outside the layout.**  A
  heuristic over an index the layout does not have is admissible
  rather than a fault.
- **`heuristic_is_consistent` checks the stored orientation of each
  edge**, so an undirected graph is checked in the direction the edge
  was added.
- **`all_pairs` is Floyd-Warshall**: one distance matrix over
  `index_bound`, recomputed in place, cubic in the bound and refusing a
  negative weight.  A hole's row and column stay unreachable rather
  than half-filled, and a caller's limit is refused rather than
  enforced halfway.
- **Kahn's topological order scans for the next zero in-degree node**,
  so it is `O(V^2)`, and `layers` is built on the same order.  Kruskal
  breaks ties by cost and then by ascending index.
- **A layout is arithmetic on the caller's rectangle**: `vertical`
  takes the axis it names, and `fit_to` leaves a zero-extent layout
  alone rather than dividing by it.
- **`write_graph` and `write_clusters` refuse `use_positions`** —
  there is no position to write in either form — and `dot_bound` sizes
  the plain forms, not a cluster block.
- **The cost and heuristic projections must be concrete named
  functions** today; a generic one does not resolve when passed, which
  is filed against the toolchain.
- **Two sites in `grwalk` are written around a `var` list parameter**:
  `seek_cycle` returns the cycle rather than filling one through an
  out-parameter, and `tarjan` rebinds the stack from `list.slice`
  rather than popping a parameter.  Filed as
  `language/a-var-list-parameter-that-is-reassigned-does-not-write-back`.
- **No `@tier(embedded)` claim**, and none is intended: every
  structure is a growable list and a traversal allocates a frontier.
- One dependency, **geometry-nv**, load-bearing for the points a
  layout answers and their arithmetic, and for nothing else — the
  graph itself is indices and weights, with no geometry in it.

## 0.0.4 — 2026-10-25

A call that passes a variable to a `var` parameter now writes the `var` marker, which the 0.21.1 compiler asks for (E2050).  The package needs Novo 0.21.1 or later.  A file that names a sibling module's type, function or constant now has the `use` line for that module (E2033, E2003).  No signature and no behaviour changed.

## 0.0.3 — 2026-09-28

The dependency ranges move to the dependencies' current releases.  A
pre-1.0 caret range admits only the release it names, so the old
ranges held this package on interface releases, and a program could
not take this package beside those packages' current releases.  No
signature in this package changed.

- geometry-nv: `^0.0.1` to `^0.1.0`.

## 0.0.2 — 2026-09-15

README rewritten to the package README style guide (docs/writing-a-readme.md); no change to the interface.

## 0.0.1 — 2026-09-11

The **interface**: every signature and every effect row, and no bodies.
`stability = "draft"`, and the release is recorded `implemented = false`.

### Added

- `grbuild` — `GrGraph<N, E>` with node and edge weight parameters,
  adjacency the value owns, and two removals with two names because the
  index rule differs between them.
- `grwalk` — breadth first with a node filter, depth first in both
  orders, Kahn's topological sort, Tarjan's strongly connected
  components, connected components, layers and a two-colouring.
- `grpath` — Dijkstra, A\* with a caller-supplied heuristic, a minimum
  spanning forest, and the cost of an edge as a projection.
- `grlay` — circular, layered and force-directed layout, answering
  geometry-nv points and drawing nothing.
- `grdot` — DOT export into a cursor, with quoting refused rather than
  warned about.
- `grfault` — the few operations that can fail, with a cycle carried as
  its nodes.

### Known

- **`GrGraph<N, E>` is the load-bearing interface**, and an index is a
  position rather than an identity. `remove_node` swap-removes and
  names both indices that moved; `remove_node_stable` leaves a hole.
- **Every traversal takes a node filter**, and the start is filtered
  too.
- **An order is a list**, not a callback — which is what keeps this
  `core`.
- **Determinism is a promise**: Kahn, Kruskal and Tarjan all break ties
  by ascending index, the layout seed is a hash of the index, and
  force-directed layout runs a fixed step count.
- **A cycle is reported with its nodes.**
- **A negative edge weight is refused**, and Bellman-Ford is named as
  absent rather than approximated.
- **Layout answers points.** `std.canvas` is `[io]`, so drawing here
  would make the package `host`.
- The cost projection must be a **concrete** named function today; a
  generic one does not resolve when passed, which is filed against the
  toolchain.
- **No `@tier(embedded)` claim.** Every structure is a growable list.
- One dependency, geometry-nv, for the points.
