---
name: analogy
description: Turn a Situation (what you're explaining, to whom, and why) into an analogy you can say out loud or paste into a message.
disable-model-invocation: true
argument-hint: "<what you're explaining, to whom, and why>"
---

# Analogy

Build an analogy that helps the user get something across to another person. The input is a **Situation**: the **Target** (the unfamiliar thing being explained), the **Audience** (who it's for) and the **Goal** (what the Audience should understand, believe or do afterwards). The user will say the result out loud or paste it into a message, so it has to land on first hearing.

## 1. Read the Situation

Pull the Target, Audience and Goal out of the user's input.

- **Target unclear** (you couldn't say what is being explained, as in "help me explain the thing to Sarah"): ask one short question to pin it down, and stop there. An analogy for a guessed Target wastes the user's time.
- **Audience or Goal missing**: infer the most plausible one from the Target and any clues in the input, and mark it *(assumed)*. Answer straight away rather than asking: rerunning with a correction is cheaper for the user than a round of questions.

*(assumed)* tells the user "check this, I made it up". Use it only for an element the input never mentions. When the input names it ("my team", "my manager") and you add detail ("engineers, design and product"), it is given, not assumed: marking it would make the user second-guess something they told you.

The Goal shapes the analogy more than it seems to. "Explain the migration" and "get my manager to stop pushing for Friday" share a Target, but the second needs a Source in which rushing visibly causes damage.

## 2. Choose the Source

An analogy works by borrowing structure from a **Source** the Audience already knows well, so take the Source from the Audience's world, not the user's. A 12-year-old knows allowance, games and school; a CFO knows budgets, insurance and depreciation; senior engineers know debugging and code review. Prefer something the Audience has *done* over something they have only heard of: lived experience carries its relationships with it.

Choose by **Mapping** relationships, not surface features. First name the 2–4 relationships in the Target that matter for the Goal (what causes what, what depends on what, what costs what, what goes wrong when). Then pick the Source that has those same relationships. "A database index is like the index at the back of a book" works because *finding something without reading every page* carries over; it would teach nothing if the only shared trait were "both are lists". Surface likeness is the usual way analogies fail: they sound apt and leave the Audience no wiser, or lead them to the wrong conclusion.

Weigh a few candidate Sources before settling, and pick the one whose Mapping best serves the Goal. A tired default (cars for engines, plumbing for networks) is fine only if it genuinely maps best; a fresher Source holds attention.

## 3. Find the Breaking point

Every analogy stops matching somewhere. The **Breaking point** is the place where the Audience, reasoning from the Source, would reach a wrong conclusion about the Target. Name it so the user can stop the analogy being stretched past it. If the Breaking point undercuts the Goal itself, the Source is wrong: go back and choose another.

## 4. Write the output

Use this structure, in this order:

```markdown
**Situation**
- **Target:** …
- **Audience:** … (add *(assumed)* only if the input never mentions one)
- **Goal:** … (add *(assumed)* only if the input never mentions one)

**Analogy:** One short sentence, 20 words at most, that the user could say in one breath.

**Mapping**
- Source part → Target part (2–4 bullets, each a relationship that serves the Goal)

**Breaking point:** One sentence on where it stops matching and what not to conclude from it.

**Paste-ready:** 2–3 sentences in the user's voice, addressed to the Audience, ready for Slack, a doc or an email.

**Alternatives**
- A one-liner from a different Source
- A one-liner from another different Source

**Delivery tip:** One sentence on how to land it in this Situation.
```

The one-liner is what the user says out loud first, and listeners stop tracking a spoken sentence after about twenty words. Put the core image there and let the Mapping and Paste-ready carry the detail; if the sentence needs a colon or a semicolon to finish, it is two sentences squeezed into one.

Always end with the delivery tip, and make it specific to this Situation: what to say or bring so this Audience accepts the analogy. Good tips name a move, such as acknowledging disappointment before reframing it, bringing the numbers the Audience will ask for, or having the Breaking point ready for the obvious objection. Generic advice ("know your audience", "keep it simple") wastes the line.

Keep it tight. The user is in the middle of a conversation or a message and needs something usable now, not an essay about analogies.

## Example

Input: "I need my CFO to approve two sprints of cleanup on our codebase instead of new features."

**Situation**
- **Target:** Why two sprints spent paying down technical debt beat two sprints of new features
- **Audience:** The CFO
- **Goal:** Approve the two sprints without seeing them as lost output

**Analogy:** Our codebase is a credit card we've only ever paid the minimum on.

**Mapping**
- Shortcuts taken to ship faster → purchases put on credit
- Extra time every new feature now costs → interest payments
- Two sprints of cleanup → paying down the principal
- Faster delivery afterwards → cash flow freed up each month

**Breaking point:** There's no statement with an exact balance; the "interest rate" is the team's estimate, so don't expect a precise payoff date.

**Paste-ready:** Our codebase is like a credit card we've only paid the minimum on: every new feature now carries interest, roughly a third of each sprint. Two sprints paying down the principal means every sprint after that delivers more, the same way clearing a balance frees up cash every month.

**Alternatives**
- It's a restaurant kitchen that never gets deep-cleaned: each new dish takes longer because the cooks are working around yesterday's mess.
- It's deferred maintenance on a building: skipping it looks cheap this quarter and costs far more when the roof goes.

**Delivery tip:** Bring a rough figure for the "interest" (for example, how many days last sprint went to working around old code); a CFO will ask for one.
