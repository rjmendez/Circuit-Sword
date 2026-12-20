# Report templates for finished ARTEX tasks (local-model drafted, human/hosted reviewed)

Draft only. Placeholders use `{{...}}`. The model **fills sections from deduped findings only**. It must not add facts. Every statement must cite finding ids as `[F123]`.

## Shared drafting prompt (qwen3:4b, tool-free, temperature 0)
```
You draft one section of a technical report from the findings provided.
Rules:
- Use ONLY the findings given. Every sentence ends with citation ids like [F12][F15].
- Copy numbers, addresses, units and identifiers exactly. Never round or convert.
- If findings conflict, state both values and cite both. Do not choose one.
- If the findings do not cover something, write "Not covered." and nothing else.
- No speculation, no recommendations unless the section asks for them.
Output markdown for this section only.
```
Per call: one section plus at most 12 findings. Assemble the report in code.

---

## Template A - Per-task summary (all tasks)
```
# Task {{task_id}} - {{task_title}}
Status: {{done|partial|blocked}} | Goals met: {{n}}/{{total}} | Date: {{date}}

## Outcome
{{2-4 sentences, cited}}

## Confirmed findings
| ID | Claim | Evidence | Confidence |
|----|-------|----------|------------|
{{one row per deduped cluster}}

## Conflicts needing a decision
{{list; each with both values and ids, or "None."}}

## Not covered / open goals
{{goals with no supporting finding}}
```

## Template B - FW-A: emitter vs hub contract (13 goals)
```
## Contract: {{message_or_struct}}
| Field | Emitter (file:line) | Hub (file:line) | Match |
|-------|---------------------|-----------------|-------|
| {{name}} | {{offset/width/endianness}} | {{offset/width/endianness}} | yes/NO |

### Mismatches
{{one bullet per NO row: both sides' literal values, cited}}
```
The `Match` column is computed in code by comparing literal strings, **not** by the model.

## Template C - FW-B: constants / timing / calibration (22 goals)
```
## {{subsystem}}
| Constant | Value | Unit | Where defined | Where used | Notes |
|----------|-------|------|---------------|------------|-------|
```
Flag in code: a value that appears with different values or units in different places, and any constant that is defined but never used.

## Template D - FW-C: FPGA / SHARC loader / main board (21 goals)
```
## {{block}}   (e.g. FPGA, SHARC loader, main board)
- Boot / load sequence: {{numbered steps, cited}}
- Register / memory map:
  | Address | Name | Width | R/W | Purpose |
- Interfaces to other blocks: {{cited}}
- Undocumented or ambiguous items: {{cited, or "None."}}
```

## Template E - Executive roll-up (hosted model or human, not local)
Do not draft this one locally. It needs cross-task judgment. Feed it only the Template A outputs.

---

## Pipeline (suggested)
1. Dedupe (see `dedupe-prompts.md`) -> clusters with ids
2. Fill table sections **in code** where the table is mechanical (Templates B, C, D tables)
3. Local model drafts only the prose sections (Outcome, Mismatches, Notes)
4. Code-verify citations: every `[Fnn]` exists, and every number in the prose appears in a cited finding
5. Human or hosted review before anything is treated as final
