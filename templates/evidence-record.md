# Evidence record: [domain]

Use this template to define what the evidence trail stores. In operation, software should write the records as the work happens, not people afterwards.

## Fields

| Field | Content | Required |
| --- | --- | --- |
| Record ID | Unique and never reused | Yes |
| Date and time | When the action took place, with time zone | Yes |
| Intent | The intent card the action serves | Yes |
| Action | What was done, and on which case | Yes |
| Performed by | Agent ID and version, or person | Yes |
| AI model | Provider, model and version | If an agent acted |
| Autonomy level | Level in force for this decision (A1 to A4) | If an agent acted |
| Rules applied | Rule IDs and their versions | Yes |
| Sources consulted | Source IDs | Yes |
| Human approval | Who approved or rejected, and when | If the level or a rule requires it |
| Outcome | Result, including errors and exceptions | Yes |
| Corrects record | ID of the earlier record, if this one corrects it | If applicable |

## Blank record

```yaml
record_id:
timestamp:
intent:
action:
performed_by:
ai_model:
autonomy_level:
rules_applied: []
sources: []
approval:
  decision:      # approved, rejected or not required
  by:
  at:
outcome:
corrects_record:
```

## Storage

| Question | Answer |
| --- | --- |
| Where are the records stored? | |
| What prevents changes after writing? | |
| Who can read them? | |
| How long are they kept, and why? | |
| Who can query them, and with what tool? | |

## Check before use

- [ ] A record cannot be changed or deleted by the person or agent it describes. Corrections are new records.
- [ ] A person can reconstruct a randomly chosen decision in minutes.
- [ ] Records contain references to personal data, not copies, wherever possible.
- [ ] People know what is recorded about their own actions. Check employment and privacy law first.
- [ ] No agent works above A1 until the trail is active.
