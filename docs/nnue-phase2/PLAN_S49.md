# PLAN S49: close the search and speed gap (draft r1, 2026-11-28)

Goal 5 of `docs/ROADMAP_DUAL_ENGINE.md`. Follows PLAN_S48 ("Search gap with the same network") and the rewrite
design of PLAN_S46 §4 / PLAN_S47 §9 (branch `s47-core`). Draft for a council plan check, then the user's go-ahead.
Nothing here has run yet except the profile in §1.3.

## 1. What is measured

### 1.1 The gap with the same network (PLAN_S48, 2026-11-27, PC, s48h4 in both engines)

| Ours vs YaneuraOu V9 + s48h4 (YaneuraOu 100k nodes, 1 thread, 64 MB, 128 games a row) | Score | Elo |
|---|---|---|
| 1x nodes | 10.5% | −371 ± 98 |
| 2x | 18.4% | −259 ± 78 |
| 4x | 32.4% | −128 ± 64 |
| 8x | 52.3% | +16 ± 60 |
| 16x | 70.7% | +153 ± 66 |
| 1 s byoyomi, 4 threads, 256 MB, 100 games | 3.5% | −576 ± 185 |

- Search: parity at ~7.5x nodes, ~+130 Elo per doubling: ~3 doublings at equal nodes. Older rows with other networks
  said the same (8.5x, PLAN_S47 §1) and YaneuraOu's own 8x is worth about +500 at 100k (PLAN_S47 §5), so the gap is
  not a network artefact.
- Speed: at 1 thread YaneuraOu does 100k nodes in 66 ms (~1.5M nodes/s, AVX512VNNI build on the PC), we take 271 ms
  (~370k/s): ~4x, ~2 doublings. Both count quiescence nodes.
- Time use: we use ~0.75 s of a 1 s byoyomi, YaneuraOu ~0.90 s (~1.2x).
- Together ~5 doublings; at ~130 per doubling that predicts about −650, and the clock row is −576 ± 185.

### 1.2 What the losses look like

The user's three latest even games (`matches/user_games/2026-11-27_*`): the two losses to YaneuraOu were decided by
2-3 moves each that our engine scores within ~100 cp of the best move while Suisho5 at 30 s puts them 130-750 below.
Move 83 of the PC loss is inside our own Lazy SMP run-to-run spread (5e6f 5/6, 5e4f 1/6, 5c4a+ seen at d14; a
whole-game replay in one process plays 5e6f): no game-only bug, a depth miss (note of 2026-11-28, 080da75).

### 1.3 Where our time goes (2026-11-28, Mac M-series, 1 thread, `sample` 20 s, middle-game position, 551k nodes/s)

Self time of the search thread, by function family (`matches/s49/profile/`: sample.txt, cat.awk; reproducible in two minutes):

| Family | Share | Biggest entries |
|---|---|---|
| NNUE | 31.5% | `forward_from_activations` 18.7% (layers 2-4: i32 activations x i16 weights, generic code), `nnue_make_move` 5.5%, `evaluate_dual` 3.8%, `refresh_pov` 2.3% |
| Move generation and legality | 21.8% | `MoveTestFilter::test` 5.2%, per-piece generation 4.5%, `generate_all_piece_moves_into` 2.7% |
| SEE | 18.9% | `exchange_from` 5.2%, `attackers_of` 4.9%, `uncover` 4.0%, `order_see` 3.7% (SEE for ordering every move) |
| Search and history | 10.2% | `lean_qsearch`, `lean_inner`, history lookups |
| Allocation, copies, sort | 8.5% | quicksort 1.9%, memmove, malloc/free, SmallVec clone |
| Clock reads | 5.1% | `mach_absolute_time`, `Instant::elapsed` |
| Hash | 1.6% | |

The standard network's layers 2-4 are int8 weights on u8 activations clipped to 0-127; our forward runs them in
i16/i32. A staged picker would compute SEE only for captures that reach their stage.

## 2. The plan

Two tracks, in this order. Both are judged against YaneuraOu running the same network (s48h4), the only measure
that separates search from network.

### Track S: speed of the shared parts (first; ~3-5 days of my work, Mac minutes per check)

