---
name: discover
description: Find non-obvious insights in a Kyvos AI space that nobody asked about - relationships that don't behave as the business expects, small segments with outsized impact, concentration risk, KPIs far outside their own history, and stated targets being missed. Orchestrates whichever Kyvos tools are connected - kyvos_get_insights when it is available, otherwise the business context graph, semantic model, query and document tools. Use when the user says "surprise me", "show me something interesting", "what am I missing in <area>?" or "find hidden patterns".
argument-hint: "[area, time range or semantic model]"
---

# Discover

Find a few insights the user would not have thought to look for. Each must be backed by numbers and meet a concrete rule. The skill works in two steps:

1. Learn what matters in the area.
2. Test only that.

It never scans every KPI or the whole dataset.

## Who the questions are for

In this skill, "asking a question" means calling a Kyvos tool: `kyvos_get_insights`, `kyvos_get_semantic_model`, `kyvos_lookup_business_context_graph`, `kyvos_execute_query` or `kyvos_search_docs`. These questions are not put to the user.

Ask the user something only when you cannot go on without them, for example when several models could fit and the request names none.

## How far to go

There is no fixed number of questions. Let the request decide: a narrow area needs a few, a broad one more.

- **Parallel:** independent questions, such as tests on different KPIs or segments, can be sent at the same time.
- **Lookups:** graph and document lookups are cheap. Use them whenever they help.
- **Stop:** once you have two or three insights that are solid, surprising and useful. More questions should not go into polishing a list that is already good.
- **Also stop:** when new questions keep confirming what is already known. Say so rather than digging on.

## Start

1. **Scope:** take the area, model and period from the request. With no period, use the default the AI space gives. If it gives none, use the last six months.
2. **Read the AI space** with `kyvos_get_aispace`. Anything its business context already states is known, not a discovery.
3. **Choose the flow from the connected tools:**
   - **`kyvos_get_insights` is connected:** Kyvos answers each question end to end. Follow *With kyvos_get_insights*.
   - **`kyvos_execute_query` is connected:** you orchestrate the separate tools. Follow *With the separate tools*.

## The tests

Whichever tools you have, a finding counts only when it meets one of these rules:

