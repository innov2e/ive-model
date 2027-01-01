<p align="center">
  <img src="assets/logo/ive-logo-dark.svg" alt="I.V.E." width="488">
</p>

<p align="center"><strong>Intents · Verifiable constraints · Evidence</strong></p>

The I.V.E. model describes a company in which work is not prescribed as a fixed sequence of steps. Work is expressed as **intents** to achieve, within **verifiable constraints**, leaving **evidence** that makes every decision reconstructable and attributable to a person.

People and AI agents choose the steps as the work happens. An AI agent is a program, based on a language model, that chooses its own actions to reach an assigned goal.

> [!IMPORTANT]
> **Status: original proposal, not yet validated in the field.** No company has adopted the model so far. [Evidence and validation](docs/evidence.md) separates what is supported from what is still a hypothesis.

## Why it exists

AI capabilities change faster than companies can adopt them. A process described step by step ages with the AI model it was designed around. The model assumes that expected outcomes, constraints and responsibilities age far more slowly, so it fixes those and leaves the steps open.

It does not argue for a company without processes. Processes still exist, but they are **generated** for each case and remain readable afterwards in the evidence trail. Accounting, payments and other work that must be repeatable stays on fixed workflows by choice.

## The model at a glance

```mermaid
flowchart TD
    I["1 · Purpose and intents"] -->|direct| X
    V["2 · Operating constitution"] -->|bounds| X
    C["3 · Shared context"] -->|informs| X
    X(["Execution: the generated process<br/>4 · Agent registry<br/>5 · Decision rights"])
    X -->|every action leaves a record| E["6 · Evidence trail"]
    E -->|demonstrates| A["Auditors, customers, authorities"]
    E -->|feeds| L["7 · Learning"]
    L -.->|updates intents, rules, context and autonomy| I
```

The model has seven elements. Each name links to its description, each artifact to a template.

| Element | Question it answers | Artifact |
| --- | --- | --- |
| [1. Purpose and intents](docs/model.md#1-purpose-and-intents) | What must be true at the end? | [Intent card](templates/intent-card.md) |
| [2. Operating constitution](docs/model.md#2-operating-constitution) | Within what limits may we act? | [Constitution](templates/constitution.md) |
| [3. Shared context](docs/model.md#3-shared-context) | What must we know to act well? | [Context catalogue](templates/context-catalogue.md) |
| [4. Agent registry](docs/model.md#4-agent-registry) | Who acts, and with what permissions? | [Agent record](templates/agent-registry.md) |
| [5. Decision rights](docs/model.md#5-decision-rights) | Who decides, and with how much autonomy? | [Autonomy matrix](templates/autonomy-matrix.md) |
| [6. Evidence trail](docs/model.md#6-evidence-trail) | How do we show what happened? | [Tamper-proof evidence records](templates/evidence-record.md) |
| [7. Learning](docs/model.md#7-learning) | What must change, and on what data? | [Periodic review record](templates/review-record.md) |

## Where to start

| If you want to | Read |
| --- | --- |
| Understand the reasoning behind the model | [Origin](docs/origin.md) |
| Learn the elements, roles and rules | [The model](docs/model.md) |
| Know what to measure | [Metrics](docs/metrics.md) |
| Apply it to one area of your company | [Adoption](docs/adoption.md), then the [templates](templates/) |
| Challenge it | [Limits and objections](docs/limits.md) |
| Check what it rests on | [Evidence and validation](docs/evidence.md) and [References](docs/references.md) |
| Place it in the Italian and EU legal context | [Annex: Italy and the EU](docs/annex-italy-eu.md) |

The examples use **Alfa Servizi**, an invented company. Its names, thresholds and results are illustrative.

## Feedback

Criticism, counter-evidence and field reports are welcome: open an [issue](https://github.com/innov2e/ive-model/issues). Reports of failed trials are as useful as successful ones. Changes are listed in the [changelog](CHANGELOG.md).

## Licenses and attribution

This repository uses two Creative Commons licenses: one for the content, one for the logos.

| | Applies to | In short |
| --- | --- | --- |
| <a href="https://creativecommons.org/licenses/by/4.0/"><img src="assets/licenses/cc-by.png" alt="CC BY 4.0" width="120"></a> | Documentation and templates: everything except `assets/` | You may share **and adapt** it, including commercially, with credit. [Full text](LICENSE) |
| <a href="https://creativecommons.org/licenses/by-nd/4.0/"><img src="assets/licenses/cc-by-nd.png" alt="CC BY-ND 4.0" width="120"></a> | I.V.E. logos in [`assets/logo/`](assets/logo/) | You may share them, including commercially, with credit, but **not share modified versions**. [Full text](assets/logo/LICENSE) |

Both licenses ask you to credit the author and link to the license. CC BY also asks you to say whether you made changes. Neither lets you suggest that the author endorses you, and neither grants trademark rights.

If you adapt the documentation, you may keep the I.V.E. logo only if you leave it unmodified and do not present your version as the official one.

Suggested credits:

- *"The I.V.E. model" by Vittorio Della Rossa, https://github.com/innov2e/ive-model, CC BY 4.0.*
- *I.V.E. logo by Vittorio Della Rossa, https://github.com/innov2e/ive-model, CC BY-ND 4.0.*

The Creative Commons license buttons in `assets/licenses/` are trademarks of Creative Commons and are not covered by these licenses.

The original Italian name is *Impresa a Intenti, Vincoli ed Evidenze*.
