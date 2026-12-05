# AgentAgriculture

AgentAgriculture is a developer preview of portable AI agent skills for Canadian agriculture. Use it to organize observations, check supplied figures, reconcile selected records, and prepare a handoff that a person can review. The source includes **17 skills, seven workflows, and examples in English and French**.

## Start here

1. **Choose the result you need.** Use the table below to find the workflow that produces it.
2. **Open the composition guide.** Follow its skill order and bring only the context and evidence needed for that job.
3. **Try an invented example.** The crop walkthrough shows how to run a helper and inspect a draft with gaps before using the instructions in your own agent workflow. [Getting started](https://github.com/jeremylongworth-source/AgentAgriculture/wiki/Getting-Started)

If you are evaluating the project as a developer, start with the [skill catalog](https://github.com/jeremylongworth-source/AgentAgriculture/wiki/Skill-Catalog) and [validation commands](https://github.com/jeremylongworth-source/AgentAgriculture/wiki/Validation-and-Testing). The verified setup uses manual source loading on Windows x64 with CPython 3.14.3.

## Choose a workflow

| What you have | What you can prepare | Guide |
| --- | --- | --- |
| Purchase and receiving records for one enterprise and period | A reconciliation, exceptions for review, and a local adviser copy | [Records to Review](https://github.com/jeremylongworth-source/AgentAgriculture/wiki/Records-to-Review) |
| Supplied weather and resource evidence | Conditional work options with assumptions and gaps | [Season and work planning](https://github.com/jeremylongworth-source/AgentAgriculture/blob/main/skillsets/season-work-planning/README.md) |
| Crop observations and corrections | An organized observation review and questions for an adviser | [Crop observation review](https://github.com/jeremylongworth-source/AgentAgriculture/blob/main/skillsets/crop-production-review/README.md) |
| Animal or group events and feed-stock records | A review of events, supplied stock figures, and unresolved items | [Livestock and feed records](https://github.com/jeremylongworth-source/AgentAgriculture/blob/main/skillsets/livestock-record-review/README.md) |
| A supplied procedure and shift context | Task cards and a shift handover | [Resource and team coordination](https://github.com/jeremylongworth-source/AgentAgriculture/blob/main/skillsets/resource-team-coordination/README.md) |
| Weights, lot movements, and declared deliveries | Net mass checks, lot trace, and delivery review | [Harvest, storage, and delivery](https://github.com/jeremylongworth-source/AgentAgriculture/blob/main/skillsets/harvest-storage-delivery/README.md) |
| Supplied cost and cash assumptions | A comparison of business scenarios and missing assumptions | [Business scenario review](https://github.com/jeremylongworth-source/AgentAgriculture/blob/main/skillsets/business-stewardship-review/README.md) |

[Full workflow guide](https://github.com/jeremylongworth-source/AgentAgriculture/wiki/Workflow-Guide) · [Individual skills](https://github.com/jeremylongworth-source/AgentAgriculture/wiki/Skill-Catalog)

## How the pieces fit together

A **skill** gives an agent instructions for one task. A **composition** puts skills in order and identifies the evidence and handoff required. The **router** selects a composition from structured context or flags a missing detail. **Deterministic helpers** check inputs and calculate results. The reviewer decides what to do with the result and its unresolved items. [Architecture](https://github.com/jeremylongworth-source/AgentAgriculture/wiki/Architecture) · [Routing and states](https://github.com/jeremylongworth-source/AgentAgriculture/wiki/Routing-and-States)

## Preview scope

The record CLI can process selected local records. The other executable helpers use invented inputs. Keep original evidence and corrections separate, and carry missing information into the handoff. Field effectiveness, professional or regulatory decisions, and live integrations require separate evidence. Use invented examples when filing a public issue. [Scope and support](https://github.com/jeremylongworth-source/AgentAgriculture/wiki/Scope-and-Support)

## Try a bilingual reconciliation

[Open the walkthrough](https://github.com/jeremylongworth-source/AgentAgriculture/wiki/Getting-Started#try-a-bilingual-reconciliation).

## Support AgentAgriculture

Help fund bilingual examples, stronger checks for incomplete records, and clearer evidence summaries that Canadian farm teams and advisers can review. [Sponsor AgentAgriculture development](https://github.com/sponsors/jeremylongworth-source) through GitHub Sponsors.

## Explore or contribute

- **Reproduce the checks** for catalog structure, routing scenarios, and synthetic workflows. [Validation and testing](https://github.com/jeremylongworth-source/AgentAgriculture/wiki/Validation-and-Testing)
- **Improve a skill or report a reproducible problem** with an invented example. [Contributing](https://github.com/jeremylongworth-source/AgentAgriculture/wiki/Contributing)
- **See what is available and what is still open.** [Release and roadmap](https://github.com/jeremylongworth-source/AgentAgriculture/wiki/Release-and-Roadmap)

[Source repository](https://github.com/jeremylongworth-source/AgentAgriculture)
