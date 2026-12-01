# Pull request template — Ooya site (copied from the central rules repo, Block A)

## RULES ADDED 2026-12-01 (WF-11 amended, White House v0.11 to v0.13) — apply to Block A and Block B
- Owner steps: 0 to 5 (10 for URL / SEO / generator orders). A step that only reads a file, a diff, a count or a header is a CC or Chat check (a Part 2 row where the PR has one), never an owner step.
- Documents only (no live site, screen or setting to look at): write `QA: none, documents only` after the evidence line. No boxes, `Boxes: 0 of 0`. The state is NO STEPS: Chat runs the full check and says PASS or FAIL in chat; the owner still merges.
- Paste rule: paste the block as plain text, never inside a code fence. Step lines and `- [ ] ALL DONE` start at column 0; each PASS and FAIL box is indented exactly 3 spaces under a numbered step (under a `### STEP` heading, as laid out below, the boxes stay at column 0). A line indented 4 or more spaces outside a list, or a tab, renders as code and shows no boxes.
- Evidence line (nobody ticks): add `QA targets exist: yes, <list>` and `Boxes: <found> of <expected>` (expected = 2 per step + 1 for ALL DONE). Documents only: `QA targets exist: n/a, documents only` and `Boxes: 0 of 0`. After the PR opens CC reads the body back by API and counts the box lines (0 to 3 spaces, then `- [ ]`); a different count is fixed and counted again; a wrong count = INCOMPLETE.
- A missing QA target (the address does not answer, the file is not in the branch, the deploy or preview is not live): that step reads `BLOCKED: <reason>`, the PR opens as a draft and is never merged; ticks on it are void (INCOMPLETE).

## BLOCK A — OWNER QA (paste in the PR that carries the list: the site PR, or the one central PR of an injector or central-only order)

## OWNER QA — the owner ticks; Chat and CC read this before the next prompt (WF-11)
How: for every step tick **PASS** or **FAIL** (one only). On FAIL, write a comment on this PR that starts `QA-FAIL [step number]:` and say what you saw (screenshot if you can). When every step is ticked, tick **ALL DONE**. QA is not closed until ALL DONE is ticked. Start only when the PR text says the deploy (and any generator run) is green.
At most 5 steps (10 only for URL / SEO / generator orders). Checks a robot already shows (Actions green, Check Pictures, SEO Watch) are not steps — Chat reads them.

**IMPACT:** [CC fills in from KNOWLEDGE_MAP — which sites, pages or workflows this change can affect, or "none"; say "injector untouched" when js/ is not changed]

### STEP 1 — [one action, tap by tap, with the full address] → EXPECTED: [what you should see] (proves: [what this step shows is right])
- [ ] PASS
- [ ] FAIL

### STEP 2 — [one action] → EXPECTED: [what you should see] (proves: [...])
- [ ] PASS
- [ ] FAIL

### ALL DONE
- [ ] I ticked PASS or FAIL for every step above.

**Not verified by CC (for the owner's awareness):** [list — CC cannot open the live site]
