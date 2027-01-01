# 1. Origin: needs and hypotheses

The model starts from a question: can a company without processes, run with AI agents, exist? Taken literally, no. A company without goals, constraints, responsibilities and memory cannot be managed, and in many jurisdictions it would not be lawful. What can exist is a company whose processes are not written in advance, but generated as needed from intents and constraints.

```mermaid
flowchart LR
    subgraph P["Prescribed process: steps are written first"]
        direction LR
        S1[Step 1] --> S2[Step 2] --> S3[Step 3] --> S4[Step 4]
    end
    subgraph G["Generated process: outcome and limits are fixed"]
        direction LR
        I[Intent] --> X(["Steps chosen at run time,<br/>within constraints"]) --> E[Evidence]
    end
```

When the AI model changes, the steps of a prescribed process must be rewritten. In a generated process, the intent, the constraints and the evidence requirements stay.

## The starting doubts

- **The perpetual chase.** A company may refine processes that are already outdated by the time AI has transformed them.
- **Determinism versus flexibility.** A process fixes activities, roles and responsibilities. An agent adds most when it chooses its own path.
- **The value of expertise.** If a system can search every manual for a product, what is the person certified on that product for?
- **The point of roles and departments.** They exist because of specific capabilities and responsibilities, and may not be needed in the same form.

Examining them led to three findings. The first doubt holds only if companies keep describing steps. The second is a false dilemma. The third and fourth need correcting: skills and departments change in content, but do not disappear.

## The needs

| Need | Why it exists | Main evidence |
| --- | --- | --- |
| N1. Stability when the AI model changes | The organization must outlast the model it uses | METR estimates that the length of tasks AI can complete with 50% reliability doubles about every 3.6 months (95% CI 2.1 to 4.9) [[1]](references.md#r1) |
| N2. Flexibility without losing control | Letting an agent choose its path must not open ungoverned space | In Project Vend, a mandatory procedure was among the most effective changes, and the agent still needed much human support [[2]](references.md#r2) |
| N3. A demonstrable organization | Companies must be able to show that they are adequately organized | Legal duties, for example in [Italy and the EU](annex-italy-eu.md) |
| N4. Real measurement of effects | Users can misjudge how much AI helps them | In a 2025 METR trial, developers believed AI had made them 20% faster. They were 19% slower [[3]](references.md#r3) |
| N5. Governance of spontaneous use | People adopt AI tools before the company does | MIT NANDA reports widespread personal use alongside stalled official projects [[4]](references.md#r4) |
| N6. Continuity of expertise | People must be able to check agents' work, today and in ten years | A Stanford study finds a 16% relative decline in employment for workers aged 22 to 25 in the most AI-exposed occupations [[5]](references.md#r5) |

The METR trial in N4 covered 16 developers using early-2025 tools. METR's later data suggest that newer tools probably do speed developers up, although selection effects obscure by how much [[6]](references.md#r6). The lasting lesson is to measure, not that AI slows work down.

## The hypotheses

The model rests on seven hypotheses of unequal strength.

| ID | Statement | Support | Status |
| --- | --- | --- | --- |
| H1 | Steps age. Outcomes, constraints and responsibilities remain valid when the AI model changes | Reasoning only | Plausible, not measured |
| H2 | Lasting value lies in complementary investments: context, constraints, metrics, verification skills | Factory electrification [[7]](references.md#r7), productivity J-curve [[8]](references.md#r8) | Supported by historical analogy |
| H3 | Use fixed workflows where the path is predictable, autonomy where it is not | Anthropic's guide to agents [[9]](references.md#r9), Project Vend [[2]](references.md#r2) | Supported by few cases |
| H4 | Responsibility for a decision always rests with a person or legal entity | Civil, criminal and sector law | Legal premise, to be checked in each jurisdiction |
| H5 | Compliance can be shown through evidence produced by the work, not only through procedures written beforehand | No direct proof | Hypothesis, to be tested with auditors |
| H6 | An agent's autonomy can grow by degrees, based on measured reliability | Similar to gradual release in software engineering | Reasonable hypothesis, not validated for business decisions |
| H7 | Expertise shifts from knowing how to execute to knowing how to judge and answer for the result | BCG-Harvard study on errors outside AI's capabilities [[10]](references.md#r10) | Partly supported |

[Evidence and validation](06-evidence.md) explains how each untested hypothesis could be proved wrong.

## What the model inherits

- **Mission command.** This military doctrine sets purpose, expected result and limits, and leaves execution to those in the field. It is the closest precedent.
- **Viable System Model.** Stafford Beer argued that every viable organization needs operations, coordination, control, attention to the outside world and identity [[11]](references.md#r11).
- **Autonomy with strong rules.** The Dutch home-care provider Buurtzorg combines small teams and a clear purpose with a shared information platform and professional rules [[12]](references.md#r12).
- **Two warnings.** Zappos suggests that multiplying formal roles moves bureaucracy instead of removing it [[13]](references.md#r13). Organizations run entirely by software contracts show how fragile it is to encode everything in advance.

---

Next: [2. The model](02-model.md)
