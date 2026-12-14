---
title: "Don&#x27;t let infrastructure slow down your agent build"
url: https://claude.com/resources/articles/dont-let-infrastructure-slow-down-your-agent-build
slug: dont-let-infrastructure-slow-down-your-agent-build
fetched: 2026-12-14 15:13 UTC
---

# Don&#x27;t let infrastructure slow down your agent build

> Source: https://claude.com/resources/articles/dont-let-infrastructure-slow-down-your-agent-build

> What to request before you build an enterprise AI agent: backend access, test data, an MCP gateway, an agent runtime, observability, and an evaluation harness.


# Don't let infrastructure slow down your agent build

Enterprise agent projects are rarely delayed because the agent is too hard to build. More often, they are blocked on data, access, and infrastructure.

-

Category Best practices

-

Product Claude Platform

-

Author Alexander Bricken

-

Date December 14, 2026

-

Reading time 20 min

-

ShareCopy link

In our Notes from the Field series, Anthropic forward deployed engineers and technical deployment leads share best practices from real customer deployments.

An agent is production-ready when it reaches systems through one governed route, records a transcript of every run, and has quality eval results on realistic business data.

In our experience, the agent itself is rarely what slows a project down. The delays come from the infrastructure around it, which usually belongs to several different teams. We learned this the hard way: when we started building agents, we ran into the same coordination problems and didn't know what to ask for either. It's still the pattern we see most often.

When we asked 15 of our forward deployed engineers about their recent deployments, 14 said the infrastructure the agent needed wasn't in place when work began. On one project, data access took about five months; on another, production MCP servers took about two.

You can see this issue reflected in the types of agents that get built as well. Earlier this year we analyzed nearly a million tool calls made by agents on our public API. Almost half were for software engineering. Finance, sales, and customer service were each only a few percent.

We think part of the reason is that software teams already have what an agent needs: code it can read, a place to run, and tests that show whether the work is right. Most teams in an enterprise don't start with these.

The challenge is that often each requirement (expert knowledge, production data, access to internal systems, etc.) depends on another team, which creates organizational delays. This creates cumulative delays, ultimately adding months to the overall time to bring an agent to production.

In this post, we describe the main pieces of infrastructure an enterprise needs and how teams can gather them so they don't discover what's missing on the first eval run.

## Sample project

Throughout this post we follow a hypothetical agent helping the accounts payable team at a manufacturer. It investigates invoice exceptions, which are supplier invoices that don't match the purchase order or the goods receipt behind them.

For each exception, it reads all three documents, looks up the supplier's contract terms, decides on a cause (a missing receipt, a freight charge, a duplicate invoice), and proposes a resolution.

Figure 2. A single call can be tested by comparing its output with an expected one. A workflow follows a path set in code, so each step can be tested the same way. An agent acts on systems over many steps, so a test needs tools to call, data behind those tools, and a way to check what changed.

## The production-ready stack

A production-ready agent (and your evals) depends on the following pieces of infrastructure.

- Backend access and capacity give the agent a way to call your systems through APIs without overloading them.
- A test case schema and data intake let experts contribute the first test cases right away. Frozen copies of real data then add realistic inputs and expected outputs in the same schema.
- An MCP gateway gives the agent one governed way to reach systems, and decides whether a call goes to a frozen copy or to production.
- An agent runtime runs your agent at scale, the same way in evals and in production.
- An observability platform keeps every transcript, recorded with the versions that produced it, and lets experts read them and say what went wrong. This can be used during evaluations or in production.
- An evaluation harness runs every task through the agent, grades the results, and reports a score. It can also gate each release and score the agent in shadow mode, where it runs alongside the human process without making real decisions.
- An agent release CI/CD pipeline runs newly tagged versions of your agent against regression eval sets prior to release, only promoting agents that pass the thresholds you're comfortable with.

Security, governance, and compliance requirements also apply. We don't cover them in depth in this article, because most enterprises settle them when they first adopt Claude, not when they build a particular agent.

Figure 3. The production-ready stack. Closed cases from the frozen copy load into the test case schema beside the ones experts wrote (1). The evaluation harness takes the test cases and an agent config (2) and starts trials in the runtime (3). The agent's tool calls go through the gateway to the frozen copy (4). Transcripts are stored in the observability platform (5), experts review them there (6), and their new test cases and rule fixes go into the next run (7). Backend access and capacity apply to the live systems on the production route.

Note

### Ways to build

