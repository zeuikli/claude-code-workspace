---
title: "How six teams evaluate new models"
url: https://claude.com/resources/articles/how-teams-evaluate-new-models
slug: how-teams-evaluate-new-models
fetched: 2026-12-18 06:11 UTC
---

# How six teams evaluate new models

> Source: https://claude.com/resources/articles/how-teams-evaluate-new-models

> Real teams share best practices on building evals from real work and finding the right balance between quality and cost.


# How to evaluate new models: four best practices from six teams

Optiver, Rogo, Deloitte, Walleye Capital, Factory, and Box on building evals from real work and finding the right balance between quality and cost.

-

Category Best practices

-

Author Sara Mote

-

Date December 17, 2026

-

Reading time 12 min

-

ShareCopy link

Public benchmarks are a useful starting place for understanding model capabilities. But as we noted when introducing Claude Opus 5.5 (opens in new tab), at today’s capability levels, benchmark margins alone can’t tell the whole story. Advanced models are starting to saturate many benchmarks. On a subset of SWE-bench Pro, for example, Claude Opus 5.5 solved 89.9% of tasks and Claude Fable 5.2 solved 93%. (opens in new tab) And sometimes these small gaps are due to infrastructure noise (opens in new tab), not performance.

Our guide to evals for AI agents (opens in new tab) covers the mechanics of graders, trials, and pass rates. But to learn what evals look like in practice, we looked at how six teams (a trading firm, a hedge fund, a consultancy, and three software companies) test new models against the work they actually do.

These teams build evals from real work, run every effort setting, score speed, cost, and consistency next to accuracy, and keep checking the eval itself. Here's how they do it, and what you can borrow.

## 1. Build your eval from real work

To understand how a model will perform on your work, build your eval with real-world tasks and grade against the standard your own people are expected to meet. Rogo and Walleye Capital design their evals this way by creating tasks, reference answers, and rubrics with domain experts who actually do the work.

### Rogo: hold the model to the same bar as analysts

Rogo operates an AI platform for investment banks, private equity firms, and other financial firms.

Public finance benchmarks usually test a sub-skill or a final number with the source text handed to the model. “Finance holds its people to a higher bar,” said Alex Wang, Applied AI at Rogo. “Judgment in finance is exercised even before the core analysis begins, from determining the appropriate sources, whether filings, transcripts or market data, to reconciling the nuances specific to each company or transaction.”

To replicate financial work, Rogo built BigFinance Bench, with 928 open-ended research tasks written by finance professionals. The tasks cover valuation, comparables, M&A, earnings quality, and screening. In Rogo’s evals, models work open-book with tools, just like someone in finance would.

Across the benchmark, Rogo developed 15,656 individual grading criteria, authored by 52 finance professionals and independently audited by 12 senior reviewers. Each task has an average of 17 weighted criteria that assess the quality of the underlying research, the application of financial concepts, and the rigor of the analysis, rather than simply the accuracy of the final answer. By scoring each step, Rogo gets a clearer picture of a model’s actual performance.

"A wrong answer with a clean derivation gets fixed in a minute, while a right answer with no derivation cannot be trusted and so cannot be used," Wang said.

### Walleye Capital: test where the work happens

Hedge fund Walleye Capital builds its evals on the same kind of tasks its researchers work on, in the same environment they use. "Public benchmarks can't tell us much here, because they don't run against our data, our code, or our conventions," said Frank Corrao, Head of Central Equity Quant Research Engineering at Walleye Capital.

Tasks range from routine data analysis to alpha modeling and portfolio optimization. The agent works in a real checkout of Walleye's code, with access to real market data.

The evals help Walleye’s team understand where in the workflow they can rely on a model, and where a person still needs to be more closely involved. They also help Walleye determine how the instructions, tools, and harness around the model should improve.

## 2. Re-test every effort level when a new model lands

When a new model lands, you’ll want to revisit your effort settings, which determine how much a model reasons, checks, and explores before it answers. More effort often equals more tokens, so finding the right default setting for your work is how you balance quality and cost.

Optiver, Deloitte, and Factory each found that a new model at a lower effort setting matched or beat an earlier model at a higher effort. (We’ve written extensively on how to choose model and effort settings (opens in new tab)).

### Optiver: same accuracy, half the reasoning budget

Among other evals, global trading firm Optiver tests new models on the exam it gives trading interns: 88 questions covering market mechanics, derivatives pricing, and risk and hedging. Optiver gave each model the full exam five times at each effort level, from low to extra-high, without tools.

        Effort
        Claude Opus 5.5
        Claude Opus 5

Low74.3%68.4%

Medium75.7%72.0%

High75.9%73.4%

Extra-high76.8%75.0%

Results from Optiver’s internal testing on Opus models, September 2026

When comparing Opus models, Optiver found that Opus 5.5 at medium effort scored 75.7%, against 75.0% for Opus 5 at extra-high effort, and Opus 5.5 used 53% fewer output tokens. The new model matched the old model’s extra-high score at a lower effort setting, for about half the reasoning budget.

