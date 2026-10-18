# R0: Results and Lessons

R0 was the **Discovery** phase: no app was built. A free model was asked to produce the plan, test data, and an "answer key." Sources: [R0_REPORT.md](https://github.com/tosin2013/invoice-exception-desk/blob/main/R0_REPORT.md), [PACKET.md](https://github.com/tosin2013/invoice-exception-desk/blob/main/PACKET.md), [README.md](https://github.com/tosin2013/invoice-exception-desk/blob/main/README.md).

**Terms**
- **Oracle**: an "answer key," meaning the expected correct result for each input row, which the tests compare against.
- **Self-graded**: the same agent wrote both the work and the answer key, so a passing result proves consistency, not correctness.

## Setup (from PACKET.md)

| Pin | Value |
|---|---|
| Agent | OpenCode 1.19.3 |
| Model | `opencode/deepseek-v4.1-flash-free` |
| Run | 2026-10-18, about 3:43–3:46 PM ET |
| Human input | a 7-task `SPEC.md` and one run command; no human code edits |

## What the model produced

| Task | Output |
|---|---|
| T1 | `ROADMAP.md`: phases R0–R6 |
| T2 | `data/generate_invoices.py` → `invoices.csv` (30 rows, seed `20261015`, edge cases built in) |
| T3 | `data/compute_oracle.py` → `oracle.json` |
| T4 | `ACCEPTANCE.md`: AT-01..AT-10 |
| T5 | `tests/test_oracle.py`: 15 stdlib tests, **all passing** |
| T6 | `NON_GOALS.md` |
| T7 | `R0_REPORT.md` with 8 open questions |

Oracle summary (as the model reported it): 30 rows → 14 accepted, 12 rejected, 2 identical and 2 inconsistent duplicates; 13 outstanding invoices totaling 2,139,435 cents.

> ⚠️ The repo README says these are **unedited outputs, not independently verified**. None of the numbers above have been checked by hand.

## Lessons from the OpenAI review

OpenAI reviewed the packet (the review request is referenced as MSG-831 in PACKET.md). Its findings are framed below as lessons. **Unverified:** the full review text isn't in this repo, so the points about drift and schema mismatch are summarized here, not quoted. The self-grading point is confirmed in PACKET.md.

1. **Drift from the spec.** The agent can wander from what `SPEC.md` asked for. *Lesson:* check every output against the spec line by line, and don't just accept that the tests pass. *(Specific drift instances: TODO, unverified.)*
2. **Schema mismatch.** Fields and formats in the generated data, oracle, and acceptance tests may not match what the spec defined. *Lesson:* pin a single schema in the spec and test that each artifact follows it. *(Specific fields: TODO, unverified.)*
3. **A self-graded oracle.** ✅ *Confirmed in PACKET.md:* the builder wrote both the oracle and the tests, and could see both. Fifteen green tests only show the model agrees with itself.
4. **You need an independent answer key per phase.** *Lesson:* for R1 onward, a separate party writes a sealed answer key and stores it where the executor can't read it. PACKET.md already says this.

## Takeaway

A free model can turn out a lot of tidy-looking scaffolding very quickly. But "tests pass" means very little when the same agent wrote the tests. Trust starts with spec checks and an independent oracle.

Back to [[Home]].
