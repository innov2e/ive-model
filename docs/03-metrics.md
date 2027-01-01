# 3. Metrics

Each element has its own metrics, and seven global metrics assess the model as a whole. All are proposals: none has validated reference values yet. Each domain owner sets thresholds after an initial measurement period.

## Metrics by element

| Element | Metric | What it signals |
| --- | --- | --- |
| 1. Purpose and intents | Outcome achievement rate | How many intents close within their acceptance measure |
| | Intent coverage | Share of the domain's work described by an intent card |
| | Intent lifespan | Time between two substantial revisions of the same card |
| 2. Operating constitution | Share of software-verifiable rules | How much of the constitution is checked automatically |
| | Violations blocked and violations missed | Whether controls work. Missed ones are discovered afterwards |
| | Adoption time | Days from a legal or contractual change to the updated rule |
| 3. Shared context | Share of sources with an owner | Whether the context is governed |
| | Source age | How many sources are past their review date |
| | Context errors | Share of errors caused by missing or wrong information |
| 4. Agent registry | Share of registered agents | Must be 100%. Any gap is ungoverned use |
| | Agents with a valid evaluation | How many agents were tested within the required period |
| | Excess permissions | Permissions granted but never used in the period |
| 5. Decision rights | Human intervention rate | Share of decisions where a person changes the agent's proposal |
| | Escalation rate | Share of cases sent to the exception handler |
| | Unexamined approvals | Approvals given in seconds on non-trivial decisions: a sign of nominal supervision |
| 6. Evidence trail | Trail completeness | Share of actions with all required fields |
| | Reconstruction time | Minutes a person needs to reconstruct a randomly chosen decision |
| | Verification findings | Findings by internal and external auditors on the trail |
| 7. Learning | Correction time | Days from discovering a problem to the change that fixes it |
| | Exception recurrence | Share of exceptions already seen in earlier periods |
| | Data-backed changes | Share of changes accompanied by the data that justify them |

## Global metrics

| Metric | Definition | Why it matters |
| --- | --- | --- |
| Cost per outcome | Total cost of a closed intent: AI usage, human verification, error correction | Avoids counting only the savings in execution |
| Cycle time | Time from opening to closing an intent | Allows direct comparison with the earlier situation |
| Escaped errors | Errors discovered after the intent was closed | Measures actual quality, not declared quality |
| Human-agent ratio | People and agents active in each domain | Indicates the supervision load. Adapted from Microsoft's Work Trend Index [[14]](references.md#r14) |
| Obsolescence rate | How often intents and constraints must be revised because of a new AI model | Measures the perpetual chase. If it rises, the model is not keeping its promise |
| Perception gap | Difference between the benefit users report and the benefit measured | It was 39 percentage points in METR's 2025 trial [[3]](references.md#r3) |
| Model replacement cost | Working days needed to move a domain to another AI model or provider | Tests whether the AI model is really replaceable |

## Reading the metrics

- **Take the baseline first.** Without values from before the agents arrived, no comparison is possible.
- **Read metrics in pairs.** Shorter cycle time with more escaped errors is not an improvement.
- **Near-zero human intervention is not always good news.** It may mean reliable agents, or people approving without looking. The unexamined approvals metric helps tell them apart.
- **Mind the people in the data.** Several metrics also describe how individuals work. Check employment and privacy law before collecting them.

---

Previous: [2. The model](02-model.md) · Next: [4. Adoption](04-adoption.md)
