# Local LLM Lab Showcase

*Oleksandra Ponomarenko · ARIG Lab*

Can I correct one behavior without changing how the assistant responds to unrelated requests?

I started this lab to build a language model system that adapts to how I think, speak and work. By 24 December 2026, the lab had moved from a research plan to a working cloud prototype and a series of controlled pilots. Local deployment and adaptation to my own work remain open questions.

## Research dashboard

[Read the December snapshot](evidence/2026-12-24-lab-progress.md) · [Competencies and evidence](competencies/README.md) · [Roadmap v2](roadmap/README.md)

| Research question | Scale | Selected finding |
|---|---|---|
| [Can a correction stay in scope?](evidence/2026-12-24-lab-progress.md#a-correction-that-stays-in-scope) | 16 prompts | All 6 factual replies gained a source label. All 10 unrelated replies stayed byte-for-byte identical with the scoped rule. |
| [When does memory help?](evidence/2026-12-24-lab-progress.md#what-did-memory-add) | 10 synthetic profile questions | Correct answers rose from 0 to 9 with either retrieval method. |
| [Does the metric change the picture?](evidence/2026-12-24-lab-progress.md#how-much-of-a-jump-depends-on-the-metric) | 4 models × 200 shared problems | Two models tied on exact sums on the hardest set, yet differed by 5.4 percentage points in digit accuracy. |
| [Is the adapter ready?](evidence/2026-12-24-lab-progress.md#did-the-adapter-earn-a-deployment-recommendation) | 2 runs · 16 held-out cases per run | No condition passed more than 4 of 16 cases. The pilot gave insufficient grounds for deployment. |

## Research timeline

- [20 November 2026](evidence/2026-11-20-lab-progress.md) · First progress snapshot
- [2 December 2026](evidence/2026-12-02-lab-progress.md) · Requirements, safety studies and a branching roadmap
- [24 December 2026](evidence/2026-12-24-lab-progress.md) · Prototype, evaluation results and [a change in how I define warranted agreement](evidence/2026-12-24-lab-progress.md#what-i-changed-about-agreement)

## Why a local language model?

I want to spend less time translating my intentions into prompts. The same words can mean different things depending on what came before, which tasks depend on each other and what I have already corrected. Can useful feedback carry over when I switch models?

A local core would let me control what the system remembers and shares, inspect changes after an update and roll them back where possible. The [update and regression case](cases/case-003.md) explains why that matters to me.

## Workstreams

The build tree shows how the lab's research, requirements, capabilities and evaluation fit together. The [full roadmap](roadmap/README.md) includes the hardware branches, timeline and conditions for moving between phases. The [safety and memory diagrams](roadmap/safety-and-memory.md) trace the permission and recovery decisions the lab plans to test.

```mermaid
mindmap
  root((Local LLM Lab))
    Management
      Journal and decisions
      Quality checks
      Glossary
      Showcase and licences
      Funding
    Requirements
      Goals
      Observability
      People and access
      Emergency access
    Safety
      Studies and reconciliation
      Evidence gaps
      Home action tiers
    Behaviour
      Model framework
      Intent recognition
      Affect and conversational context
    Learning
      Feedback and routes
      Curriculum
      Cases for learning
    Platform
      Hardware levels 0 to 3
      Runtime and models
      Deployment journal
    Capabilities
      Text and research
      Languages and dictation
      Code
      Voice
      Home and household
    Evaluation
      Stage examinations
      General-purpose vs adapted
      Regression set
```

I defined four research streams for the plan:

| Stream | Question |
|---|---|
| Safety framework | How should the system protect the owner and constrain what the model can do across roles and devices? |
| Reasoning and behaviour | How can the system keep plausible interpretations open and respond proportionately to a correction? |
| Learning architecture | Which feedback should carry forward, and through what mechanism? |
| Case-based learning materials | How can examples teach reasoning about a situation and support staged evaluation? |

The [roadmap](roadmap/README.md) shows how the work branches with available resources and what must be in place before a capability can be added. [How we rebuilt the roadmap](cases/case-001.md) explains why the tree changed.

## How the lab works

I set the research questions and acceptance criteria, direct the work and review the evidence. I use agents from different model families to assist with research and cross-review. I make the final decisions.

When work falls short, the lab records what happened, investigates contributing causes and checks what changed after a correction. In one case this produced [a branching roadmap with explicit assumptions and dependencies](cases/case-001.md). In another it led to [two independent safety studies and a recorded correction to a research claim](cases/case-002.md).

- [Methodology and quality checks](methodology/README.md)
- [How the task journal works](journal/README.md)
- [Cases](cases/README.md)
- [Evaluation evidence and planned checks](evidence/README.md)
- [Reusable templates](templates/README.md)

## Behind the research

The public showcase presents selected findings from a private research environment. I maintain the underlying research materials separately.

| Research assets | Availability |
|---|---|
| Experimental scripts and evaluation pipelines | Private |
| Full research protocols and experimental designs | Private |
| Synthetic datasets and held-out evaluation sets | Private |
| Evaluation rubrics and scoring records | Private |
| Versioned configurations and experiment logs | Private |
| Selected findings and visualizations | Public |
| Research milestones and documented limitations | Public |

## Research collaboration

I welcome research collaborations and fellowship opportunities in AI evaluation, memory systems, model behavior, and human–AI interaction. Additional technical materials may be shared within an agreed research collaboration, subject to confidentiality and data protection requirements.

## Licence and contact

Original prose and templates: [CC BY-NC 4.0](LICENSING.md), with a request not to use the content for AI training. For commercial use, other permissions or to get in touch, [open an issue](https://github.com/oleksandraponomarenko/ARIG-Lab-showcase/issues).
