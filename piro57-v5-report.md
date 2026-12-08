# piro57-v5 report — 2026-12-08

## What v5 is

The approved merger: piro57-v4 exactly as-is (v3 fast core, Texel/MinimalChess
eval, 4 verified bug fixes, 427-position strategy repertoire, human model,
user-set error rates, budgets/depths, Stockfish gold arrow depth 19/2500 ms,
tablebase, board/pieces/UI), with only its one weakness fixed — the
hand-written evaluation terms (trapped piece, king safety, pawn structure,
etc.) were scaled by `EVAL_REST_W=0.188`, so raw search rated the trapped
10.Nxa8 capture best. v5 raises that weight to **0.5**.

## Files

- Base: `piro57-v4.html`, 2,989,989 bytes,
  SHA-256 `0e290a43f0985c65a68d1cb92d56a8de912d4ec9040b0761bf2d5ebf37d533e1`
- Final: `piro57-v5-final.html`, **2,990,307 bytes**,
  SHA-256 `259c37cf120424e3a78a7d4a7965f483257c25fd2aa1de2aa6abff504eec7deb`

## Exact code changes (whole diff vs v4 = 4 lines)

1. `<title>piro57</title>` → `<title>piro57-v5</title>`
2. Brand label `piro57` → `piro57-v5` (div text + aria-label)
3. `const EVAL_REST_W=0.188;` → `const EVAL_REST_W=0.5;`
4. One header comment documenting the v5 merger.

Nothing else changed. localStorage keys (`piro57-cloud-eval`, etc.) were kept
unchanged so user settings carry over.

## EVAL_REST_W sweep

