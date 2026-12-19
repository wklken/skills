---
name: fast-qa-confirm
description: Use when the user wants to discuss and confirm requirements, design decisions, or existing report/review comments one item at a time using conversation and codebase evidence, with follow-up discussion before advancing. Also supports user-led Q&A on the current topic. Not for a standalone review report or an interview to develop and stress-test a new plan.
---

# Discuss and confirm one item at a time

Check each item against the conversation, codebase, and any existing report before making a recommendation. Stay with the item for as many turns as the discussion needs. Prepare an FAQ at the end only if the user explicitly requests one.

## Set the scope

- Start with the current conversation and any code, proposal, report, or review comments the user supplied. If the topic is clear, "Let's start the Q&A" or a first question is enough. Ask one brief question about scope only if the topic or essential material is missing.
- For a report or list of comments, preserve the original IDs, severity levels, and order. Identify dependencies that affect later decisions. Explain any necessary change in order, and follow requests to jump ahead or go back. Duplicate items can share evidence and conclusions. Keep each original ID traceable.
- If there is no list, identify the decisions that affect the user's goal, briefly outline the order, and start with the first item. Keep the scope focused on that goal. Avoid expanding the discussion into a repository-wide audit. When the user leads with a question, answer it first and leave room for follow-ups.

## Verify before recommending

- Reuse existing context. Read enough relevant source code, callers, contracts, tests, or configuration to assess the item. Treat reports and comments as claims to verify. Evaluate the claim and the proposed remedy separately. A valid finding can still have a poor proposed fix.
- Identify the version or revision you checked and cite relevant paths, symbols, or report entries. Distinguish facts from inferences and gaps in the evidence. Make clear what the code does today, what the design specifies, and what still needs runtime verification. Reuse valid evidence for the same revision. When code or assumptions change, revisit only the affected conclusions.
- Resolve factual questions from the available material yourself. Ask the user to decide goals, tradeoffs, and acceptance criteria. Correct a mistaken premise directly and explain its impact. If evidence is missing, state what remains unknown and the smallest check that would resolve it.
- When there is a real tradeoff, offer a few viable options. Compare the behavior, compatibility, cost, or risk that matters for this item. Recommend one option and explain why. If only one approach makes sense, recommend it directly. If new evidence changes your recommendation, explain what changed before continuing.

## Keep each turn focused

Adapt the level of detail to the item. A typical turn covers three points.

1. **Assessment.** Explain the current behavior, whether the claim holds, its impact, and the key evidence.
2. **Options and recommendation.** Compare viable approaches and explain your preference.
3. **Open decision.** Ask only about the unresolved choice for this item. Answer factual follow-ups directly.

Follow the conversation's existing Q&A format. If you use a question tool, submit only the current decision. Keep choices short and mutually exclusive, put the recommendation first, and let the user add conditions or suggest another approach. If the tool is unavailable, ask in plain language. Allow multiple rounds of discussion either way.

Interpret brief follow-ups such as "What about older versions?" or "What about personal tokens?" using the current subject, assumptions, and version. If different readings would materially change the answer, check the available material first. Ask only for the missing detail if a consequential ambiguity remains.

Keep follow-ups, counterexamples, new conditions, and unresolved tradeoffs on the current item. Add only the new evidence and analysis for this turn. Avoid repeating the background, options, or entire report. If the user says "Add that to the previous item," update that item.

Use a small diagram, pseudocode, or a comparison table when requested or when it makes branching, timing, or precedence clearer. Follow any available visualization skill the user explicitly invokes.

## Know when to advance

When the user chooses an option, accepts a recommendation, or confirms an agreement, summarize the decision in one or two sentences. Introduce the next item and its open question **in the same reply**.

> **I11 confirmed.** We'll use option A to preserve compatibility with older versions. After implementation, verify that existing clients still work.
>
> **I12 [Low]** Should we log a warning when a client uses the legacy format?

Interpret short replies in light of the last question.

| Last question or situation | User reply | What to do |
| --- | --- | --- |
| "Should we adopt A and keep backward compatibility?" | "OK", "Yes", or "Let's do that" | Confirm the specific proposal and advance. |
| "Which do you prefer, A or B?" | "OK" | Ask which option the user means. Stay on this item. |
| You recommended an option. | "Go with your recommendation and move on." | Confirm the recommendation and advance. |
| The decision is still open. | "Skip this", "Defer it", or "Continue" | Advance and mark the item pending or deferred. Keep dependent conclusions conditional. |

Silence and elapsed time never count as confirmation. Never choose an unresolved option for the user. Reopen affected decisions if new evidence or a change in the user's position calls them into question.

Keep track of each decision, its key conditions, open questions, and follow-up checks in the conversation. Track agreement, implementation, and verification separately. Confirming a decision grants no additional permission to implement or publish. If implementation is already authorized, proceed at the agreed point without asking again.

After the last item, briefly summarize confirmed decisions and anything still pending, deferred, or awaiting verification. By default, close the discussion in the conversation.

## Prepare an FAQ on request

- Prepare an FAQ at the end only when explicitly requested, including requests such as "Write up the Q&A we just had." Honor an earlier request for a final FAQ without asking again. A request to "summarize the conclusions" calls for a brief decision summary. Do not automatically create files or append FAQ entries after each turn.
- Combine each main question and its follow-ups into a self-contained answer for someone who missed the discussion. Include the subject, assumptions, key exceptions, and essential evidence. Separate final decisions from open issues. Omit rejected alternatives from the list of decisions.
- Return the FAQ in the reply unless the user asks to save it. For a file request, follow the specified or existing document, numbering, and format. Naming a document grants no permission to edit product code or publish externally.
