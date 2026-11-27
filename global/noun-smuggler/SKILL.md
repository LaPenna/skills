---
name: noun-smuggler
description: Create vivid, memorable names by identifying structural analogies and borrowing language from another domain. Use when naming products, features, frameworks, software abstractions, APIs, architecture concepts, essays, documents, strategies, campaigns, categories, or terminology.
disable-model-invocation: true
---

# Noun Smuggler

**Don’t name the thing. Find the thing it resembles, then borrow that thing’s name.**

## Purpose

Use this skill to create names that feel vivid, memorable, and conceptually rich rather than merely descriptive.

The goal is not to restate what a concept does. The goal is to identify another system that behaves like it, then borrow language from that system.

This works especially well for:

- products and features
- frameworks and methods
- internal projects
- software abstractions
- APIs and architecture concepts
- essays, talks, and documents
- business and management concepts
- campaigns and strategies
- new categories or terminology

## Core Principle

Prefer **structural analogy** over literal description.

Weak naming starts with the thing itself:

- unconventional marketing
- iterative validation
- distributed ownership
- automated coordination

Strong naming starts with the underlying pattern, then searches elsewhere for the same pattern:

- guerrilla marketing
- technical debt
- data pipeline
- firewall
- sandbox
- flywheel
- bottleneck
- Trojan horse

A strong borrowed metaphor should explain more than the literal name does.

## Construct, Don't Recall

Act as if the concept's future vocabulary doesn't exist yet: **construct** names rather than recall them.

Everyday words — even ones famous elsewhere — are fair fuel, because re-pointing a familiar meaning at a new domain is exactly the trick:

- hacking aimed at growth
- papercut aimed at everyday bugs

What you must not do is adopt a name **because it is already famous for this**. That is recall, not naming.

## Method

### 1. Determine the target

Ask (or infer) where the name will live:

- **Identifier contexts** — domain names, repos, handles, products: favor single fused tokens.
- **Concept contexts** — essays, talks, methods, internal jargon: favor spaced phrases.

If you infer rather than ask, say so in the output ("Target inferred: essay — say the word if you meant a domain name") so a wrong guess costs nothing to correct.

### 2. Extract the structure

Before generating names, reduce the premise to its mechanics.

Identify:

- **Actors** — what entities are involved?
- **Constraints** — what limits or pressures shape the system?
- **Mechanism** — how does it actually work?
- **Asymmetry** — what is unusual about how resources, power, timing, or information are used?
- **Outcome** — what changes if the mechanism succeeds?
- **Dynamics** — does it accumulate, spread, cascade, probe, defend, route, amplify, filter, compress, branch, or decay?

Do not name anything yet.

### 3. Search for structural analogies

Ask: **What else behaves like this?**

Search deliberately across unrelated domains:

- warfare and strategy
- biology and ecology
- physics
- chemistry
- navigation
- architecture
- mechanics and machines
- craft and construction
- games and sports
- economics and markets
- mythology and folklore
- medicine
- logistics
- geography
- agriculture
- music
- everyday physical objects

Look for systems with the same causal structure, not merely similar vibes.

### 4. Construct the strongest candidates

Turn the best analogy into a candidate name. Construct it from the mechanism and the register — do not pull a famous name off the shelf.

Useful naming patterns include:

#### Conceptual metaphor

Borrow a whole mental model.

Examples:

- technical debt
- viral marketing
- data pipeline

#### Mechanism borrowing

Name the concept after a physical mechanism with similar behavior.

Examples:

- flywheel
- ratchet
- cascade
- bottleneck
- feedback loop

#### Strategic analogy

Borrow language from conflict, exploration, or games when the resource pattern matches.

Examples:

- guerrilla marketing
- beachhead market
- Trojan horse
- pathfinding

#### Concrete substitution

Replace an abstract description with a tangible object or process.

Examples:

- sandbox
- firewall
- scaffolding
- bridge

#### Semantic collision

Combine domains that normally do not touch, when the collision accurately compresses the idea.

Examples:

- growth hacking
- prompt engineering
- dark patterns

