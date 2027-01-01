# 4. Adoption

Introduce the model in a single domain, with agents that can only propose at first. Extend it when the measurements justify doing so.

> [!NOTE]
> This path is a working hypothesis. It has not yet been tried in a real company.

## Choosing the pilot domain

A good first domain has five characteristics:

- its outcome is recognizable and already measured, at least in part;
- its data are digital;
- errors surface early and can be corrected;
- an experienced person is willing to act as intent owner;
- the work includes both repetitive parts and exceptions, so that fixed rails and autonomy are tested together.

Avoid recruitment, credit decisions and other uses that the EU AI Act classifies as high-risk.

## The seven steps

1. **Census.** Find out where AI is already used, including unofficially, and with what data.
2. **Rules of use and training.** Set the authorized tools and train people.
3. **Baseline.** In the chosen domain, measure cycle time, cost and errors with the current way of working.
4. **Build the elements,** in this order: intent cards, operating constitution, context catalogue, agent registry, autonomy matrix, evidence trail. An agent configured before intents and constraints exist tends to reproduce the old process.
5. **Shadow operation.** Agents work at A1: they propose and people decide. Compare the proposals with the decisions made.
6. **Raise autonomy.** Decision by decision, raise the level when the trail shows stable reliability. Hold the first learning review here.
7. **Extend.** Move to a second domain, reusing constitution, context and trail. Departments begin to redefine themselves as owners of outcomes and constraints.

## Maturity levels

| Level | State of the company | Condition for moving up |
| --- | --- | --- |
| 0. Spontaneous use | People use AI tools on their own | Census of uses and risks |
| 1. Governed use | Rules of use, training, authorized tools | List of use cases, each with an owner |
| 2. Measured assistance | Assistants on existing workflows, measured before and after | Benefits measured, not just perceived |
| 3. Workflows with agents | One domain with predefined paths and an evidence trail | Stable error rates, internal check passed |
| 4. Intent-based domain | All seven elements active in one domain | Versioned constitution, independent verifier in place |
| 5. Network of domains | Several coordinated intent-based domains | None: this is the last level. Reaching it may require organizational and contractual changes agreed with workers' representatives |

Steps 1 to 3 lead to level 2, steps 4 and 5 to level 3, step 6 to level 4, and step 7 towards level 5.

For a small or medium-sized company, level 3 in one domain within 6 to 12 months is an estimate, not a finding. Level 5 is a frontier goal with no known case.

## From current roles to model roles

| Current role | Role in the model | What changes |
| --- | --- | --- |
| Department or process manager | Intent owner | Answers for the outcome, not for executing the steps |
| Legal, compliance, security officer | Constitution steward | Writes verifiable rules, not only opinions and policies |
| IT or data manager | Context curator, agent owner | Governs sources, permissions and evaluations |
| Experienced staff | Exception handlers | Work on the hard cases. This is also where less experienced people can learn |
| Internal audit, supervisory body | Independent verifier | Checks evidence and rules, not procedure documents |

## Worked example: Alfa Servizi

Alfa Servizi is invented. The example shows how the path could unfold, not results obtained.

- **Census.** Three people in administration already use a personal AI assistant to read invoices. Nobody had declared it.
- **Baseline.** The company measures average time from receipt to payment, share of late payments, and duplicate payments in the last year.
- **Build.** One intent card, five constitution rules, three context sources, one agent in the registry.
- **Shadow operation.** For two months the agent proposes matches and accounting entries. The head of administration compares each one with their own decision.
- **Raising autonomy.** Document matching rises step by step to A4. Releasing payments still requires a person. Changing bank details stays reserved for people.
- **Review.** The first review adds two notes to the context and one rule to the constitution. Comparison with the baseline decides whether to continue.

```mermaid
flowchart LR
    A[Invoice received] --> B["Matching<br/>agent, A4"]
    B --> C["Accounting entry<br/>agent proposes,<br/>person approves"]
    C --> D["Payment<br/>A2 below threshold,<br/>A1 above"]
    D --> E["Closing<br/>outcome measured"]
    B -->|no match| X[Exception handler]
    X --> C
    B & C & D & X -.-> T[(Evidence trail)]
    T -.-> L[Learning review]
```

These phases are not an imposed procedure. They are the path execution follows in the most common case. Only the accounting rail, the payment rules and the duty to leave evidence are fixed.

---

Previous: [3. Metrics](03-metrics.md) · Next: [5. Limits and objections](05-limits.md)