On Optiver’s agentic coding suite, where results vary more from run to run, Opus 5.5 also did more with less at the same setting. Both models ran at high effort, and Opus 5.5 matched Opus 5’s judged quality with 31% fewer agent turns and 21% fewer output tokens.

### Deloitte: find the lowest setting that holds up

Deloitte tests Opus 5.5 on two kinds of work its consultants do regularly. One is reviewing code for bugs. The other is analyzing a business problem and recommending what to do. For each task, Deloitte sets a quality standard and finds the lowest effort setting that consistently meets it. “We look at the average, but we also look at what the model got wrong. One missed bug or one bad calculation can matter,” said Carl Bennett, CIO of Deloitte Consulting LLP.

In code review, Opus 5.5 caught 72% of known bugs at its lowest effort setting, compared with 56% for Opus 5 at high effort. For business analysis, Deloitte asks three questions:

- Are the calculations right?
- Is it clear what the evidence shows and what the model assumed?
- Does the analysis support the recommendation?

Opus 5.5 met that standard at low effort on many of the tasks Deloitte tested. Deloitte runs the evaluation again for each new type of work.

Deloitte also counts the time people spend reviewing and correcting the work. “If we pay less for an answer but have to run it again or spend more time fixing it, the job can still cost us more,” Bennett said.

### Factory: the payoff is a new default

For Factory, which builds AI coding agents for the enterprise, the effort setting affects what customers pay and how long they wait. "We default to the reasoning level that best balances cost and results," said Zimu Li, Member of Technical Staff at Factory.

While that’s historically been a high effort setting, Factory found that Opus 5.5 on medium matched Opus 5 at high on internal evals, while using 20 to 25% fewer output tokens, making it the first Anthropic model Factory would default to at medium effort.

## 3. Score more than pass or fail

Choosing the right effort level means finding the right balance between quality and cost, so scoring has to go beyond simple pass or fail rates. Box and Deloitte measure factors like how long models take, what their work cost, the repeatability of their results, and what went wrong along the way.

### Box: repeated runs reveal consistency

In its model evaluations, Box, an Intelligent Content Management platform, grades the deliverables produced by AI agents using expert-built test cases, not actual customer content.

An expert writes a rubric of weighted criteria for each task, including traps that penalize a model for confidently stating something the documents don’t support. On the same run, Box tracks tokens, cost, time to finish, and tools called. Box also measures consistency across repeated runs, because customers tend to run the same task across every contract or invoice.

"One run tells you what a model can do, repeated runs tell you what it will do," said Yashodha Bhavnani, VP of AI Products at Box. "Inconsistency doesn't just cost you the bad deliverable; it costs you the ability to trust the good ones."

In Box's evaluations, Opus 5.5 used a third of the tokens Opus 5 did to achieve the same level of quality.

### Deloitte: count misses and false alarms together

When evaluating code review, Deloitte builds cases with known defects so it can see which bugs a model catches, which it misses, and how often it flags an issue that doesn’t really exist.

"If you measure only bugs caught, you can reward a model for raising every possible concern. If you measure only false alarms, a model that says very little can look good while missing important defects," Bennett said.

Deloitte found that Opus 5.5 caught more of the known bugs while giving reviewers less noise to work through.

## 4. Check the eval, not just the model

An eval needs upkeep like any other tool. Reading how models handle your hardest tasks shows whether the eval still measures what you built it to measure, and when it’s time to raise the bar.

### Optiver: a pitfall no earlier model caught

Optiver’s market-data evaluation gives models trade messages from several data feeds and asks which are worth combining. The messages carry nanosecond timestamps that must be analyzed without losing precision. Humans and models alike often convert those timestamps to standard floating-point data types, which rounds them and distorts the downstream analysis with a timing pattern that isn’t real.

Opus 5.5 noticed that its first calculation produced an unusually regular pattern. It checked the original timestamps, found the rounding, and reran the comparison at full precision. It earned 96.3% of available marks against 93.2% for Opus 5, using 39% fewer output tokens, and ranked first of the eight models Optiver tested.

“We knew that it was a specific item that no prior model had picked up on during any eval, so it was interesting and exciting to see a model find it and handle it correctly,” said Rohan Mirchandani, Senior AI Engineer at Optiver.

That pitfall was one of the last things models consistently failed in its analysis eval, so that benchmark is now near saturation. Optiver plans to build a harder eval in the same domain.

### Rogo: retire what every model passes

Rogo works the same way, adding tasks that prove each new capability its product gains and retiring the ones every model now passes. "Treat the eval as a product, not a one-time report," Wang said.

## A checklist for your next model eval

Looking across these teams, the same best practices keep showing up:

- Start from the inputs and standards of the real work.
- Sweep every effort level, set a default, and revisit with each new model.
- Score more than the task pass rate, including latency, cost, and variance.
- Retire tasks and build harder ones as your eval nears saturation.

"Evals should be an obsession for any company that builds AI," said Rogo’s Alex Wang.

To build your first eval suite, watch our on-demand session, Evals for AI agents (opens in new tab).

Article

Demystifying evals for AI agents
Read more (opens in new tab)