Only code the new core will reuse unchanged: the network forward and accumulator, SEE, legality, clock polling,
allocation. No search decision changes, so each step is checked by an identical search (same best move, score and
node count at fixed nodes on 1 thread, 40+ positions; fixed-depth fingerprints can move because IID reads the clock)
and by nodes per second. Portable: algorithmic first, SIMD only with a scalar baseline and runtime dispatch
(x86 AVX2/VNNI, ARM NEON dot product).

| Step | Change | Expected gain (my guess from §1.3) |
|---|---|---|
| S1 | read the clock every N nodes, not every node | ~5% |
| S2 | network layers 2-4 in the standard int8 x u8 form, SIMD with dispatch | forward 18.7% → ~5%: ~15% |
| S3 | accumulator update/refresh SIMD, no per-move allocation | ~5% |
| S4 | SEE: cheaper attackers/x-rays; SEE only where the picker needs it (some of this waits for the core's picker) | ~5-10% |
| S5 | legality: pseudo-legal generation with legality tested only on the moves searched (pins and king moves) | ~5-10% |
| S6 | no allocation, sort or SmallVec clone per node | ~5% |

Together ~1.5-1.8x (~0.7 doublings), not the 4x. **Check:** nps on 1 thread, Mac and PC, at identical search.
**Value:** a ship by itself if the 4-thread 1 s gate passes (a true +40 passes ~90%); my guess +40 to +90.

### Track C: the new search core (after S; PLAN_S47 §9 milestones, updated)

`src/search/core/`, switch `SHOGI_CORE=1`, lean untouched as the control. Design as PLAN_S46 §4: per-ply stack;
table entry with static eval and was-PV; staged picker (table move, good captures, quiets by history, bad captures;
own evasion order); one stats module (main, continuation, capture, evasion histories; correction); PVS node with
three node types, reductions as one sum in fractional plies, pruning by reduced depth, singular / negative / double
extension; own table-backed quiescence; every constant in `params.rs`, in units of a per-network scale.

| Milestone | Work | Check |
|---|---|---|
| C1 (~4-5 days) | the core as above, shogi rule tests first (perpetual check, superior/inferior repetition without table poisoning, pawn-drop mate, no-move loss, mate distances through the table, `searchmoves`, stop latency) | 200 legal games at 4 threads; whole games in one process |
| C2 (~1 day) | starting constants from our own statistics, scaled to s48h4 | rung row (below), expected below lean |
| C3 (2-3 PC nights) | SPSA in phases of 8-20 constants, self-play on s48h4, fixed time ~100 ms then a slower confirmation; a control run of lean with the same budget | a held-out rung row per phase |
| C4 | verdict | the rule below |

**The rung:** YaneuraOu + s48h4 at 100k nodes, 1 thread, ours at 8x (lean today 52.3%, 128 games), 480 games
paired by opening with a lean row of the same openings.

**Early kill (Grok, PLAN_S47 §10):** after C2, if the untuned core is > ~150 Elo behind lean on the rung with ~5x
lean's nodes to depth 12, stop before tuning.

**Verdict (PLAN_S47 §9, kept):** after C3, core vs lean on the rung: >= +40: go to the gate; within ±40: one more
tuning phase; below −40: stop the rewrite.

### Not in this plan

Time use (0.75 of 0.90 s): a separate small change, measured on its own. The network track. Thread scaling
beyond 4 (the user plays 16): checked once per ship, 100 games.

## 3. The four questions

1. **Effect against resolution.** S: a speedup is measured exactly (nps at identical search); its Elo only needs one
   gate, and +40 passes ~90%. C: the rung at 480 paired games resolves ~±25 Elo; the verdict band is ±40.
2. **State as games use it.** S changes no state. C replaces the per-thread stack, histories and table entry: whole
   games in one process at 4 threads before any gate; helper threads' tables survive only through park/unpark.
3. **Test against use.** S: nps on both machines; gate at 4 threads 1 s. C: the rung is 1 thread fixed nodes; the
   gate is 4 threads 1 s; a 16-thread check before a ship.
4. **The measured gap.** S addresses ~0.7 of the ~2 speed doublings. C addresses the ~3 search doublings; past
   councils put full parity from a rewrite at 5-35% over months. Expected from C if it survives: +100 to +250.

## 4. Questions for the council

- Is speed first right, or does the picker (staged generation, lazy SEE and legality) make most of S4-S6 core work?
- Is the rung (1 thread, fixed nodes, 100k) the right yardstick for a design that must win at 4-16 threads and
  minutes a move? What should replace or join it?
- Is the verdict rule fair to a new core whose constants have had two PC nights against lean's months?
- What in §1.3 is wrong or misleading (sampling a single position, Mac vs PC, self time vs inclusive time)?

## 5. Council (2026-11-28, plan check of r1)

Members: Claude Opus 5.5 (high), GPT-6.2 Sol (high). Gemini 4 Argon (Cursor): no review, usage limit until 2026-12-11;
not replaced. One round. Brief `matches/s49/council_plan_1128.md`; full answers in their threads (Opus also in
`~/.claude/plans/t3-code-the-agent-fluffy-gray-of-590a6b4e-72f2-474b-a18b-5dc412415d6f.md`).

**Did not hold up (lead's r1):**
- §1.3 "clock reads 5.1%": the grouping summed every thread. `Instant::elapsed` and `dispatch_time` are in the
  per-depth info threads; the search thread's own clock samples are ~1.2% and sit under the allocator's `free`.
  The search already reads the clock every 1,024 nodes (`TimeCheckFrequency`, `src/types/search.rs:2033`; lead
  checked). S1 is dropped.
- §1.3 implied layers 2-4 had no SIMD: `layer_2_fixed_i32` already has NEON and x86 `pmaddwd` paths
  (`src/evaluation/nnue.rs:1825`; lead checked). S2 is a narrower kernel (u8 x int8 dot product) replacing a 16-bit
  one, so its gain is smaller than r1 assumed.
- "S changes no state": S3 touches the per-thread accumulator snapshot stack; whole games at 4 threads in one
  process are needed.
- "480 paired games resolve ~±25": one 480-game row is about ±31 at 95%; core minus lean is a difference of two
  rows, about ±40-45. A truly +40 core would read >= +40 only about half the time.
- The profile is one position searched 24 s (one thread, self time only, Mac only); not a basis for PC targets.

**Agreed and adopted:**
- Interleave the tracks. S2 (int8 layers 2-4, bit-exact) and the accumulator half of S3 stay in S: exact, shared
  with the core, no picker needed. S4 (lazy SEE), S5 (deferred legality) and S6 (picker-owned buffers, no per-node
  sort) move into C1: in lean they change move order, which breaks the identical-search check.
- New speed item (Opus; lead checked): every move-generation call does an ungated global `fetch_add` on
  `SIMD_TELEMETRY` (`src/moves.rs:573, 582, 590`; `src/utils/telemetry.rs:254-268`), one shared cache line for all
  threads. Size unknown: measure per-thread nps at 1, 4, 16 threads.
- Before targets: profile several positions (quiet, captures, checks, drops) on both machines with per-caller
  inclusive time; explain the PC's 370k nodes/s vs the Mac's 551k (per-move overhead in the 271 ms, build flags).
- Track C yardsticks: the fixed-node rung for fast iteration only; verdicts also on a fixed-time rung (so node cost
  counts) and a 4-thread 1 s row against YaneuraOu + s48h4 with a lean control; a 16-thread check before a ship.
  Verdict by SPRT core vs lean at 4 threads 1 s, or >= 1,000 rung games, not 480.
- C1 first configured to mimic lean's reductions and pruning, within ±25 of lean on the rung, to separate
  implementation bugs from design (Opus). Stop after two failed debugging rounds.
- Before 2-3 PC nights of SPSA, a 4-thread 1 s pilot (Sol); stop if the first SPSA phase gains less than lean's
  control run with the same budget (Opus).

**Odds and effects (guesses):**

| | Opus | Sol | Lead (r2) |
|---|---|---|---|
| S: speedup without S1 | 1.25-1.45x | 1.1-1.3x | 1.2-1.4x |
| S: >= 1.5x and gate pass | ~30% | 5-12% | ~15% |
| S: Elo | +50 to +130 | +10 to +40 | +30 to +80 |
| C: lean + 40 on the rung after C3 | 15-20% | 20-30% | ~20% |
| C: at the first gate | 0 to +150 | −80 to +60 on the rung | |

Opus is more optimistic about S than Sol; the existing SIMD (Sol's point, checked) argues for the lower half.

## 6. Plan r2: next steps

1. **Measure (Mac ~30 min, PC ~20 min, no games):** profile 4-6 positions, 10 s each, per-caller inclusive time,
   search thread only; per-thread nps at 1/4/16 threads; on the PC `go nodes 100000` wall time vs reported nps.
2. **S2 offline check (~1 h of work, 1 min to run):** int8 forward vs the current one on activations dumped from a
   search; must be bit-identical; ns per evaluation. Stop S2 if the forward is under ~12% of PC time.
3. **S bundle:** S2 + accumulator SIMD + telemetry atomic gated off; identical search at 1 thread, nps on both
   machines, whole games at 4 threads; then the gate (PC 4-7 h, user's OK). Stop the track if the projected total
   is under 1.2x.
4. **C1 in parallel:** the core in mimic-lean mode first, rule tests, then the design of PLAN_S46 §4.

## 7. Handoff (2026-11-29): research before r3, on hold

**Status.** Paused by the user on 2026-11-29: the odds in §5 (S +30 to +80; C ~20% to beat lean by 40) are too
small for the goal (approach YaneuraOu + Suisho5; 8 of 10 against a1-strength opponents). More research and planning
come before any coding. Nothing is running; the PC and the Mac are idle. Steps 1-4 of §6 are **not** started and
should not start without a fresh go-ahead. The user is working on the public GitHub site in the meantime.

**User decisions (2026-11-29):**
- MIT and other permissively licensed engines (e.g. Caissa, Patricia): **study for ideas only, no adopting code**,
  the same rule as for YaneuraOu.
- Paid compute: "depends on cost, but probably not. This is just a hobby project for now." Plan around the PC and
  the Mac.

**Why r2 is underwhelming.** Our own untuned design, two PC nights of tuning, judged against a search tuned for
months: a bet for a small, uncertain gain. The gap is ~5 doublings (~3 search at equal nodes, ~2 speed; §1.1).
We know its size, not its composition.

**Research to do first (no match time unless noted):**

1. **Where the 3 search doublings go.** Black-box comparison, same network (s48h4) in both engines, same positions:
   depth reached at equal nodes, time to the right move on a set of positions where we miss (user games, judged by
   Suisho5 at 30 s), our own tree statistics (first-move cut rate, effective branching factor, quiescence share,
   re-search rate, extension share). ~1 h of Mac. Past levers all came from measuring first (root LMR +73, delta
   pruning +101, hash size +202).
2. **Field study, ideas only.** Permissively licensed chess engines (Caissa MIT C++, reported ~3,600 CCRL; Patricia
   MIT C++), checked on GitHub 2026-11-28; most others are GPL, and Viridithas is now AGPL. Public test histories
   (OpenBench instances, fishtest) for the worth of each search feature. Same rule as YaneuraOu: no code, no constants.
3. **Shogi write-ups.** World Computer Shogi Championship appeal documents, YaneuraOu's blog (ideas only, no GPL
   source), dlshogi and Apery papers: which chess search ideas carry over, especially for drops, checks and
   interpositions.
4. **Speed.** Move generation + SEE are ~40% of our time (§1.3, one position; see §5 corrections). Survey publicly
   described shogi board layouts and reported speeds (Sekirei, Rust MIT/Apache with NOTICE; others). Settle the PC
   370k vs Mac 551k nodes/s question (§5).
5. **Tuning compute on our own machines.** Games per SPSA phase needed; PC throughput at the needed time control;
   whether the PC alone can tune a whole search, as YaneuraOu's V9 did with far more games.

**Output.** A research report with 2-3 ranked routes, each with mechanism, evidence, expected Elo and odds, cost in
Mac and PC hours; then a direction council (Opus, Sol, Gemini; Gemini's Cursor limit resets 2026-12-11), then
the user's choice. Keep r2 (§6) as the fallback.

**Where things are.**
- Gap measurement: PLAN_S48 "Search gap with the same network"; PC results `matches/s48/search/pc/`.
- Profile: `matches/s49/profile/` (sample.txt, cat.awk: counts every thread; see §5).
- Council brief: `matches/s49/council_plan_1128.md`.
- Game analyses: `matches/user_games/2026-11-27_*` (move 83 replay tools: `matches/s48/tools/replay.py`,
  `fresh_repeat.py`).
- Earlier rewrite designs: PLAN_S46 §4-§9; PLAN_S47 on branch `s47-core` (§9 milestones, §10 routes to parity).
