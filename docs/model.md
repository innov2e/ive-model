# The model

- [Purpose](#purpose)
- [Principles](#principles)
- [The seven elements](#the-seven-elements)
- [Human roles](#human-roles)
- [Elements in detail](#elements-in-detail)
  - [1. Purpose and intents](#1-purpose-and-intents)
  - [2. Operating constitution](#2-operating-constitution)
  - [3. Shared context](#3-shared-context)
  - [4. Agent registry](#4-agent-registry)
  - [5. Decision rights](#5-decision-rights)
  - [6. Evidence trail](#6-evidence-trail)
  - [7. Learning](#7-learning)
- [Relationships](#relationships)
- [Coherence rules](#coherence-rules)
- [Tensions](#tensions)

## Purpose

The model gives a company a structure that stays valid when the AI model changes. It lets the company entrust work to agents without losing control, responsibility or the ability to show what was done.

**Definition.** An I.V.E. company expresses work as intents with measurable outcomes. People and AI agents carry it out within automatically verifiable constraints. An evidence trail makes every decision reconstructable and attributable to a responsible person.

The model applies to a **domain**: an area of work with a recognizable outcome and an owner, such as the path from supplier invoice to payment. A company can run I.V.E. domains and traditional ones side by side.

It helps a company to:

1. **Design:** separate what is decided once (outcomes, constraints, responsibilities) from what can be left to execution.
2. **Govern:** decide who may do what, with which autonomy and permissions.
3. **Measure:** judge work by outcomes, not by users' impressions.
4. **Demonstrate:** show directors, auditors, customers and authorities how a decision was made.

The model is **not**:

- a technology architecture; it prescribes no products, AI models or vendors;
- a way to eliminate fixed workflows; it keeps them where repeatability matters;
- a promise of headcount reduction;
- a certifiable standard; it sits alongside ISO/IEC 27001 and ISO/IEC 42001.

## Principles

1. **Outcomes before steps.** Define what must be true at the end, not how to get there.
2. **Verifiable constraints.** A rule that software cannot check is an aspiration. Where a rule needs judgment, the constraint is a mandatory human approval.
3. **Determinism by choice.** What must be repeatable stays, explicitly, on a fixed workflow.
4. **Human responsibility, always.** Every intent, agent and constraint has a named owner.
5. **Evidence as a by-product.** Proof comes from the work, not from documents written afterwards.
6. **Least privilege.** Each agent has only the access it needs, for as long as it needs it.
7. **Replaceable AI model.** No element depends on the features of a specific model.
8. **Measured learning.** Change what the data show, not what users perceive.

## The seven elements

| No. | Element | Group | Question | Artifact |
| --- | --- | --- | --- | --- |
| 1 | Purpose and intents | Core (I) | What must be true at the end? | Intent card |
| 2 | Operating constitution | Core (V) | Within what limits may we act? | Versioned rules and fixed rails |
| 3 | Shared context | Enabling | What must we know to act well? | Context catalogue |
| 4 | Agent registry | Enabling | Who acts, and with what permissions? | Agent record |
| 5 | Decision rights | Enabling | Who decides, and with how much autonomy? | Autonomy matrix |
| 6 | Evidence trail | Core (E) | How do we show what happened? | Tamper-proof evidence records |
| 7 | Learning | Cycle | What must change, and on what data? | Periodic review record |

The **core** gives the model its name; without any one of its three elements, the model does not exist. The **enabling** elements make execution possible. The **cycle** keeps the others aligned over time.

## Human roles

Roles are not an eighth element. They are the people who answer for the elements. In a small company one person may hold several, with one exception: the independent verifier cannot be the person being verified.

| Role | Answers for | Element |
| --- | --- | --- |
| Intent owner | The outcome of a set of intents | 1 |
| Constitution steward | Translating laws, contracts and policies into verifiable rules | 2 |
| Context curator | Quality, permissions and currency of sources | 3 |
| Agent owner | Behaviour, evaluation and permissions of one or more agents | 4 |
| Exception handler | Cases that agents flag or cannot resolve | 5 |
| Independent verifier | Second-line control of evidence and rules | 6 and 7 |

## Elements in detail

The examples follow **Alfa Servizi**, an invented services company of 60 people. The domain runs from supplier invoice to payment.

### 1. Purpose and intents

The purpose says why the domain exists. An intent turns it into a verifiable outcome without saying how to achieve it.

**An intent card contains:** expected outcome, acceptance measure, scope, cost budget, risk budget (how much error is tolerated), deadline or review date, owner. Use the [template](../templates/intent-card.md).

| Field | Example |
| --- | --- |
| Expected outcome | Every valid supplier invoice is recorded and paid by its due date. No amount is paid that is not owed |
| Acceptance measure | Share of invoices paid on time; number of duplicate or undue payments |
| Scope | Invoices from Italian and EU suppliers. Employee expense claims are excluded |
| Cost budget | Maximum cost per invoice, set by the owner |
| Risk budget | Zero undue payments; late payments tolerated only below a set threshold |
| Review date | Set by the owner |
| Owner | Head of administration |

**Common mistake:** hiding a procedure inside an intent ("the agent downloads the invoice, then checks the order, then..."). A well-written intent stays valid even if the way of working changes completely.

### 2. Operating constitution

The constitution is the set of rules that no execution may break, written so that software can check them. This approach is known as *policy as code*. Use the [template](../templates/constitution.md).

- **Prohibitions:** actions that are never allowed.
- **Thresholds:** limits beyond which a person must approve.
- **Obligations:** things that must always happen.
- **Fixed rails:** workflows with predefined steps, mandatory by choice. Agents may prepare and check, but the path does not change.

Every rule states its source, owner and version.

| Type | Example rule | Source |
| --- | --- | --- |
| Prohibition | No payment to a bank account that is not in the supplier master data | Anti-fraud policy |
| Threshold | Payments above a set amount need a person's approval | Spending authority |
| Obligation | Whoever prepares a payment cannot authorize it, whether person or agent | Internal control |
| Obligation | Personal data stay in authorized systems | Data protection law |
| Fixed rail | Accounting entries and bank transfers go through the accounting system | Accounting and tax rules |

**Known limit:** terms such as "adequate" or "proportionate" require judgment. In those cases the constitution requires human approval instead of an automatic decision.

### 3. Shared context

Shared context is what people and agents need to know: documents, operational data, past decisions, historical exceptions, and knowledge that today exists only in people's heads.

**Each source states:** owner, reliability level, date of last update, who may read it. Use the [template](../templates/context-catalogue.md).

Reliability has three levels:

- **High:** the source can be used as is.
- **Medium:** check it before an important decision.
- **Low:** use it only as a hint, never as the sole basis for a decision.

**Example:** "Supplier X issues one cumulative invoice at month end. Do not flag missing interim invoices as an anomaly." Owner: head of administration.

**Common mistake:** cleaning all company data before starting. The sources used in the domain only need an owner and a declared reliability level.

### 4. Agent registry

The registry lists every agent in operation. An unregistered agent may not operate. Use the [template](../templates/agent-registry.md).

**An agent record contains:** identity, human owner, declared capabilities, permissions, limits, AI model and version, evaluation status, review date.

| Field | Example |
| --- | --- |
| Name | Invoice matching agent |
| Owner | Head of administration |
| Capabilities | Reads the invoice, compares it with the order and delivery note, proposes the accounting entry |
| Permissions | Reads the accounting system and uploaded invoices. Cannot write to payments |
| Limits | Monthly usage cost cap; no direct contact with suppliers |
| Evaluation | Tested on a sample of closed invoices; next review scheduled |

**Security rule:** an agent that reads untrusted content, such as incoming email, has no access to confidential data and no channel to the outside. This limits *prompt injection*, meaning malicious instructions hidden in what the agent reads. Where a domain needs both, split the work: one isolated agent extracts data from incoming documents, and another works only on the extracted, checked data.

### 5. Decision rights

Decision rights set, for each type of decision, who decides and with how much autonomy. Use the [autonomy matrix template](../templates/autonomy-matrix.md).

| Level | Name | What the agent does |
| --- | --- | --- |
| A1 | Proposes | Prepares the decision. A person decides and executes |
| A2 | Executes after approval | Executes only after a person's explicit consent |
| A3 | Executes and notifies | Executes and informs. A person can reverse it |
| A4 | Executes within thresholds | Executes without notice within the constitution's limits. Outside them, it drops to a lower level |

An agent moves up one level at a time, one type of decision at a time, and only on evidence of reliability in the trail. After a serious error it drops immediately.

| Decision | Example level |
| --- | --- |
| Match invoice, order and delivery note | A4 |
| Propose the accounting entry | A2 |
| Report an anomaly to the exception handler | A3 |
| Release a payment below the threshold | A2 |
| Release a payment above the threshold | A1 |
| Change a supplier's bank details | People only |

These are target levels. At the start, every decision is at A1. The matrix covers all agents in the domain, so a decision at A2 needs an agent whose own permissions allow it: the matching agent above cannot release payments.

### 6. Evidence trail

The evidence trail is the record of what was done. It cannot be changed once written: a correction is always a new record that refers to the one it corrects. It serves to reconstruct a decision, attribute it and demonstrate compliance.

**A record contains:** intent served, action taken, who acted (agent or person), autonomy level in force if an agent acted, rules applied and their version, sources consulted, AI model version, human approval where required, outcome. Use the [template](../templates/evidence-record.md).

```yaml
intent: supplier invoice to payment
action: proposed accounting entry for invoice 118, supplier X
performed_by: invoice matching agent, version 3
ai_model: <provider, model, version>
autonomy_level: A2
rules_applied:
  - payment threshold, version 2
  - separation of duties, version 1
sources: [order, delivery note, supplier master data]
approved_by: head of administration
outcome: recorded
```

**Common mistake:** logging everything without being able to query it. The trail is useful if a person can reconstruct a decision in minutes.

### 7. Learning

Learning is the periodic review that uses the trail to correct the other elements. Work improves by changing intents, rules, context and autonomy levels, not by rewriting steps.

**A review contains:** a fixed schedule, the period's exceptions and errors, decisions to change something with the data that justify each one, and a check of the effect at the next review. Use the [template](../templates/review-record.md).

**Example:** in one month, twelve invoices from the same supplier reach the exception handler because the order number is in an unusual field. The review adds a note to the context. The next review checks that those exceptions have stopped.

## Relationships

Intents, constraints and context govern execution. Execution produces evidence. Evidence feeds the review, which updates everything else.

Execution is not an element. It is the space in which people and agents build the process, between what they want to achieve and what they may not do.

| From | To | Relationship |
| --- | --- | --- |
| Purpose and intents | Execution | Assign the work, the acceptance measure, and the cost and risk budgets |
| Operating constitution | Execution | Bounds it. Rules are checked before and during each action |
| Operating constitution | Decision rights | Thresholds cap the autonomy levels |
| Shared context | Execution | Provides information, within the permissions of whoever acts |
| Agent registry | Decision rights | An agent's permissions must match its level in the matrix |
| Execution | Evidence trail | Every action produces a record |
| Evidence trail | Learning | It is the only accepted basis for reviews |
| Evidence trail | Auditors, customers, authorities | Shows how a decision was made |
| Learning | Intents, constitution, context, decision rights | Proposes changes, each with the data that justify it |

## Coherence rules

These conditions must always hold. If one fails, the domain is no longer an I.V.E. domain.

1. No action without an intent it refers to.
2. No intent, rule, source or agent without a human owner.
3. No active agent outside the registry.
4. No autonomy above A1 without an active evidence trail.
5. An agent's permissions never exceed its granted autonomy level.
6. Every change to intents and constitution is itself recorded, with version and author.
7. The verifier is never the one being verified. An agent built on the same AI model as the agent it checks does not count as independent control.
8. If an intent and a rule conflict, the rule prevails.

Rule 7 comes from Project Vend, where the supervising agent ran on the same model as the agent it managed and shared many of its blind spots [[2]](references.md#r2).

## Tensions

- **Intents and constitution.** An ambitious intent pushes against the constraints. A recurring conflict is a signal for the review: either the intent is unrealistic or the rule is outdated.
- **Autonomy and evidence.** More autonomy requires a richer trail, which has a cost. Below a certain volume of work, the cost may exceed the benefit.
- **Context and least privilege.** More context improves decisions and widens data exposure. The context curator and the constitution steward must decide together.

---

Previous: [Origin](origin.md) · Next: [Metrics](metrics.md)
