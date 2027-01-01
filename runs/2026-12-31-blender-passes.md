# 2026-12-31 blender passes

all calls: hemmingway-1.5 at https://hemmingway.io/v1, prepaid key. costs are
estimates from token sizes unless a call printed its line.

- smoke, one sentence through scripts/hemmingway-pass.py: gates 3 findings to 0. fractions of a cent.
- full draft pass 1 (4423 words): gates 13 to 14. kept structure (26 fences, 23 images). dropped one example id. about $0.02 estimated.
- full draft pass 2, tightened prompt: gates 13 to 12. ids kept 3 of 3. curly quotes persisted. about $0.02 estimated.
- strands wire proof: Agent on OpenAIModel returned one clean polished sentence. fractions of a cent.
- dry run, cost section copy through scripts/strands-polish-section.py (agent plus gates tool, reasoning low, seed 7): DESTRUCTIVE. table split cell-per-line, capture date dropped, first person inserted, curly quotes back. copy only, originals untouched. about $0.01 estimated.

standing rule from the dry run: hemmingway never sees tables or code. polish prose segments only, reattach evidence after, diff before keeping.

## experiments, same cost copy

- B (strands agent, no tools, 1.5, seed 7): table structure intact, but cell wording drifted, links rewritten to relative, first person back. tools were not the sole poison.
- A (numbered prose-only segments, 1.5): mechanically clean, but the model condensed three lines and deleted every number. correction: not a ban. 1.5 is a voice model that was graded here against a fidelity rubric, which was the wrong test. scope it to voice and flow on prose-light sections; keep it off evidence-dense sections.
- A with hemmingway-1: every number kept, table intact, no voice drift. vehicle found.

## loop 1, hemmingway-1 segmented, all five sections

- opening, batch, desk-mcp, jobs: zero number drops across all four, gates clean on three, one introduced `easily` fixed by hand.
- cost: one introduced orphan lead, rejoined by hand.
- assembly rebuilt at 3991 words, gates exit 0, cost table intact. loops 2 and 3 banked unused: no findings remain, further passes add drift risk only.
- total day spend estimated under $0.20 against the $5 prepaid key.
