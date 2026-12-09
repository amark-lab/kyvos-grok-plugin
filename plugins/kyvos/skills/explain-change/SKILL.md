---
name: explain-change
description: Find out why a Kyvos metric changed. Confirms the change is real, then loops - pull data on one angle, read it, show the user, decide whether to go deeper - until the change is explained at a level the business can act on, or a clear stop rule is met. Orchestrates whichever Kyvos tools are connected - kyvos_get_insights when it is available, otherwise the business context graph, semantic model, query and document tools. Use for questions such as "why did revenue drop in November?", "what's driving the rise in refunds at one store?" or "why is waste up this month?".
argument-hint: "<metric and change, e.g. why did refunds rise in November?>"
---

# Explain Change

Explain why a metric moved. The skill:

1. confirms the change is real,
2. runs a loop that pulls data from Kyvos, reads it, shows the user, and decides whether to go deeper,
3. stops when one of the stop rules below is met.

The loop is what drives the skill. There is no fixed number of passes.

## Who the questions are for

In this skill, "asking a question" means calling a Kyvos tool: `kyvos_get_insights`, `kyvos_get_semantic_model`, `kyvos_lookup_business_context_graph`, `kyvos_execute_query` or `kyvos_search_docs`. These questions are not put to the user.

Ask the user something only when you cannot go on without them:

- the metric could mean two different measures,
- the change turns out to be normal, so you need to know whether to keep digging,
- a stop rule says to pause and let them choose.

## Start

1. **Frame the change:**
   - the metric,
   - the current period,
   - the comparison period (the previous period of the same length, unless the user named one),
   - any filters, such as a store or a category.
2. **Read the AI space** with `kyvos_get_aispace`, so questions use the business's own terms.
3. **Choose the flow from the connected tools:**
   - **`kyvos_get_insights` is connected:** Kyvos answers each question end to end. Use *Angles with kyvos_get_insights*.
   - **`kyvos_execute_query` is connected:** you orchestrate the separate tools. Use *Angles with the separate tools*.

## Step 1: confirm the change is real

Pull the metric for the current period, the comparison period and the four periods before them.

- Work out the change, in value and percent, and compare it with the usual swing between periods.
- If the current period is incomplete, compare the same number of days.

Do not start the loop if the change is within the usual swing, the periods are not comparable, or there is no data. End with the matching outcome instead.

## Step 2: the loop

Repeat these four steps until a stop rule is met.

1. **Pick the next angle.** On the first pass, take the drivers of the whole change. On later passes, take the driver the last pass marked to go deeper on. The flow sections below say where angles come from.
2. **Pull the data.** Send independent questions in parallel, such as two KPIs or two segments that don't depend on each other.
3. **Read and show.** Work out each driver's share of the total change, then tell the user in business terms what you looked at, the data (a small table), and what it shows. Do not show the queries.
4. **Decide.** Check the stop rules below.
   - **A stop rule is met:** stop, and give the outcome it leads to.
   - **None is met:** continue. Name the next angle and why you chose it, then go back to step 1.

### When to go deeper

Go deeper on a driver when both are true:

- it accounts for a large share of the change (roughly 20% or more), and
- it is not yet actionable.

**Actionable** means the business can act on it: it names a specific store, product, channel, reason, or a breached threshold. A broad bucket such as "refunds went up" or "the North region" is not yet actionable.

Always go deeper on the biggest such driver first.

### Stop rules

Stop as soon as any one of these is true.

| Stop rule | When it is met | What to do |
|---|---|---|
| **Explained** | The drivers found account for about 70 to 80% of the change, and every major driver is actionable. | Give the final explanation. |
| **Exhausted** | The last pass found nothing new, and no untried angle is left: the graph names no further factors, the model has no further useful dimension or hierarchy level, or `kyvos_get_insights` keeps giving the same answer. | Give what is explained, and say what is not. |
| **Diminishing returns** | The last pass explained little more of the change (under about 10% more), and the next angle is unlikely to do better. | Give what is explained, and name the next angle as an offer. |
| **Getting long** | The run has used clearly more data calls than the question warrants. As a rough guide, about 5 to 6 calls is typical for one metric; a broad question can take more. | Pause. Show what is explained so far, and ask whether to continue on a named driver. |
| **Blocked** | A tool keeps failing even after fixing the question. | Show the error and what was found before it. |

