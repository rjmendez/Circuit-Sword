# Local-model dedupe prompts (qwen3:4b-instruct-2507, 16k ctx, no tools)

Target alias: `loci-local` (tool-free). Draft only. Nothing here has been run.

**Assumed finding shape** (I have not seen the real ARTEX schema, so adjust the field names):
`{id, task, goal, claim, evidence: [str], source: str, confidence: low|med|high}`

## Budget rules for a 4B / 16k model
- Batch at most **12 findings** per call, or about 6k tokens of input. Keep the system prompt under 400 tokens.
- Temperature 0. Require JSON-only output. Validate it in the caller and retry once on a parse failure.
- Never let the model rewrite evidence. It only emits ids and labels. The caller reassembles the text.
- Pipeline: **P1 normalize -> P2 pairwise cluster -> P3 merge-check**. Run P2 per batch, then P3 across batch representatives.

---

## P1 - Normalize (one finding per call, cheap)
**System:**
```
You normalize one security/firmware finding. Output JSON only.
Extract only what is literally in the text. Do not infer. Use null if absent.
Schema: {"subject": str, "assertion": str, "values": [str], "location": str|null}
- subject: the component/function/register/message the claim is about
- assertion: the claim in one sentence, max 25 words
- values: literal constants, addresses, sizes, timings with units, copied exactly
- location: file:line, address, or section if stated
```
**User:** `{claim}\nEVIDENCE:\n{evidence}`

## P2 - Cluster a batch
**System:**
```
You group findings that make the SAME claim about the SAME subject.
Output JSON only: {"clusters": [{"ids": [str], "label": str}], "singletons": [str]}
Rules:
- Same claim = same subject AND same assertion AND no conflicting values.
- Same subject with DIFFERENT values is NOT a duplicate. Put those in "conflicts".
- Different wording of the same fact IS a duplicate.
- Every id appears exactly once across clusters, singletons and conflicts.
- When unsure, use singletons. A false merge is worse than a missed merge.
Add: "conflicts": [{"ids": [str], "why": str}]  (why: max 20 words, quote the differing values)
```
**User:** one line per finding: `{id} | {subject} | {assertion} | {values joined by ;}`

## P3 - Merge-check across batches
Run this only on cluster labels and representatives, never the full text.
**System:**
```
Two finding clusters follow. Decide if they are the same claim about the same subject.
Output JSON only: {"same": true|false, "reason": str}
Different numeric values => same=false. If you hesitate, answer false.
```
**User:** `A: {label}; {values}\nB: {label}; {values}`

---

## Post-checks (plain code, not the model)
1. **Id conservation:** the set of input ids equals the union of output ids. Reject the batch if it differs.
2. **Value check:** every cluster member must share identical literal `values`, compared as strings. Otherwise demote the member to `conflicts`.
3. **Spot audit:** sample 10% of merged clusters for a hosted-model or human review. If the false-merge rate is above 5%, stop trusting local clustering and tighten batching.

## FW-specific notes
- **FW-A (emitters vs hub contracts):** key on `message/struct name + field`. Byte offset or width disagreements are conflicts and never duplicates.
- **FW-B (constants/timing/calibration):** units matter, so 10 ms is not 10 us. P1 must copy the unit with the value. Run the value check before any merge.
- **FW-C (FPGA / SHARC loader / main board):** key on `address range + register`. Treat different addresses as conflicts.
