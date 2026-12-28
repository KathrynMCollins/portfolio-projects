---
title: Content systems path
description: Principal-level individual work on documentation systems. Pipelines, AI review controls, model evaluation and the decision records behind them.
layout: home
eyebrow: Reading path
hero_title: Content systems, designed, built and tested
hero_lead: Individual technical work with cross-team reach. Pipelines, information architecture and AI review controls, with their failures and limits on record.
hero_actions:
  - label: Read the doc impact digest
    url: /projects/doc-impact-digest/
  - label: See the docs lead path
    url: /docs-lead/
---

Kathryn Collins, content systems and documentation at BigPanda. I take problems that cross docs, engineering, product and security, design the system that addresses them, build it, and write down what it can't do. The pieces below show the design, the evidence and the decisions, including the ones that went wrong. [About me, experience and LinkedIn](../about.md).

## Pieces

### Systems designed and built

#### [Doc impact digest: automated documentation triage from engineering work](../projects/doc-impact-digest/README.md)
Engineering work is triaged for docs impact when it starts and after it ships, and each docs stage produces a ticket, a draft or a notice.
Includes the Feature Name Registry, decision records, security review, and fixes drawn from its own run logs.

#### [API reference cleanup and docs-as-code pipeline](../projects/api-docs-cleanup/README.md)
Facts checked with engineering, public and internal content separated, and every change approved before it went live.

#### [Internal knowledge base designed as a catalog, not a warehouse](../projects/pandashare-knowledge-base/README.md)
Information architecture where content stays at its source: a concept format, a source registry with reliability tiers and an audience label on every concept.
Includes decision records, review guides for product and marketing reviewers, and a read-only internal site.

#### [AI assistant skills for a technical documentation team](../projects/tech-docs-skills/README.md)
A long style guide turned into core rules and 14 doc-type templates applied on every draft, with every run ending in owned action items.
Shows style governance across a suite of skills, with drafting and evaluation on separate models and a person deciding every outcome.

#### [Self-regenerating docs pipeline: system design and prototype](../projects/docs-pipeline-design/README.md)
A technical system explained to decision-makers, with the prototype's limits stated next to its results.

### Testing and measuring them

#### [One style standard, five AI models: a pre-registered test](../case-studies/model-variance-study.md)
Quality control for a written style standard: hypotheses fixed before any run, every result reported as logged, and the limits stated next to the claims.
Shows how models behave under a written standard, what automated checks miss, and why blind human review still matters.

#### [Model variance test kit](../test-kit/model-variance-kit/)
The pre-registrations, prompts, inputs, scorers, raw logs and results behind the case study and talk.
Shows that every claim can be traced to a logged run.

#### [Analytics framework for a docs AI assistant](../projects/ai-widget-analytics/README.md)
A measurement model that counts goals instead of conversations and turns unanswered questions into a docs backlog.
Written for leadership and the docs team at once, with redaction rules for transcript data and the evidence's limits stated.

#### [Measuring documentation demand from engineering's own tracker](../case-studies/docs-capacity-and-investment-case.md)
A hand-labeled sample of engineering's issues, scaled by team, split one complaint into three workloads with different fixes.
Shows sampling with ranges, two options with their risks, and every figure labeled by confidence.

### Controls and decisions

#### [Guardrails for AI-assisted publishing](../case-studies/ai-publishing-guardrails.md)
A review and publishing workflow for a monthly customer Bug Fix Log: AI drafts, people verify, approve and publish, and no automated step writes to the public docs.
Includes the controls, a postmortem of a silent failure and the limits kept manual on purpose.

#### [Decision memos](../samples/decision-memos.md)
Four one-page memos rewritten from real proposals and decision records: a readiness ladder for release guides, where a source of record lives, a security gate, and which capability to add first.
Each states the options, the reasoning and what happened after, or says the outcome is not yet known.

#### [Feature name governance across docs, product and marketing](../case-studies/feature-name-governance.md)
Naming treated as disclosure: one owner per release stage, a record of every rename, and no automated step that can set the name customers see.
Shows a naming process designed to stay consistent across teams.

#### [Security evaluation for moving an internal knowledge base](../case-studies/security-evaluation.md)
A docs platform proposal turned into a document security and leadership reviewers can decide on: access options and their fit, recommendations, a pre-launch checklist and the questions only security can answer.
Recommends keeping public and internal docs on separate platforms so nothing reaches the public without human review.

#### [Accessible brand UI kit and design review guide](../projects/ui-kit/README.md)
Standards with their reasons written down, and review of upcoming UI before it reaches engineering.

Internal names, identifiers and figures are removed or generalized throughout; bracketed items are open questions or figures still to be confirmed.

Internal names, identifiers and figures are removed or generalized throughout; bracketed items are open questions or figures still to be confirmed.