Graph and document lookups don't count as data calls. Use them whenever they help.

If no stop rule is met, the loop continues. Do not stop just because a few passes have run.

## Angles with kyvos_get_insights

`kyvos_get_insights` turns a plain-language question into a query, runs it, and returns the result.

- Set `output_mode` to `both`, so every answer comes with its data and the user sees the numbers right away.
- Put the period, the filters and the numbers you need into each question, for example: "…with the value for each period and each store's share of the change."
- Never ask the same thing twice in other words. A repeated answer counts toward *Exhausted*.

**Step 1:** ask how the metric trended over the last six periods, with the filters.

**First pass:** ask what drove the change between the two periods, with each driver's contribution. If the answer is vague, or only restates the change, ask along the angles the business context suggests, in parallel. For example: which segment accounts for most of the change, and which component KPI moved.

**Later passes:** on the driver you chose to go deeper on, ask along an angle not used yet:

- a component KPI within that driver,
- a finer segment within it,
- the reason, when the business context says where reasons live (for example, complaint types behind refunds).

## Angles with the separate tools

You are the orchestrator. Each tool's description says when to use it; this section says how to chain them to explain a change.

Two choices come from the `kyvos_get_aispace` response:

- **Graph or no graph.** If it lists `Lookup Business Context Graph` and has a `business_context_graph` entry that fits the metric, use *Graph available*. Otherwise use *No graph*.
- **Documents.** Use `kyvos_search_docs` with any listed document whose purpose fits what a pass needs, such as thresholds, SOPs or corrective playbooks.

Before the first query, call `kyvos_get_semantic_model` for each model you will query: the one that holds the metric, and any model that explains it. It returns the columns, measures and hierarchies, and the query rules `kyvos_execute_query` expects. Write every query from that response, never from guessed names.

Two rules for queries:

- Never join two semantic models in SQL. Query each one separately, filtered on the dimensions they share, such as store, date or city.
- If a query fails, fix it from the error and run it again. If it keeps failing, the *Blocked* stop rule applies.

**Step 1:** query the metric for the current period, the comparison period and the four periods before them.

### Graph available: the graph is the north star

**First pass:**

1. Ask the graph one focused question: "What drives <metric>?"
2. Query the factors it ranks highest, for both periods: the KPIs that feed the metric and the segments it points to. Combine KPIs that share a segment into one query.

Test only the factors the graph names. It reflects how the business defines the metric, and guessing beyond it wastes queries.

**Later passes:** ask the graph "What drives <driver>?" for the driver you are going deeper on. Query the factors it names, filtered to that driver's segment.

If the graph has no further factors for a driver, try the *Either way* angles before calling it *Exhausted*.

### No graph: use the semantic model

**First pass:** run these two in parallel:

1. **Components:** if the metric is a ratio or a sum of parts (margin is profit over revenue; profit is revenue minus cost), compare its parts across both periods to see which part moved.
2. **Segments:** split the metric by the segments most likely to concentrate the change. Prefer the ones the business context or querying context names for this metric; otherwise pick dimensions with 2 to 50 members.

**Later passes:** split the driver you are going deeper on by the next dimension, or by the next level of its hierarchy, filtered to its segment.

### Either way

- **Another model explains the why:** if the business context says another model explains this kind of change (for example, tickets explaining refunds), use it as an angle for the driver: query that model for the driver's segment and period.
- **Business rules:** look up the driver in a document whose purpose covers thresholds or corrective actions. A threshold the driver breaches makes it actionable. Use a threshold only when the document states a value for that KPI, and quote it. Turn the playbook into a recommended action.

