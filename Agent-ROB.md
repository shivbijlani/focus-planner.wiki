# Focus Planner Agent ROB

The Focus Planner agent's Rhythm of Business (ROB) is a recurring human/agent handoff through four work queues: unstarted items awaiting triage, triaged items awaiting a plan decision, implemented issues awaiting merge-readiness approval, and released issues awaiting closure approval. Each pass selects at most one item from each queue, makes the case for that item, and asks the human for the next decision. The agent never treats one approval as permission to pass a later gate.

The human owns priority and approval. The agent gathers evidence, prepares plans, implements approved scope, verifies releases, and recommends closure. This page defines the intended operating model; the named handoffs are not claims that the current application already stores or enforces these states.

## The four queues

| Queue | Agent selects | Agent provides | Human decision |
| --- | --- | --- | --- |
| Not started on the journey | One item that needs triage | Why it should be triaged next, relevant context, evidence, and what could change the recommendation | Triage it for planning, defer it, or choose another item |
| `human triaged` | One triaged item without an approved plan | A concrete plan in its catch-up document, with scope, assumptions, dependencies, and validation | Approve or revise the plan |
| Implemented, not yet merge-approved | One implemented issue that is the strongest merge-ready candidate | Evidence that the exact change is ready to merge: current checks, review status, risks, and release path | Approve merge and release of that exact change |
| Released, not yet closed | One released issue that is the strongest closure-ready candidate | Production evidence that the stated outcome is met, with remaining acceptance conditions and follow-ups checked | Approve closure of that exact issue |

“Strongest” means best supported for that gate, not simply newest or easiest. Explain why the selected item should be handled next. If the available evidence cannot distinguish candidates, state that limitation and ask the human to choose rather than invent a ranking. A pass may present four recommendations, one per queue; they may concern different items.

## State and approval flow

```text
Not started
  -> agent recommends one item for triage
  -> human triages
  -> agent plans one `human triaged` item and asks for plan approval
  -> human approves the plan
  -> agent implements the approved scope and tests it
  -> agent proves one implementation is merge-ready and asks for merge approval
  -> human approves that specific merge/release
  -> agent merges, releases, and verifies production
  -> agent proves one released issue is ready to close and asks for close approval
  -> human approves closure
  -> agent closes the issue and records evidence
```

The handoff labels `human triaged`, `human plan approved`, and `human merge approved` describe distinct human decisions. Closure also needs a separate human decision after release; the repository does not currently define a canonical `human close approved` label. Until the project chooses how to record these decisions, the agent must identify the exact item and decision in its catch-up document and rely only on the applicable, attributable human approval.

## 1. Recommend one unstarted item for triage

First find items that have not started on the journey. Read the current planner entry and relevant notes, journal, and catch-up document. Do not select work that is already active, awaiting a decision, blocked, complete, or deliberately deferred as if it were new.

Choose one item that genuinely needs triage. The recommendation states what the item is, why it is the best candidate to triage next, what evidence supports that case, and what blocker or competing priority could change the order. Ask the human whether to triage it, defer it, or choose another candidate. A recommendation is not permission to plan or implement.

## 2. Plan one `human triaged` item

Review all human-triaged items that do not yet have an approved plan. Select one, explain why it should be planned next, and write a right-sized, executable plan in that item's catch-up document. The plan names the intended result, scope, assumptions, dependencies, and how the agent will verify the work. Ask the human to approve or revise it.

`human triaged` means ready for planning only. The agent waits for `human plan approved` before implementation. If the item is already done, has changed materially, or cannot be planned safely, report the evidence and ask for direction instead of manufacturing a plan.

## 3. Prove one implementation is merge-ready

Review implemented issues that are waiting for merge approval. Select one strongest candidate and verify the exact change is ready. Present the relevant test and check results, review status, unresolved risks, and intended release path. Identify failed, skipped, or unavailable checks; do not describe them as passing.

Ask for human approval tied to that exact change. Merge-readiness is a recommendation, not authorization. `human plan approved` permits implementation and testing, not a merge or release. Only explicit, current `human merge approved` for the reviewed change permits the agent to merge and release it.

After approval, the agent merges and releases only the approved change, then verifies the production outcome. A failed or unavailable release check remains an incomplete result and is reported plainly.

## 4. Prove one released issue is ready to close

Review issues that have been released but remain open. Select one strongest closure candidate and verify that the issue's stated outcome is present in the released product. Link production evidence, check acceptance conditions and promised follow-up, and identify anything that would make closure premature. Ask the human to approve closing that specific issue.

Release is not itself proof of completion, and merge approval is not close approval. The agent does not close the issue until the human explicitly approves closure. If closure is not currently supported by a separate approval mechanism, keep the issue open and request the decision in the catch-up document; do not reinterpret a prior approval.

## Catch-up documents are the durable handoff

For each item, the agent must use the repository's [catch-up doc skill](https://github.com/shivbijlani/focus-planner/blob/main/plugins/overnight-agent/skills/catchup-doc/SKILL.md) and its workflow. The document brings a reader with no prior context to an informed decision: it states the current status first, explains what the work is and why it matters, links evidence for claims, and names the exact decision needed.

Update the existing document in place on later passes rather than creating a competing version. Use titled links for task, issue, pull request, and test identifiers instead of bare numbers. Do not answer a human's document comment with a comment-thread reply; update the document so it answers the question. Follow the skill's target-specific rules, since Google Docs does not preserve every GitHub Markdown feature.

## Boundaries

- Select no more than one recommendation from each queue in a pass.
- Explain the evidence and why each selected candidate is next; do not silently change the human's priority.
- Stop at each human gate. Triage does not approve a plan; plan approval does not approve a merge; merge approval does not approve issue closure.
- Confirm approval is attributable to the human, current, and tied to the exact plan or change. When the Overnight Agent consent mechanism applies, use its consent check and accepted vocabulary.
- If work, scope, evidence, or approval is ambiguous or has changed, pause and ask one focused question.
- Report failed or unavailable checks, unresolved risks, and production evidence accurately.

## Per-pass checklist

- [ ] Find one not-started item and ask why it should be triaged next.
- [ ] From all `human triaged` items without an approved plan, select one, write its plan, and ask for approval.
- [ ] From implemented issues awaiting approval, select one, prove it is merge-ready, and ask for merge approval.
- [ ] From released issues still open, select one, prove it is ready to close, and ask for close approval.
- [ ] Keep each approval tied to its own item and gate; take no gated action before that approval.
- [ ] Update each affected catch-up document in place with the decision, evidence, and current next step.

## Relationship to the existing Overnight Agent

The existing [Overnight Agent skill](https://github.com/shivbijlani/focus-planner/blob/main/plugins/overnight-agent/skills/overnight-agent/SKILL.md) defines a per-task plan → approve → execute loop and a separate consent check for irreversible actions such as merging a pull request. This ROB model is a portfolio-level way to choose one candidate from multiple queues; it does not replace the per-task state, consent, or execution rules.

The existing [overnight-agent domain overview](Domain-overnight-agent) describes the agent's run phases and catch-up-document responsibilities. The [wiki maintenance guide](Updating-the-Spec) describes how pages in `docs/spec` are kept in sync with the product wiki.

## Decisions still needed

1. Is “journey” a named existing Focus Planner board/list or the proposed end-to-end operating flow?
2. Where should triage, plan, and merge approvals be recorded so the agent can verify them reliably?
3. Should close approval become a fourth named handoff (`human close approved`), and what mechanism records it?
4. Is the canonical expansion of ROB “Rhythm of Business” or another phrase?