| Test | Counts as a finding when |
|---|---|
| **Relationship break** | A relationship the business expects does not hold in a segment. The expectation must come from the graph or the business context. Example: discounts rose more than 10% while orders fell. |
| **Hidden high-value segment** | A segment's volume is below average while its value per unit is at least 1.5 times the average. |
| **Concentration risk** | The top three members hold more than 60% of a KPI's total. |
| **Outside its own history** | A KPI in the current period is above the highest or below the lowest value of the previous six periods. |
| **Mix reversal** | The total moves one way while most segments move the other (Simpson's paradox). |
| **Stated target missed** | A document or the business context states a numeric target for this exact KPI, and the measured value is on the wrong side of it. Quote the source and the value. Without a stated number there is no target finding; use *Outside its own history* instead. |

Choose the tests that fit what you learned about the area.

## With kyvos_get_insights

`kyvos_get_insights` turns a plain-language question into a query, runs it, and returns the result.

- Set `output_mode` to `both`, so every answer comes with its data and the user can see the numbers right away.
- Put the period, the filters and the numbers each test needs into the question.
- Never ask the same thing twice in other words.

### Learn what matters

Ask a broad question for the area, built from the AI space's business context. For example: "Give an overview of <area> for <period> by <main segment>, with the main KPIs and how each changed from the previous period."

The KPIs and segments the answer highlights are what you test.

### Test

Turn each chosen test into a question that asks for the numbers its rule needs. For example:

- "Which three stores account for the most <KPI> in <period>, and what share of the total do they hold?"
- "Show <KPI> for each of the last seven months."

Questions for different tests are independent, so send them in parallel. Judge each rule from the numbers in the answer. If an answer gives no numbers, the test is not met.

## With the separate tools

You are the orchestrator. Each tool's description says when to use it; this section says how to chain them for discovery.

Two choices come from the `kyvos_get_aispace` response:

- **Graph or no graph.** If it lists `Lookup Business Context Graph` and has a `business_context_graph` entry that fits the area, follow *Graph available*. Otherwise follow *No graph*.
- **Documents.** Use `kyvos_search_docs` with any listed document whose purpose covers targets or thresholds. It is the source for the *Stated target missed* test.

Before the first query, call `kyvos_get_semantic_model` for each model in scope. It returns the columns, measures and hierarchies, and the query rules `kyvos_execute_query` expects. Write every query from that response, never from guessed names.

Two rules for queries:

- Never join two semantic models in SQL. Query each one separately.
- If a query fails, fix it from the error and run it again. If it keeps failing, skip that test and carry on.

### Learn what matters

#### Graph available

Ask the graph a business question about the area, for example "What most affects store profit?" or "What drives waste cost?". The answer summarises the factors that matter most and how they relate.

- Keep each question to one KPI or one area. Never pack several into one question.
- Ask again whenever an answer leaves a gap, for example a factor it named but did not explain.

From the answers, note:

- **Factors:** the KPIs and segments the graph says matter most. Test these first.
- **Expected relationships:** how the graph says the factors move together. These feed the *Relationship break* test.

#### No graph

Learn what matters from the AI space and the semantic model instead:

- **Factors:** the KPIs and dimensions that the business context and its sample questions name for this area, matched to the columns `kyvos_get_semantic_model` returned.
- **Expected relationships:** only those the business context states, or that follow from how a KPI is defined (profit is revenue minus cost). Do not invent expectations.

Then query the main KPIs by period, to see the grain, how much history there is and the overall trend.

### Test

- **Combine tests** when one query can serve several. For example, one query of a KPI by store and by period covers concentration, history and mix.
- **Run in parallel:** independent queries can go at the same time.
- **Stated target missed:** ask the target document for this KPI's threshold. Run the test only if the answer gives a number.

## Keep the best ones

Score each finding on four things:

- how big it is,
- its business impact,
- how surprising it is,
- whether the user can act on it.

Drop:

- anything the business context already states,
- anything driven by one extreme value,
- data quality problems that look like insights, such as nulls distorting an average.

Check each remaining finding once: does it still hold when the period shifts by one? Drop any that fails, but note why. Findings that looked interesting and then failed a check go in *Also checked*.

## Outcomes

Every run ends in one of these. Say plainly which one it is.

| Outcome | What to tell the user |
|---|---|
| **Insights found** | The two or three insights, presented as below. |
| **Only weak signals** | The findings that came close to a rule but did not meet it, labelled as weak, and where a stronger signal might be. |
| **Nothing surprising** | The area looks stable and as the business expects. Show the evidence, and suggest a wider period or another area. |
| **Not enough history** | The period is too short for the history and trend tests. Say which tests ran and which could not. |
| **No data** | The area, filters or period return nothing. Say which, and suggest the nearest thing that does have data. |
| **Blocked** | A tool kept failing. Show the error and what was found before it. |

## Present

The reader is a business user. They want the insights, the proof and the ideas they suggest, readable in under a minute. They do not want the mechanics. Use the AI space's summary context and the model's summary instructions when they give a format. Within that format, or by default, use this layout:

```markdown
## 2 things worth a look: Jul–Sep 2026
Sales were flat on the quarter before ($62.5M, +0.0%); profit fell 1.6% to $10.6M.

**At a glance**
- **Premium Electronics discounts are almost 3× the policy cap:** 14.2% against a 6% ceiling, about $1.4M over.
- **One cell explains the whole profit drop:** Premium Electronics fell $197K; the rest of the business grew.
Both point at Premium Electronics, so one pricing review covers them.

### 1. Premium Electronics discounts are almost 3× the policy cap
Premium Electronics ran a 14.2% discount rate all quarter. The pricing policy caps it at 6% for a full quarter, and July–September is not a clearance period.

| Premium Electronics | Q1 | Q2 | Q3 |
|---|---:|---:|---:|
| Discount rate | 9.8% | 12.0% | 14.2% |
| Sales | ... | ... | $17.1M |

**Why it matters:** the $1.4M over the cap is more than the cell's $1.65M profit, and the graph says Premium buyers don't respond to discounts.
*Breaks the discount policy · High confidence · Chart: monthly discount rate with the cap drawn on it*

### 2. ...

**Also checked, didn't hold up**
- September sales dipped below the prior six months, but February was lower still, so it's not a sustained break.

*Based on: Sales Analysis model · retail context graph · Enterprise Discount & Markdown Policy*
```

### Writing rules

- **At a glance first.** Open with one line of context, then one bullet per insight with its key number. If the insights share a root cause, say so in one line. A reader who stops here should have the whole story.
- **Titles state the finding.** Write "Premium Electronics discounts are almost 3× the policy cap", not "Markdown analysis". Use the same title in the bullet and the section.
- **Two sentences, then proof.** Each insight opens with at most two sentences: what happened, and the comparison that makes it unusual. Then comes one small table with only the rows that prove it. Do not restate the finding under a separate "Evidence" heading.
- **Why it matters.** One sentence on the business impact, and the idea it suggests.
- **One footer line per insight.** The test in plain words ("Breaks the discount policy", "Three stores carry most of profit"), the confidence (low, medium or high, based on data volume and the check), and one suggested chart.
- **Also checked.** List the patterns that looked interesting but failed a check, one line each with the reason. This shows the scan was thorough without padding the insights.
- **Readable labels.** Write periods as dates or quarters people use ("Jul–Sep 2026", "Q3"), not internal codes. Use business names for columns and measures.
- **Numbers:**
  - Round money in text ($62.5M, $197K).
  - Show the sign on every change, and write rate changes in percentage points (pp).
  - In the *At a glance* bullets, bold only the insight titles. Do not bold numbers in the prose.
- **No mechanics.** Do not show SQL, graph questions, tool names or query counts. Cite documents by their title in the *Based on* line, not inside the prose.
- **Charts on request.** Suggest a chart in the footer line. Build one only when the user asks.

If the user asks how a number was produced, then show the query or question behind it.