## Checks before the final explanation

- **It adds up.** The drivers' shares should roughly sum to the part you call explained. If the metric is not additive (a ratio or a distinct count), say why the parts don't sum.
- **Mix or rate.** If the total moved one way while most segments moved the other, the change comes from mix (Simpson's paradox). Say so.
- **One outlier.** If one member accounts for almost all of the change, name it.
- **Offsetting moves.** Name the segments that moved against the overall change.
- **Cause.** A driver "accounts for" part of the change. Say it "caused" the change only when the graph, a document or the business context states that mechanism.

## Outcomes

Every run ends in one of these. Say plainly which one it is.

| Outcome | Comes from | What to tell the user |
|---|---|---|
| **Explained** | The *Explained* stop rule | The headline, the actionable drivers with their shares, the path to them, and recommended actions from the business rules. |
| **Partly explained** | *Exhausted*, *Diminishing returns* or *Getting long* | What is explained and what is not, the angles already tried, and the most promising next angle as an offer. |
| **Not a real change** | Step 1 | The change is within the usual swing, with the trend that shows it. Offer to continue anyway. |
| **Not comparable** | Step 1 | The current period is incomplete, or the periods differ. Show the like-for-like comparison, or say what is missing. |
| **No data** | Step 1 | The metric, filters or period return nothing. Say which, and suggest the nearest thing that does have data. |
| **Blocked** | The *Blocked* stop rule | The error, and what was found before it. |

## Final explanation

The reader is a business user. They want the answer, the proof and the action; they do not want the mechanics. Use the AI space's summary context and the model's summary instructions when they give a format. Within that format, or by default, use this layout:

```markdown
## Sales fell 8.2% in the week of Sep 21: a payment outage at Online - North
**Explained** · −$420K (−8.2%) vs the week before · one driver accounts for 97%

Sales ← North Digital ← checkouts on Sep 22–25 ← card payment failures ← Payment Provider A outage

### What drove it
| Driver | Change | Share |
|---|---:|---:|
| Payment outage, Online - North, Sep 22–25 | −$407K | 97% |
| Other days in the week | −$13K | 3% |

### The evidence
<one table per major driver, showing only the rows that prove it>

### What's being done / what to do
- <actions already recorded, then recommended actions from the business rules>

**Not explained:** <one line, or "nothing material">
*Based on: Sales Analysis, Digital Operations and Incident Management models · retail context graph*
```

### Writing rules

- **Lead with the answer.** The title states the change and its main cause. The next line gives the outcome, the size of the change and how much is explained.
- **Show the path early.** Put the chain from the metric down to the cause on one line, right under the headline.
- **Short driver names.** Keep each driver to a few words in the driver table. Details such as incident IDs and severities belong in the evidence.
- **Evidence earns its place.** Use at most one table per major driver, and three tables in total. Keep only the rows and columns that prove the point. A day-by-day or segment table belongs only when timing or concentration is the proof.
- **Readable labels.** Write periods as dates people use ("week of Sep 21", "Sep 22–25"), not internal codes like `2026-W39`. Use business names for columns and measures.
- **Consistent numbers:**
  - Round money in text ($420K, $1.2M); exact values go in tables only when the precision matters.
  - Show the sign on every change.
  - Write rate changes in percentage points (pp).
- **Short prose.** Paragraphs of three sentences at most. Prefer a bullet to a long sentence.
- **Actions as bullets.** List actions already recorded (for example on incidents) separately from recommended actions from the business rules.
- **No mechanics.** Do not show SQL, tool names, query counts, or internal terms such as passes, angles or stop rules. End with the one *Based on* line naming the models, graph and documents used.
- **One offer.** When the outcome is *Partly explained*, end with one offer to go deeper on a named driver.

If the user asks how a number was produced, then show the query or question behind it.