Method: engine extracted from v4 exactly as in `piro57_test.js`, only the
`EVAL_REST_W` constant overridden per value. Root scores from
`scoredMoves` + `refineRoot(450)` at 2100, Hikaru on, mistakes −50%, seed 42,
in the position before 10.Nxa8
(`r1bk1b1r/ppN2ppp/2np4/8/4nq2/8/PPPPQ1PP/RNB1KB1R w KQ - 0 10`, 18 plies).
Opening evals are `evaluate()` from White's perspective. Baseline W=0.188
reproduced the v4 analysis numbers exactly (Nxa8 −57 best, Nd5 −133 #4).

| W | start | 1.e4 | 1.d4 | 1.Nf3 | Nxa8 rank/score | Nd5 rank/score | best move |
|---|---|---|---|---|---|---|---|
| 0.188 (v4) | 0 | +55 | +70 | +50 | #1 / −57 | #4 / −133 | Nxa8 |
| 0.25 | 0 | +55 | +70 | +50 | #2 / −87 | #4 / −137 | Nc3 (−72) |
| 0.30 | 0 | +54 | +70 | +50 | #2 / −108 | #4 / −140 | Nc3 (−73) |
| 0.35 | 0 | +54 | +70 | +50 | #3 / −134 | #4 / −143 | Nc3 (−74) |
| 0.38 | 0 | +54 | +70 | +51 | #4 / −152 | #3 / −141 | Nc3 (−74) |
| 0.40 | 0 | +54 | +70 | +51 | #4 / −161 | #3 / −143 | Nc3 (−75) |
| 0.42 | 0 | +54 | +70 | +51 | #4 / −171 | #3 / −144 | Nc3 (−75) |
| 0.45 | 0 | +54 | +70 | +51 | #4 / −185 | #3 / −146 | Nc3 (−76) |
| 0.48 | 0 | +54 | +70 | +51 | #5 / −199 | #3 / −147 | Nc3 (−76) |
| **0.50 (v5)** | **0** | **+54** | **+70** | **+51** | **#5 / −209** | **#3 / −148** | **Nc3 (−76)** |
| 0.60 | 0 | +54 | +69 | +51 | #5 / −257 | #3 / −154 | Nc3 (−90) |
| 0.70 | 0 | +54 | +69 | +52 | #6 / −304 | #3 / −160 | Qf3 (−118) |
| 0.85 | 0 | +53 | +68 | +52 | #6 / −373 | #2 / −167 | Qf3 (−139) |
| 1.00 | 0 | +53 | +68 | +53 | #7 / −447 | #2 / −176 | Qf3 (−160) |

Before 9.f4 (`r1bk1b1r/ppN2ppp/2np4/4q3/4n3/8/PPPPQPPP/RNB1KB1R w KQ - 0 9`):
v4 (0.188) rates Nxa8 best (+69) with f4 #3 (+54). At W=0.40–0.50 best is
Nb5 (+51…+58) and f4 is #3 at −19…−23, about 75cp below best. Warning:
at W=0.60 f4 becomes best again (+41) — higher is not monotonically safer,
which is one reason for stopping at 0.5.

### Why 0.5 and not the smallest passing value

- W=0.25 already puts a sound move (Nc3) above Nxa8, but Nxa8 stays #2 and
  above Nd5 — thin margin, trapped capture still nearly best.
- W=0.40/0.45 put Nd5 above Nxa8 in raw search, but actual picks still
  played **Nxa8 1/20** (error-band pick; the guard no longer vetoes it once
  it is not the search-best move). They fail criterion 1.
- W=0.48 passes picks (Nxa8 0/20, Nd5 19/20 + Nb5 1/20).
- **W=0.50** passes with the widest clean margin (Nd5 62cp above Nxa8,
  Nd5 picked 20/20) and is a round half-weight. Chosen.

## Test results for v5 (W=0.5)

Same harness/positions/seeds as `piro57_test.js` unless noted. Queen/rook
suites were sharded by Elo across 4 parallel Node processes (same seeds).

1. **Before 10.Nxa8** (2100, Hikaru on, mistakes −50%): raw best Nc3 −76,
   Qf3 −108, **Nd5 #3 −148, Nxa8 #5 −209**. Actual picks: **Nd5 20/20,
   Nxa8 0/20**. (v4: Nxa8 best −57, picks Nd5 14 / Nb5 6 / Nxa8 0.
   piro57: Nd5 best −195, Nxa8 −213.)
2. **Before 9.f4**: raw best Nb5 +51, f4 #3 −19. Picks: Nb5 19/20,
   Nxa8 1/20, **f4 0/20**.
3. **Queen hang** Q1–Q5 × 1700/2100/2300/2500 × 20 seeds: **0/400**
   (every cell 0/20). Same as piro57 and v4.
4. **Rook-for-bishop** E1–E3 × 1700–2500 × 20: **0/240** (every cell 0/20).
   v4 was 2/240 under a reused-context method; this run used fresh contexts
   per pick as in `piro57_test.js`, so the comparison is indicative, not
   identical-method. No regression either way.
5. **Opening eval sanity**: start 0, 1.e4 +54, 1.d4 +70, 1.Nf3 +51 —
   essentially v4's values (0/+55/+70/+50), none worse than start.
6. **Speed/depth** (Italian middlegame FEN from `piro57_test.js`, median of 3,
   this VM): fixed depth-5 root search **v5 3,478 ms** vs v4 3,968 ms vs
   piro57 5,482 ms; fixed depth-4 v5 1,212 ms vs v4 1,487 ms. Within real
   budgets, completed depth 4 at 2100 (median 1,724 ms) and 2300
   (1,681 ms); at 2500 depth 3–4 (1,675 ms), same as v4. No speed regression;
   the 2100 depth-5 target still is not reached inside the 1,700 ms budget
   on this VM, so phone depth on the Helio G85 still needs a real test.

Final shipped file re-verified directly (not via override): opening evals
0/+54/+70/+51, Nxa8 #5 −209, Nd5 #3 −148, best Nc3 −76.

## Side effects / remaining risks

- **Deviation from the Texel fit:** 0.5 is no longer the fitted optimum
  (0.188); it deliberately trades some fitted accuracy for trapped-piece /
  king-safety judgement. Eval scores spread wider (best score in the test
  position −76 vs v4's −57; piro57 was −195).
- **Error-model windows:** in the mistakes-scaling position, error picks per
  4,000 rolls at 2100 went from v4 Normal 420 / −50% 183 / −100% 0 to
  **v5 Normal 306 / −50% 128 / −100% 0** — wider score spread means fewer
  candidates fall inside the loss bands, so effective error frequency is
  somewhat lower in this sample. The user-set rates themselves are unchanged.
- **Non-monotonicity:** W=0.60 makes 9.f4 best again; the safe region found
  here is roughly 0.48–0.50 for all criteria together. Do not raise further
  without re-running the full suite.
- Search is time-budgeted, so root scores vary slightly run to run near
  depth boundaries (seen once at W=0.5 before 9.f4); pick tests used the
  standard 20 seeds.
- Full piro57 suite (openings book length, tactics, tablebase, Hikaru,
  strategy sim) was not re-run end-to-end for v5; only the six criteria
  above plus mistakes scaling. Those subsystems are byte-identical to v4
  except through eval scores.
- Phone (Helio G85) speed/depth and gold-arrow behaviour still need Noman's
  on-device test before v5 replaces piro57 as default anywhere.