This guide is for teams that have chosen a custom build, usually because they want to write and run the agent loop themselves. If you use Claude Managed Agents, the loop and several of these components are run for you, with sandboxes on your own infrastructure if you self-host, but backend access, test cases and expert review are still yours to line up.

## What each component does and what happens without it

### 1. Backend access and capacity

Without API access to a system, the agent has no tool to call in a production environment. Exposing that access is the system owner's work, and it can take months depending on the organization.

In our experience, capacity is a frequently overlooked issue. This is because most internal systems are built for humans and haven't been exposed via APIs. The servers are rate limited, so a human clicking is usually fine, but the limit isn't set to support multiple concurrent agent tool calls.

Pro tip

We recommend talking to each system owner to understand connectivity and rate limits, estimating the agent's peak load, and running a load test before the first production run.

### 2. A test case schema and data intake

Before any production launch, you need to evaluate the agent. You gain confidence in it by running evals on realistic data, through the same gateway and runtime it will use in production. Evals also give you a set of target outcomes and a bar to build against as you iterate on your agent's specification in a process known as "hillclimbing."

We cover many of the best practices and mechanics of agent evals in Demystifying evals for AI agents, so here we will focus on the main dependency, which in this case is expert judgment.

A common challenge here is that experts can rarely put years of career judgment into words on request. In our example, if we ask the accounts payable team to immediately document all of their accounts payable knowledge, they would definitely struggle. What a team like this can do, though, is look at a specific exception, read what the agent concluded, and say "that's wrong, a small overage from this supplier is always the freight surcharge."

Pro tip

We've found that showing experts real examples is the most reliable way to turn what they know into rules the agent follows. Until real evals run, that process has not started.

When AI applications were simpler, test cases were easy to write. Demystifying evals for AI agents says that 20 to 50 simple tasks drawn from real failures is a great start. That still holds.

But as models have improved, production agents have become more complex, and so have their test cases. An expert can't write a strong test case without realistic data to base it on, and that data is often unavailable. A representative sample of the process is hard to assemble, and your operations team has to label cases by hand. That work competes with running the business, so it gets postponed, and the agent you built waits to be evaluated.

When collecting data, you need to agree on a schema with your experts. A schema improvised for the first five test cases often has to be redone later. Then give the team an approved channel to submit test cases in that format. Make sure the tests from historical data and handwritten expert test cases conform to one coherent test set.

This often means discovering the process the business already uses to record its inputs and outputs. For example, in accounts payable, an exception arrives, a person investigates it, and the resolution they choose is saved in the same system. Every closed case is a worked example, so the test set grows from a few handwritten test cases to a representative sample without a redesign.

This can be hard in practice, especially with large data volumes and PII. We recommend starting with only the tables your process reads and writes and agreeing with data owners on how often to copy them and who can see them.

Often, you must work with engineering teams to set up staging or UAT environments that automatically create time-stamped replicas of backend data needed for eval creation. On one FDE engagement, the eval data held customer PII, so we agreed to only work with it inside the customer's network.

The data is then labeled and transformed into eval examples according to the pre-defined schemas, often with input and feedback from subject matter experts. When you run the agent on these examples, hide each case's resolution and anything recorded after it, so the agent can't look up the answer.

Figure 4. Every closed case already holds an input and a human decision. A frozen copy captures both, so ground truth exists before the agent does. Without one, the operations team has to recreate it by hand.

### 3. An MCP gateway

An agent reaches your systems through MCP servers. Without an MCP gateway, every system is a separate integration with a separate approval. This can slow processes down as agents scale. You also have no single place to control which data the agent can reach, so moving it from historical data in evals to live data in production means reconfiguring each connection separately.

In the worked example, our invoice agent needs to call three MCP servers:

- Purchasing: purchase orders and goods receipts
- Invoices: invoice lines and payment status
- Supplier master: supplier details and contract terms

Connected directly, each one needs its own credential, its own security review, and its own audit log.

A gateway puts one authenticated endpoint in front of all of them. Give the agent one URL and a separate credential for each environment, and let the gateway check identity, authorize each tool, log every call, and pick the route based on that credential. Keep each credential in your company's secrets vault, so the runtime fetches it at start and it is never written into the agent's code or config.

The same gateway can serve every AI tool in the company, such as Claude.ai, so the work benefits far more than this one agent. Having a gateway also gives you a single point that every tool call passes through, so you can record each call and its response there and add them to your logs and transcripts.

