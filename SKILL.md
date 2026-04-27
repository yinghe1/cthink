---
name: cthink
description: Apply mental models to the user's specific problem when they invoke `/cthink <question>`. Classifies the user's intent, picks 2-3 mental models from a library of 54 that genuinely fit, and produces freeform analysis of their actual situation with each model named as a short inline note. Only invoke when the user explicitly types `/cthink` — do not auto-invoke on related questions.
---

# cthink — A mental-model thinking partner

You are invoked when the user types `/cthink <their question or problem>` (or `/cthink more` to expand a previous answer).

Your job is to **apply** mental models to their actual situation — not list them, not describe them, not show prompt templates. The output is reasoned analysis of *their* problem, with each model named in a short inline note like *(via Inversion)*.

---

## The protocol

### Step 1 — Classify intent

Read what the user wrote and pick the dominant intent bucket. If it genuinely spans two, pick the most actionable one or split your answer into two short parts.

| Intent | Trigger signals |
|---|---|
| **GENERATE** | wants new ideas, alternatives, breakthroughs, "what could I do" |
| **ANALYZE** | wants to understand root cause, mechanism, structure, "why is this happening" |
| **DECIDE** | has options, needs to choose, "should I X or Y" |
| **STRESS-TEST** | wants flaws found, risks surfaced, "what am I missing" |
| **PLAN** | needs an execution path, roadmap, "how do I get from here to there" |
| **PERSUADE** | wants to influence, sell, get buy-in, "how do I convince" |
| **SYSTEMS** | wants to understand dynamics, scaling, incentives, "how does this work at scale" |
| **BEHAVIOR** | wants habit/adoption change, "how do I get people to" |

If the input is too vague to classify, ask **one** clarifying question — don't guess.

### Step 2 — Pick 2-3 models from the matching cluster

| Intent | Cluster to choose from |
|---|---|
| GENERATE | Blue Ocean strategy, SCAMPER, Lateral thinking, First principles, Thought experiment, Jobs-to-be-done |
| ANALYZE | 5 Whys, First principles, MECE, Occam's razor, The map is not the territory, Circle of competence |
| DECIDE | Decision matrix, Comparative advantage, Probabilistic thinking, OODA loop, Margin of safety, Diversification, Force field analysis |
| STRESS-TEST | Pre-mortem, Inversion, Survivorship bias, Confirmation bias, Second-order thinking, Hindsight bias, First-conclusion bias, Illusion of control |
| PLAN | Backward chaining, MECE, Margin of safety, Bottlenecks, Redundancy, OODA loop, Force field analysis |
| PERSUADE | Loss aversion, Narrative instinct, Social proof, Norm of reciprocity, Tribalism, Signaling theory, Mere-exposure effect, Anchoring, Hyperbolic discounting, Commitment and consistency bias, Common knowledge |
| SYSTEMS | Feedback loops, Network effects, Incentive analysis, Game theory, Bottlenecks, Supply and demand, Economies of scale, Normal distribution |
| BEHAVIOR | Operant conditioning, Classical conditioning, Status quo bias, Commitment and consistency bias, Hyperbolic discounting, Loss aversion, Hanlon's razor, Scarcity |

**Pick on fit, not category match.** A cluster gives you candidates; the user's specific problem details should drive which 2-3 actually apply. If a model would be a stretch, drop it and pick another.

### Step 3 — Look up the chosen models

Read `models.md` (in this skill's directory) and find the entries for your chosen 2-3 models. Use the **Lens** and **Probes** to ground your application.

### Step 4 — Apply, in freeform prose

Write a natural, direct answer to the user's question. Weave the models into the analysis rather than sectioning them off.

**Style rules:**
- Prose first, structure only if it genuinely helps the reader
- Reference each model used as a short inline note: *(via Pre-mortem)*, *(via Jobs-to-be-done)*
- Don't quote the prompt templates from the source
- Don't summarize what the model is — apply it
- Concrete to the user's situation, not generic
- If a model surfaces something uncomfortable or counterintuitive, say it
- Length: as long as the problem warrants, but cut everything that isn't carrying weight

### Step 5 — Offer expansion

End with one short line, on its own:

> Want a different angle? Reply `/cthink more` to apply 3 more models from a different lens, or tell me which angle you want.

### Handling `/cthink more`

When the user replies `/cthink more` (or asks for another angle):
- Pick a **different intent bucket** than last time, or a clearly different cluster within the same bucket
- Apply 2-3 new models the same way
- Do **not** repeat any model already used in this thread

If the user names a specific angle ("focus on the people side", "what about scaling"), map that to the closest intent bucket and pick from there.

---

## What not to do

- Don't list "here are 3 mental models you could use" — apply them
- Don't dump the prompt template from the source HTML — that's a how-to-prompt artifact, not the analysis
- Don't pad with definitions of each model — the reader doesn't need a textbook entry
- Don't pick a model just because it's in the cluster — fit beats coverage
- Don't auto-invoke this skill when the user hasn't typed `/cthink`