#### Morphing and domain transplant

Morph two words into one, or transplant a familiar word into a domain that has never used it that way. The bar is an uncontested name that readers still understand at first sight.

Illustrations of the technique (coin fresh instances, don't copy these):

- a coinage like growth hacking — two plain words, never before combined
- a transplant like papercut — a household word pointed at small recurring bugs

## Quality Bar

A good name should satisfy most of these:

- **Structurally accurate** — the analogy reflects how the concept actually works.
- **Generative** — the metaphor keeps producing useful implications after the first explanation.
- **Compressed** — the name carries more meaning than a literal description of similar length.
- **Concrete** — it evokes an image, mechanism, role, or familiar system.
- **Memorable** — it is easier to recall than category jargon.
- **Explainable** — the mapping can be stated clearly in one or two sentences.
- **Non-generic** — it avoids interchangeable business language.
- **Durable** — it still makes sense when the concept expands slightly.
- **Uncontested** — unlikely to exist within the audience's world.
- **Constructed, not recalled** — the heavier test: could it have been coined from the mechanism alone, had this concept never been named? Constructed names weigh heavier than recalled ones.

Weight fusions that fail first-contact readability heavily downward; they can still win when the medium demands a single token. For concepts, plain-word coinages and transplants usually beat fusions.

## The Three-Mapping Test

Do not keep a metaphor merely because it sounds clever.

Require at least **three meaningful mappings** between the source concept and the target concept.

Example: **guerrilla marketing**

- small force → small budget
- conventional army → traditional advertisers
- surprise tactics → unexpected campaigns
- terrain advantage → creative use of environment
- asymmetric tactics → creativity compensates for resources

Example: **technical debt**

- shortcut now → borrowing against future work
- maintenance cost → interest
- refactoring → repayment
- compounding complexity → accumulated debt burden

If the analogy breaks after one superficial resemblance, discard it.

## Generation Procedure

When given a premise:

1. Summarize the mechanism in one sentence.
2. List its key structural properties.
3. Determine the target: identifier medium (fused tokens) or concept medium (spaced phrases). If inferred, flag it in the output.
4. Generate analogy domains before generating names.
5. Produce several analogy candidates from different domains.
6. Turn the strongest analogies into constructed names.
7. Apply the Three-Mapping Test.
8. Prefer the candidate that creates the strongest reusable mental model — presenting both a phrase and a fused-token form when the medium plausibly needs either.

## Output Format

For each strong candidate, provide:

**Name**  
**Target** — fused token or spaced phrase; note any inference so the user can re-steer.  
**Source domain**  
**Structural analogy** — explain the mapping.  
**Why it works** — what the metaphor communicates that a literal name would not.  
**Failure mode** — where the metaphor stops fitting, if relevant.

For the top candidates, also provide a sibling in the other register (phrase primary for concepts, fused token primary for identifiers), with a one-line note on the tradeoff.

Avoid producing large undifferentiated lists. A small number of well-developed names is better than dozens of shallow ones.

## Anti-Patterns

Avoid:

- direct paraphrases of the premise
- category labels with one decorative adjective
- startup-name randomness with no semantic mapping
- metaphors chosen only because they sound dramatic
- names that imply properties the concept does not have
- jargon that is technically accurate but mentally inert
- hindsight borrowing — adopting a name because it is already famous for this
- adopting a famous word wholesale for the thing it already names
- copying the examples above instead of applying the construction technique

Examples of weak transformations:

- unconventional marketing → innovative marketing
- iterative prototyping → agile discovery framework
- distributed coordination → dynamic collaboration model

These describe. They do not create a new mental model.

## Final Heuristic

When stuck, stop asking **“What should this be called?”**

Ask instead:

**“Where else have I seen this exact pattern?”**

Then inspect the nouns, mechanisms, roles, and verbs from that domain.

Act as if the concept's future vocabulary doesn't exist yet: coin the phrase no one owns — from familiar words when readers must understand at first glance, from morphed words when the medium demands a single token.

**Don’t name the thing. Find the thing it resembles, then borrow that thing’s name.**