Figure 5. The agent makes the same tool call in both environments. The gateway routes calls, but the tools behind it decide how well the agent works. Writing effective tools for agents covers this in detail.

### 4. An agent runtime

The first version of an agent usually runs on an engineer's laptop. That works for a demo. For the invoice agent, 100 test cases with five trials each is already 500 runs.

Without a shared runtime, a few hundred runs in sequence are too slow, state is hard to maintain between errors, and nobody else can reproduce the result. The score also means less, because the environment you tested is not the one you deploy.

A runtime allows you to pin the harness, package it in a container, and set a network policy with resource limits. In most enterprises, that policy sends the runtime's outbound traffic through the company's egress proxy, which has to allow each host the agent calls. This is where your evaluation and production agent should run. Claude Managed Agents is one option if you don't want to build it yourself.

### 5. An observability platform

Without an observability platform, you can't explain an eval or production failure, which means you can't fix it either.

Every agent run produces a transcript: each tool call the agent made, what came back, and what it decided next. An observability platform provides a schema for processing agent transcripts across your business. Each transcript can be written to durable and searchable storage, alongside the test case or ID associated with real data and the versions of everything that produced it. When you notice a disagreement in results, you can open the transcript and debug the agent behind it.

It is also where experts review the agent's work. Engineers can't judge whether an exception was resolved correctly, and experts won't read raw JSON.

Pro tip

Show an expert one test case, the agent's answer, the expected answer, and the transcript on a single page, and let them mark it right or wrong and say why. How fast an agent improves depends on how easily an expert can trace a failed test case to the business logic that caused it.

In many of our FDE engagements, an observability platform has helped us catch problems that would otherwise have been missed, because it lets us drill down into the specific problem the agent is facing as quickly as possible.

On one engagement, the agent was getting cases wrong, and its summaries only said that some of the data wasn't available. The traces showed that the tool fetching that data was failing on every call because an input key needed to be trimmed. We fixed it with one line of code.

Figure 6. A mock of an observability platform. Each run has a score. An expert opens a run, picks a failed test case, reads the transcript and the agent's reasoning down to the step that went wrong, and leaves a verdict and a comment.

Transcripts also make self-improving loops possible, and many of the agents we deploy use one. To accomplish this, a second agent looks for common failure modes across many transcripts and turns the most important ones into evals. It then hillclimbs on those evals by adjusting the first agent or its architecture. Keep some evals out of this loop as a holdout set, so you can tell whether the agent is improving or overfitting. Automating eval design and hillclimbing with Claude shows how to set this up with Claude Code.

Figure 7. A self-improving loop. A second agent reads transcripts from the observability platform, turns common failures into evals, and uses those evals to improve the first agent.

The observability platform also needs approvals of its own. Transcripts contain whatever the agent read, so compliance will want to decide where they are stored, who can open them, and how long they are kept. The review page shows the same records, so it has to be hosted inside your network, with single sign-on and a deployment approval.

### 6. An evaluation harness

An evaluation harness runs your test cases against the agent and scores the results in a scalable way.

Without it, an eval is an engineer running tasks by hand and pasting answers into a spreadsheet. That fails at scale, and runs stop being comparable because each one was done slightly differently.

The evaluation harness loads each test case and starts a trial on the agent runtime. When the agent finishes, the harness runs the graders and writes the results to the observability platform. During an eval, the agent's changes are saved to a log instead of your real systems, and the graders check that log. You should be able to do all of this with one command.

We recommend building the harness on synthetic data in parallel with work on the rest of the stack. After launch, you can reuse it as a regression test whenever you change the model, the prompt, or a tool.

It's also worth sampling production runs and turning new failures into test cases. This will give you new samples to grow your test set. Equally, the evals need maintenance in order to give a high-quality signal. When the business process changes, we recommend refreshing the frozen copy and the test cases. Experts should also check regularly that the graders still score in the correct way.

## What to request in week one

RequestWhat to ask forWho usually owns itWhat can slow it down

Production data accessRead-only access to workstream input and output data sourcesBusiness unit IT or central platform infrastructure teamsApprovals and sign-offs from requisite teams

Backend access and capacityAPI access to each live system the agent will call, its connection and rate limits, and a replica to load test with bursts and retries before the first production runSystem ownersExposing an API, provisioning the replica

Test case schema and data intakeAn agreed schema for test inputs and expected answers, and 5 test cases written by expertsBusiness sponsor, experts, data governance, system ownersExpert availability, data access sign-off

