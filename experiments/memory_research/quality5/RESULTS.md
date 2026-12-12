# Five functional coding checks

One greedy sample per arm per problem, seed 42, a 69,632-token output ceiling and 65,536 thinking allowance. Each task requested a pure Python function. The judge and 621 hidden inputs with expected answers were frozen before generation. Each arm received the same task text. The two text arms used identical request payloads. Mounted KV used a primed block and the same user instruction. No custom loop-breaker option was requested in any arm.

S is the separate official Flare v0.7.4 install, C the custom build with ordinary text, D the same custom build with mounted KVDeck. The same single-GPU WARMIND Qwen4 file was used. Both custom conditions loaded the KVLink adapter at 0.35. These are original tasks, not an external benchmark.

## Correctness by problem

| Problem | Stock text S | Custom text C | Mounted D |
|---|---:|---:|---:|
| allocate | 124/124 | 124/124 | 124/124 |
| edits | 125/125 | 0/125 | 125/125 |
| waves | 123/123 | 123/123 | 123/123 |
| journey | 125/125 | 0/125 | 125/125 |
| jobs | 117/124 | 124/124 | 124/124 |

The primary measure is problems passing every check. The per-case total is descriptive. Generated tests sharing one problem are correlated. The judge accepts raw Python or one unambiguous fenced module for behavioral scoring, tracked separately below. A mutation of an input counts as a failure.

| Arm | All tests passed | Raw module | Passed checks | MeanGen | MaxGen | Cutoffs |
|---|---:|---:|---:|---:|---:|---:|
| S | 4/5 | 5/5 | 614/621 | 21911.0 | 66319 | 0 |
| C | 3/5 | 3/5 | 371/621 | 24301.4 | 66327 | 0 |
| D | 5/5 | 2/5 | 621/621 | 17574.6 | 53169 | 0 |

## Controls and limits

All five independently written reference implementations passed every hidden check. Five deliberately incorrect variants each failed. Expected outputs stayed outside the isolated candidate process. Resource limits and the import allowlist applied to every arm.

Prompt lengths matched on 5/5 stock and custom text calls. There were 2 calls with nonzero engine token residuals. No speed or cost claim is made.

### Teaching exercise

Predict what happens if an implementation discards all but the earliest arrival at each intermediate station. A later arrival can still board the same onward leg with fewer transfers. The final destination arrival ties, but the shorter route should win. Check the journey controls before accepting an optimization.

These five problems cannot establish broad coding superiority, engine-only attribution, or release readiness. The next useful control holds adapter state constant and adds a separate held-out set before looking at answers.
