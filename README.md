# cthink — A mental-model thinking partner 
__C__ for clear

This skill dynamically chooses from [30 mental model](https://yinghe1.github.io/cthink/) to help you solve problems and bring insights for brainstorming.

`/cthink <your problem>` and Claude will classify what kind of help you actually need, pick 2-3 mental models from a library of 54 that genuinely fit, and apply them to *your* situation. You get reasoned analysis with each model named inline — not a list of frameworks to try.

If the first answer doesn't satisfy, reply `/cthink more` to get 3 more models from a different angle.

Here are more for thoughts:
- [Bayesian Models Of Cognition](https://yinghe1.github.io/aishare/share/book/bayesian_models_of_cognition.html)
- [Hidden Order: How Adaptation Builds Complexity](https://yinghe1.github.io/aishare/share/book/hidden_order.html)

---

## Install

`cthink` is a Claude Code skill. Pick the install scope you want:

**User-level (available in every project):**

```bash
git clone https://github.com/yinghe1/cthink.git ~/.claude/skills/cthink
```

**Project-level (only in this repo):**

```bash
git clone https://github.com/yinghe1/cthink.git ./.claude/skills/cthink
```

That's it. Open Claude Code in that project and type `/cthink <your question>`.

To update later: `cd` into the install dir and `git pull`.

To uninstall: `rm -rf` the install dir.

---

## How it works

When you type `/cthink <something>`, the skill:

1. **Classifies your intent** into one of 8 buckets: generate, analyze, decide, stress-test, plan, persuade, systems, behavior.
2. **Picks 2-3 mental models** from the cluster that matches your intent — selected on actual fit to your problem, not just category match.
3. **Applies them** to your specific situation in freeform prose, naming each model inline like *(via Inversion)*.
4. **Offers expansion**: reply `/cthink more` for 3 more models from a different angle.

If your input is too vague, it'll ask one clarifying question instead of guessing.

---

## 3 business use cases

### 1. Pricing decision (DECIDE)

```
/cthink I'm launching a B2B analytics SaaS and stuck between $99/mo flat,
$299/mo with usage tiers, or freemium-with-paid-features. We have 50 design
partners who got the product free for 6 months.
```

What you'd get back: an applied analysis using something like *Comparative advantage* (which pricing model uniquely fits *your* product's mechanics), *Probabilistic thinking* (likely conversion at each tier given your design-partner data), and *Loss aversion* (how the free-trial cohort will react to each transition path) — ending with a concrete recommendation and what would change it.

---

### 2. Pre-launch validation (STRESS-TEST)

```
/cthink We're 4 weeks from launching a meal-kit subscription targeting
busy parents of toddlers. Pricing $89/week, 3 dinners. What am I missing?
```

What you'd get back: a *Pre-mortem* walking through "it's 12 months from now and this failed — here's why" specific to the meal-kit space (CAC/retention math, ops failure modes), then *Survivorship bias* on which existing meal-kit success stories you might be wrongly modeling on, plus *Inversion* on what would *guarantee* failure with this audience.

Then: `/cthink more` to switch to the SYSTEMS angle and look at *Bottlenecks* and *Incentive analysis* across the supply chain.

---

### 3. Employee retention (BEHAVIOR + PERSUADE)

```
/cthink Half my engineering team left in the last 12 months. Comp is
market rate, the work is interesting, but something is off. How do I
keep the rest from leaving?
```

What you'd get back: *5 Whys* drilling past the surface ("comp is fine, work is good") to the actual driver, *Incentive analysis* on what each remaining engineer is actually optimizing for vs. what the company rewards, and *Loss aversion* applied to *both* sides — what they're losing by staying, what you can credibly help them avoid losing by leaving.

---

## What cthink will not do

- It won't list frameworks for you to apply yourself — it applies them.
- It won't dump generic textbook descriptions of mental models.
- It won't auto-trigger on related questions — only on explicit `/cthink`.
- It won't pretend a model fits when it doesn't — if a cluster has no good match, it'll say so.

---

## Model library

54 mental models across 8 categories: foundational thinking tools, problem analysis frameworks, decision-making, creative & strategic thinking, human psychology & behavior, systems & complexity, communication & influence, learning & adaptation.

Full reference: see `models.md`.

Source material: [memo.d.foundation/prompt/mental-models](https://memo.d.foundation/prompt/mental-models) by tieubao.

---

## Files in this skill

```
cthink/
SKILL.md      # The skill definition Claude reads when /cthink is invoked
models.md     # The full reference of 54 mental models
README.md     # This file
```