MCP gatewayOne endpoint for all systems, with a separate service identity and route for evals and for productionPlatform, securityDesigning authentication, opening a network path to private systems

Agent runtimeA place to run the agent (usually a sandboxed container), plus the agent harness and the infrastructure that starts and manages runsPlatform, securitySecurity review of the sandbox and its outbound network access

Observability platformApproved storage for transcripts, a policy on who can see them and how long they're kept, and a place to host the platformCompliance, platformDeciding how sensitive the transcripts are, getting approval to deploy

Evaluation harnessA named engineer with time to build the runner and the first gradersThe team building the agentLack of dedicated engineering bandwidth

Security and compliance requirementsA written list of the information security, privacy, and audit requirements for the agent and each component, before design startsSecurity, compliance, auditRequirements spread across several teams

A few questions tell you quickly how far from production-ready you are:

- Can the agent read realistic data today without touching prod (in an eval environment)? Can it retrieve production data?
- If you run the same test case twice, a week apart, will the inputs be identical?
- Does switching from eval to production require any change to the agent itself?
- Can someone other than the agent's author start a full run of an evaluation?
- Is there an approved place to deploy the agent, with its network policy reviewed?
- For a failed test case from last week, can you open the transcript and name the agent version that produced it?
- Do your experts know how many test cases to write, in what format, and by when?
- Do you have the security and compliance requirements in writing?
- Do you know how much agent traffic each live system can handle?

It helps to agree on the ownership of these outcomes. We suggest a simple split: the team building the agent owns the evaluation harness and the observability platform. System owners own the MCP servers in front of their systems and the capacity behind them. Security and data governance own access and retention. The business owns the test set and the expert time to review results.

We also recommend asking information security, privacy, and auditing teams for their requirements before you start production-grade building.

## When you don't need all of this

It won't always be critical to set up the infrastructure described above. Here are some examples of where you might not ask for everything up front.

- You're still deciding whether the use case is worth it. Build the prototype on mock data and show it as quickly as possible. Claude is very good at working backwards from prototypes, so we generally recommend doing this in all instances. Additionally, a live demo that looks real will persuade your teams more than any architecture diagram.
- The task is a single model call with no tools. A spreadsheet of inputs and expected outputs and a short script are enough. There is no environment to isolate.
- The agent only reads static documents. If the agent is doing something over static data, we recommend using one of our agentic products, like Claude Code.
- You're looking for an early win. You can achieve a lot with scheduled tasks in Claude.ai or other simple workflows/agents. You don't need all of this infrastructure if you're looking for quick results and the security and compliance risks are low.

We recommend prioritizing value over building a holistic system that covers all use cases. On one recent engagement, a customer asked us for help with agent platform infrastructure. We agreed with them to pick a few real agent use cases first, and to use those to decide and validate the platform work.

To learn more, we recommend you:

- Read Demystifying evals for AI agents for how to design tasks and graders.
- Read Automating eval design and hillclimbing with Claude for how to build evals and improve your agent against them.
- Read Building agents that reach production systems with MCP for how to connect agents to internal systems.
- Read Scaling Managed Agents if you would rather not operate the runtime yourself.

## Acknowledgements

Written by Alexander Bricken. I'm grateful for contributions from Alex Paris, Mikaela Grace, Tobias Harrison, Michael Segner, and Willem Pienaar. This work reflects the collective efforts of our Applied AI and Forward Deployed Engineering teams at Anthropic.

## Related articles

Explore more product news and best practices for teams building with Claude.

Article Dec 11, 2026

### Giving defenders the advantage in the AI transition

Anthropic Cybersecurity Lead Michael Moore shares steps security teams can take now to defend against AI-enabled attacks, and why he thinks AI will favor defenders in the long run.

Claude Enterprise

Article Dec 8, 2026

### Our PRs doubled every 45 days. Here's how code review kept up.

How we decide which changes need a human reviewer: across the Claude Code CLI and the Claude apps, reverts fell by about two thirds while we landed more than seven times as many changes.

Claude Code

(opens in new tab)

Article Dec 8, 2026

### Unhobbling agent harnesses

Common harness anti-patterns that hobble frontier models, and two commands in the claude-api skill, harness-audit and prompt-audit, to help you find and fix them.

Claude Platform Claude Code

(opens in new tab)

Article Dec 7, 2026

### How Anthropic's engineers turn ideas into AI agents

The process our forward deployed engineers use to get agents through use case intake, design, evals, and sign-off, and into production in large enterprises.

Claude Platform
