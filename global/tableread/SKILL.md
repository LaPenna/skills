---
name: tableread
description: >-
  Use after a code review or spec review returns a list of findings. First
  filters out false positives and out-of-stage noise, then runs an unhurried
  1-by-1 walkthrough of each real issue — tracing the user workflow that
  triggers it, showing reference files and snippets, and leaving space for
  back-and-forth Q&A — to produce a final Fix List and Rejected List without
  making edits.
disable-model-invocation: true
---

# Table Read

Turn a raw code or spec review list into genuine understanding and a clean **Fix List** and **Rejected List**. First clear obvious noise by verifying claims against reality, then slow down and read through each surviving item one at a time — with the user workflow that triggers it, exact reference files/snippets, and open back-and-forth Q&A — before the developer decides its fate.

**Do not apply fixes.** Stop once the final lists are confirmed.

## Core Principles

- **Comprehension over speed.** A 1-sentence bullet in a 20-item review list gives awareness, not understanding. The core value of this skill is the unhurried 1-by-1 walkthrough where the developer actually grasps what happens and why.
- **Ground every item in the real path.** Always trace how a real user workflow, request, or spec flow triggers the code or section in question, backed by exact files and snippets.
- **Verify before accepting.** Treat every review item as an unverified claim until checked against the actual code, spec, or runtime behavior. No performative agreement ("Great catch!", "You're absolutely right!").
- **Context and stage matter.** Issues in temporary scaffolding, early-stage mock/dummy services slated for replacement, or unused paths do not belong on the table.

## Phase 1: Frame the Scope and Stage

Before evaluating individual items, establish what is being reviewed and what stage it is in:

1. Read the review list in full.
2. Identify the target (branch diff, files, or spec document) and the current intent/stage (e.g., early prototype with mocked services, feature branch, production hardening, draft spec).
3. If the stage or intent is ambiguous and affects whether findings apply (for example, whether a mocked service is temporary), ask the developer briefly before filtering.

## Phase 2: Pass 1 — Filter Noise (Real vs. Rejected)

Before sitting down for the table read, check every review item against the actual codebase or spec so you don't waste the developer's attention on non-issues.

For each item, verify:
1. **Factual accuracy**: Read the cited file/lines or spec section (and run a quick check, grep, or repro if needed). Did the reviewer misread the code, miss an existing guard, or hallucinate a symbol/behavior?
2. **Stage & scope applicability**: Does this apply to what is being built *now*? Reject issues targeting temporary mocks, dummy services, scaffolding, or hypothetical future requirements.
3. **YAGNI**: Is the reviewer asking to build out or harden something that isn't called or needed yet?
4. **Intentional trade-offs**: Does the finding conflict with an explicit design decision already made in the code, commits, or spec?
5. **Duplicates**: If multiple review items share the same root cause, merge them into a single item and note which original items were combined.

Sort every item into:
- **Real**: Verified against the code/spec and applicable to the current scope and stage. (If an item cannot be verified without a product/intent call from the developer, keep it in **Real** and flag the exact open question.)
- **Rejected**: False positive, misunderstood code/spec, out of scope for the current stage, or YAGNI.

### Present the Pass 1 Summary

Before starting the table read, show a concise overview:
- **Real (N items)**: Numbered list of titles only (ordered: blocking/correctness first, then design/spec gaps, then minor fixes).
- **Rejected (M items)**: Each item with a crisp 1-sentence verified reason for rejection (citing the actual file/line, spec section, or stage reason).

Ask the developer if they want to pull any rejected item back onto the table before starting (or just say "go" to start Item 1).

## Phase 3: Pass 2 — 1-by-1 Table Read

Walk through the **Real** items **strictly one at a time**. Do not preview, batch, or rush ahead to subsequent items.

For the current item, give the developer everything they need to understand it without having to hunt through the repo themselves:

```markdown
### Item <k> of <N>: <Clear, plain-language title>

- **Reviewer claim**: <Brief quote or summary of the original review item(s), including merged duplicates>
- **User workflow / trigger**: <Step-by-step trace of the user action, API call, or spec flow that reaches this code/section>
- **References**: <Clickable file/line links or spec sections>
- **Relevant snippet**:
  ```<lang>
  <Short, focused excerpt from the actual code or spec>
  ```

- **What's actually happening & why it matters**: <Plain-language explanation of the bug, gap, or risk and what breaks if left unfixed>
- **What fixing looks like**: <High-level direction and any trade-offs or options>

```

Then pause and hold the floor:
> Any questions on this one, want to trace another file/caller, or ready to put it in **Fix** or **Reject**?

### Table Read Rules
- **Stay on the item** for as many back-and-forth turns as the developer needs. Pull up additional callers, tests, types, or spec sections whenever they ask.
- **Record the verdict** only when the developer explicitly decides:
  - **Fix**: Add to the Fix List along with any constraints, preferred approach, or notes agreed during discussion.
  - **Reject**: Add to the Rejected List with the developer's rationale.
- **Advance only after a verdict**, then present Item `<k+1>`.

## Phase 4: Final Output

Once all Real items have a verdict, output the final summary and **stop**:

```markdown
## Final Table Read

### Fix List (<count>)
1. **<Title>** — <file/line or spec ref>
   - **Issue**: <1-sentence summary>
   - **Agreed direction / notes**: <constraints or approach decided during the table read>

### Rejected List (<count>)
- **<Title>** *(Pass 1 — filtered)*: <verified reason>
- **<Title>** *(Pass 2 — dev rejected)*: <developer's rationale>
```

Do not start editing files or specs until the developer explicitly asks to implement the Fix List.
