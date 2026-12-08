---
title: "How Anthropic&#x27;s engineers turn ideas into AI agents"
url: https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents
slug: how-anthropics-engineers-turn-ideas-into-ai-agents
fetched: 2026-12-08 11:37 UTC
---

# How Anthropic&#x27;s engineers turn ideas into AI agents

> Source: https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents

> The process our forward deployed engineers use to get agents through use case intake, design, evals, and sign-off, and into production in large enterprises.


# How Anthropic's engineers turn ideas into AI agents

The process our forward deployed engineers use to get agents through use case intake, design, evals, and sign-off, and into production in large enterprises.

-

CategoryBest practices

-

ProductClaude Platform

-

AuthorAbby Sticha

-

DateDecember 7, 2026

-

Reading time28 min

-

ShareCopy link

In our Notes from the Field series, Anthropic forward deployed engineers and technical deployment leads share best practices from real customer deployments. In this article, we share the process we run with customers to take a single agent from an idea to production. Our goal is to enable enterprises to run this process with their own technical and business teams.

Today, an enterprise team can build a working agent prototype in days. In our experience, getting that prototype into production takes much longer, especially in regulated industries, and most of that time goes to the work around the agent rather than the agent itself. For example, the working team needs:

- Access to the systems the agent reads from and writes to;
- Time from subject matter experts to review whether its outputs are right; and
- Sign-off from the risk and compliance stakeholders who own the outcome if something goes wrong.

Without a clear methodology, that path can feel daunting.

Stakeholder groups across the organization often have different expectations of what the agent needs to do and what evidence they need before it goes live. As a result, the working team tends to face repeated setbacks as issues surface late. These include gaps in data access, a moving acceptance bar, and a first security review the week before go-live. A repeatable playbook lets the team anticipate those steps and keep momentum toward production.

Building agents is a new discipline, and many enterprises are still building this operational muscle. The goal of this post is to share the playbook our forward deployed engineering (FDE) team built, so that enterprise teams have a clear set of steps from idea to production.

The methodology has five phases and 13 steps. The phases are:

- Phase 1: Prioritize the use case: decide whether the work is agent-shaped, whether it is worth building, and whether the organization is ready to build it.
- Phase 2: Discover and design: run discovery on how the work is done today. Design the agent architecture, the agent platform, and the acceptance criteria.
- Phase 3: Build, evaluate, and prove it in production: build an agent prototype, create the evals, and hillclimb the agent against them. Set up production and run the agent in production shadow mode alongside the team that does the work today.
- Phase 4: Go live: make the go/no-go decision based on the evidence and finalize go-live sign-off.
- Phase 5: Sustain: roll the agent out, reduce human review as it earns trust, and name an owner who keeps measuring it.

Figure 1: The build loop, from idea to go-live and ongoing maintenance.

## Phase 1: Prioritize

Before prioritizing use cases, a company needs to define its AI strategy and its expected place in the AI ecosystem. Successful agent programs start with a clear ambition and alignment between company leadership and the transformation office: how far and how fast do you want to go, and how will you prepare your organization for that type of transformation?

Your ambition shapes the use cases you prioritize and how close to the frontier they are. Your pace shapes your approach: you can transform the organization piece by piece, run transformation in multiple places at once, or even spin up a mirror of the organization, built from the ground up in an AI-native way.

In this article, we focus mostly on what happens after ambition and strategy are defined.

### 01 Prioritize the use case

Most enterprises we work with have anywhere from tens to hundreds of proposed agentic use cases, and our FDE team's first job is to help them narrow that backlog down to the use cases that are high value and ready to build.

We put each use case through two checkpoints. Checkpoint 1 asks whether it is agent-shaped, through both a technical and a commercial lens. Checkpoint 2 asks whether it is ready to build.

Based on the two answers, we sort the use case into one of four buckets, one of which advances the use case to the next phase, Discover and design (Figure 2).

Figure 2: The two prioritization checkpoints and the four routes out.

### Checkpoint: is this use case agent-shaped?

A good agent-shaped use case is one that both leverages the reasoning capabilities of models and provides the business with real impact.

#### Rule out the other solutions first

Before scoping an agent, we ask whether another solution would handle the work better. For example, if an existing Claude product already covers the task, we suggest starting there.

Or a non-AI tool may be better for the job. An ML model is often better for prediction, an OR solver for optimization, plain code for fully deterministic workflows, and a single API call for a one-pass classification or summarization task.

Most real processes use a mix of solution types. A claim review, for example, usually has deterministic steps, a few judgment calls, and a lot of fetching and formatting in between.

So we judge the process step by step. Where deterministic rules are enough, we recommend writing code (Figure 3). A common failure is building an agent for work that turns out to be fully deterministic once someone writes the rules down.

Once simpler options are ruled out, we move on to the checklist.

Figure 3: A deterministic workflow compared with a high-judgment agent.

#### The "should this be an agent?" checklist

If the answer is yes, or mostly yes, across this checklist, we advise an agent build.

Technical shape: can an agent do this work well?

Orchestration: Does the work span multiple steps and systems, with reasoning needed between them?

Judgment: Does each case need interpretation of context, ambiguity, or policy? Or does it follow fixed rules?

Steerability: Is there a written SOP, policy, or template to steer the agent? If not, could someone write one in days?

Verifiable output: Is the output structured and checkable, such as a report, filing, extraction, or decision memo?

Definability: In one sentence each, can you name the trigger, the inputs, and what done looks like?

Commercial shape: should we build it?

Business value: Is there a measurable outcome the business cares about, such as cost, cycle time, capacity, revenue generation, or risk reduction?

Volume and frequency: Are volume and frequency high enough that automation clears an ROI bar once cost per case is included?

Error tolerance: Can the workflow tolerate the agent's error mode and risk profile? If not, what human review and controls would it need?

Compensating controls: Are controls layered (for example, a human maker-checker process, reconciliations, attestations), so that one missed check does not always lead to an agent error reaching the final output?

Durability: Will this still be worth having in a year, or are new model capabilities likely to make it unnecessary in the short term?

Together, the two halves of the checklist place a use case on the grid in Figure 4.

Figure 4: How a use case fits technical and commercial criteria for agent development.

### Checkpoint: is the use case ready to build?

A use case can be agent-shaped and valuable, but still not ready to build. This checkpoint looks at what the build will require and asks whether each of the items below is in place or has a firm date. Only then is a dedicated team assigned:

- Systems and environments: source systems and APIs named, credentials and network paths confirmed, and a test environment that mirrors production, so neither the MCP servers nor the prod environment is blocked later.
- Process knowledge: current standard operating procedures (SOPs), documented decision logic, and the edge cases experienced people handle by instinct.
- Data access: read access to live production data, ideally with a way to snapshot it. This lets the team build evals from snapshots of live systems rather than hand-picked historical cases, and reach production shadow mode sooner.
- People: a business DRI with the authority to settle disputed cases, SMEs with dedicated weekly time for review, an engineer who can build and deploy the connectors, an executive sponsor who can unblock, and teams that are ready to adopt the new ways of working. Even a strong agent will have little impact if the organization is not ready to change its ways of working.
- Security and compliance: the review path identified and started early enough to run in parallel with the build, rather than at go-live.

In our experience, most of the schedule risk in a build sits in this list. We suggest starting access requests, environment provisioning, and security and architecture reviews on day one, since they often depend on other teams and can take longer than the build itself.

A use case that is agent-shaped but not yet ready goes to Delay (Figure 2), with a short list of what needs to change. Use cases that pass both checkpoints get a dedicated team and move on to Phase 2: Discover and design.

## Phase 2: Discover and design

Once a use case has passed prioritization, the next phase is discovery and design. Discovery and design run together because each sharpens the other.

### 02 Discover the use case

The reality is that in most enterprises, the knowledge of how the work is done today is not written down, and where it is, it is often out of date. It sits with the time-constrained people who do the work, so discovery needs to use their time well.

Discovery moves fastest when you have:

- Well-defined SOPs;
- Clearly articulated edge cases;
- One business DRI who settles conflicting information;
- SMEs with dedicated review time; and
- Recordings of discovery sessions for Claude to analyze.

We suggest running discovery as a series of deep-dive sessions with business subject matter experts (SMEs) and engineers. In these sessions, we observe the workflow end to end, capturing each step as well as the systems and tools used.

We also recommend recording baseline metrics (volume, cycle time, error rate, and whatever quality measure the team uses), which become the value baseline for the use case.

These sessions produce an Agent Requirement Document (ARD), similar to a product requirement document. It covers:

- Business problem and impact
- Current-state workflow
- Proposed agent scope
- Guardrails and human review
- Evaluation and success criteria
- Security and governance
- Roles, risks, and timeline

Surfacing the risks and dependencies in each of these sections during discovery gives each one an owner and time to resolve it alongside the build. The same issues found the week before go-live are the unwelcome surprises that typically push the timeline out.

Pro tip

We suggest starting the ARD on day one of discovery, before most sections can be filled in. The gaps in the draft set the agenda for each deep-dive session, which is a far better use of an expert's hour than an open-ended interview.

The draft is also an early indication of whether the scope is too narrow to scale or too wide to be technically feasible. By the end of discovery, the ARD is the working document the agent design starts from.

### 03 Design the agent architecture

The agent architecture design starts from the current-state process captured in discovery.

Before designing the agent, we suggest reimagining the process: what should the end-to-end workflow look like with an agent in it? Some steps will go away, some will be added, and the flow itself may change.

It helps to plan early how the new process will fit with the related workflows that depend on it. The target state then sets out which steps the agent takes, which stay with people, what those people will do differently, where a person reviews the agent's work, and what happens to a case the agent cannot handle.

Pro tip

Write it at the same level of detail as the current state, so SMEs can lay the two side by side and confirm nothing they do today has been dropped.

Then design the agent architecture for that workflow: the triggers, the tools, the decision points, the escalation paths, and how the work splits into sub-agents and tools. Building effective agents lists the composable patterns we reach for first.

### 04 Design the agent platform

Next, we design the agent platform, which includes the MCP servers that connect the agent to the company's systems, the runtime the agent runs in, and the supporting infrastructure around them.

On a first build, we typically design these platform components alongside the use case, because they are hard to get right in the abstract. After that, the platform should carry over, so each new agent in the same business unit builds on it rather than redesigning it.

Pro tip

Designing a centralized agent platform, such as a shared agent runtime and MCP gateway, lets agent-building teams significantly reduce the time they spend on this step. In our experience, one platform per enterprise or business unit works well; a new platform for each use case does not.

MCP servers. We decide how each tool in the architecture connects to the company's systems, which in practice means designing the MCP servers. List the reads and writes each step needs, group them into servers (usually one per source system), and design tools around the agent's tasks rather than mirroring every API endpoint. Writing effective tools for agents goes deeper on tool design.

Agent runtime. The agent runtime is the sandboxed environment where the agent runs and its tools execute, and its design must account for isolation, credential handling, and network access. Securely deploying AI agents goes deeper on sandboxing options.

Supporting infrastructure. Alongside the runtime, the platform must cover container lifecycle management, session state storage, and observability. Investing time in setting up these components early will reduce time spent on production setup later.

The runtime and infrastructure can be hosted by Anthropic (see Claude Managed Agents in public beta), a third-party provider, or inside your own infrastructure (see Self-hosted Claude Managed Agents, which keeps the managed harness while the agent runs on premises).

In our experience, teams usually decide based on existing constraints such as where the data can go, what the platform team already operates, and who will maintain the agent after handover, rather than on the agent itself. They also weigh how much infrastructure they want to manage, and have the capacity to manage, themselves.

### 05 Design the acceptance criteria

This is everything the approvers will judge the agent on. It includes the most critical components that define the agent's value, risk, and functionality. The criteria cover:

- Accuracy targets: how they are measured, including sampling coverage and the approach to regression testing.
- Critical errors: a short list of mistakes, agreed upon with risk and compliance, that the agent must never make or that must always be caught. Tiering types of risk allows the team to set accuracy targets per risk tier.
- Human-in-the-loop checkpoints: guardrails on high-risk or irreversible actions.
- Entitlements: which systems and data the agent can read, which it can write to, and what stays human-only.
- Interaction: how the agent is triggered, where users see its output, and how they escalate or override it.
- Business metrics: the leading and lagging measures, and how each will be baselined.

We recommend agreeing to these criteria in writing, with the teams who will sign off on them, before the build starts. Treat specific quality targets as a starting point, and adjust them once you have run real experiments with real data, since it is often hard to know what is achievable before then. Then lock the targets before production testing, because a bar that keeps moving is a common reason a go-live is delayed (Figure 5). The agreed bar is a gate for go-live, not a ceiling: the team can continue improving the agent after it is live.

Figure 5: An acceptance bar set after the results compared with one agreed at design time.

## Phase 3: Build, evaluate, and prove it in production

A team building agents typically runs the build in five steps:

- Build a prototype of the agent;
- Create the evals that define what good looks like;
- Hillclimb the agent against those evals;
- Set up production; and
- Run the agent in production shadow mode alongside the team that does the work today.

In practice, the steps overlap, as we keep adding to the evals and hillclimbing through production shadow mode, but we find it useful to start them in this order.

### 06 Build the agent prototype

Here we build the day zero prototype, using the SOP and the ARD as the basis of the first agent spec. The prototype brings together the agent's core building blocks: the system prompt, the skills that capture how the work is done, the tools it uses to reach company systems, and the knowledge it draws on. These are the same pieces the team will refine during hillclimbing.

Pro tip

SMEs give feedback on a prototype much faster than on a written spec, and the sponsor sees progress early.

Once the SMEs have reacted to the demo, we build the first working version of the agent on the chosen runtime.

### 07 Create the evals

We measure the agent against a golden dataset: a set of real cases, with the inputs the agent sees and the outputs the work should produce.

The closer the eval data is to production, the better. An agent improves by learning from the work it will actually do, and the longer it is built on data that differs from production, the longer its performance will remain suboptimal. The best starting point is a snapshot of every production system the agent reads, for all cases in a period, rather than a set of past cases that SMEs pick and export by hand.

Pro tip

Build evals from snapshots of the production systems the agent will use, served through mock MCP servers that match their production equivalents. When the eval data and the mocks are faithful to the shape of production, there are far fewer surprises when the agent is promoted to production and goes live.

Using production data has two benefits. First, it removes an intermediate step: the team does not need to hillclimb on historical offline data first and then rework the agent once it meets live data. Second, it front-loads the work of setting up the prod environment before the build rather than after it.

This approach avoids asking SMEs to craft test cases and instead keeps their bandwidth for reviewing the agent's output, marking where it went wrong, and giving plain-text feedback on what it should have done.

We usually recommend building a simple review UI so SMEs can do this without touching code. Behind it sits an evaluation harness: one command runs every test case through the agent, grades the results, and reports a score, so each round of feedback can be compared with the last.

An agent turns that feedback into proposed prompt or skill changes for an engineer to review, and each correction becomes a new eval case.

If read access to live data is not available early, the team can start from historical cases, with SMEs annotating the reasoning behind each outcome. This gets the build moving, but usually creates more work in production shadow mode, because historical records lean toward the common paths and rarely include the reasoning.

Synthetic data can also sound like a good workaround, but we advise against relying on it beyond first prototypes, since it is hard to reach good eval quality with it. A better option is sanitized and masked historical data that keeps the structure and messiness the agent will actually face.

Whichever source the team uses to create evals, a few rules hold:

- Freeze inputs as the agent sees them. No pre-cleaning or cherry-picking: if production data is messy, the eval data should be messy too.
- Match production proportions. Cover common paths, edge cases, and known hard variants in roughly the same mix the team sees today.
- Keep the rationale, not just the label. A pass or fail with no reasoning tells you the agent is wrong, but gives no context to help fix the issue.
- Version and lock the set. Hillclimb against a frozen version and add new cases to the next one. Sometimes a case turns out to be wrong and needs to be removed or corrected, especially when the set is small. When that happens, account for it before comparing two agent runs to ensure that a score change reflects a change in agent performance and not the eval set.
- Keep a held-out set. Repeated changes to prompts and skills can tune the agent to the eval set rather than the task. Keep a set of cases the team does not use for hillclimbing and check against it before each release.
- Agree on sensitive data handling. Settle how sensitive data is handled before any of it moves.

Next, we recommend turning the acceptance criteria from Phase 2 into graders. These are either code-based checks where an answer can be matched, or a model score against an SME-drafted rubric for judgment calls (with SMEs reviewing a sample).

We typically weight the graders by what an error costs. In most regulated workflows, a missed error matters far more than a false alarm. Demystifying evals for AI agents is the reference we work from.

### 08 Hillclimb on the evals

We refer to hillclimbing as the iterative process of refining agent instructions to improve task performance on a benchmark until it meets the acceptance criteria. The team typically leverages Claude Code-based workflows to review agent runs, identify failure modes, and propose improvements. A typical hillclimbing iteration looks like:

- Run the full set. Run every case, ideally with several trials each.
- Read the traces. Have SMEs look at the output and the full transcript (the tool calls, reasoning, and intermediate results) to identify the positive and negative steps the agent takes.
- Cluster the failures. The team uses Claude Code to parse large numbers of agent trajectories and SME feedback. This helps identify root causes and report clusters of failure modes, such as stopping before verifying the output or choosing the wrong tool. We typically fix the most common mode first, rather than the most recent case. Clustering before patching is what keeps the agent tuned to the end-to-end workflow rather than to individual cases.
- Patch the primitives. Change the system prompt, tools, or skills to close that failure mode, then rerun the full set to confirm it improved and that nothing else regressed.

We often fix the ground truth as well as the agent. For example, a claims reviewer might have labeled a case "approve," while the agent correctly denied it because the policy was updated last quarter.

We also recommend shipping versioned releases so there is a clear record of which version produced which result, and continuing until the agent meets the acceptance criteria on the golden dataset.

Before starting, teams may set a budget and a stop rule for hillclimbing, since each round runs every case along with the graders, and the cost of long agent runs can add up quickly. Teams can use a smaller subset of cases for quick checks outside of the hillclimb loop, and save full runs for changes worth confirming.

Figure 6: The hillclimb loop and versioned releases toward the acceptance bar. Figures are illustrative.

### 09 Set up the prod environment

Once the agent clears the bar on the golden dataset, we promote the stack into the production environment. The internal build team:

- Deploys the MCP servers, containers, and agent runtime from the test environment into production;
- Repoints each tool at the production systems of record with production credentials;
- Integrates the agent with the surrounding systems it reads from and writes back to, such as case management, ticketing, or document stores;
- Implements the trigger workflow that starts the agent, such as a schedule, an event from an upstream system, or a user request;
- Deploys the agent UI where users and reviewers see its output and act on it; and
- Implements the agent identity, access controls, and entitlements agreed in the acceptance criteria.

Once the environment is set up, we recommend running a production smoke test to confirm the agent reaches every tool and can complete a case.

### 10 Run in production shadow mode

With the production stack in place, we run the agent on live cases alongside the current process, without acting on its outputs. SMEs grade the agent and the current process on the same rubric.

Any agent errors found through this process are added to the golden dataset, and the team continues hillclimbing. Shadow mode also builds confidence in the agent before go-live, measures cost and latency, and surfaces the integration problems that never appear in a test environment.

Pro tip

Get the agent into production shadow mode as early as possible. Hillclimbing can continue here, which reduces or removes the need to hillclimb on snapshots. The team can keep snapshotting live cases into the static eval set while the agent runs on real work.

## Phase 4: Go live

### 11 Finalize go-live sign-off

By this point, the go-live decision should be close to mechanical: stakeholder teams have already agreed to the criteria set in Phase 2. Evidence against those criteria has already been gathered in Phase 3.

The team records the go/no-go decision with the evidence and finalizes sign-off from the business sponsor as well as any required governance stakeholders.

Two failure modes are still common at this phase:

- No single decision owner. Several stakeholders each hold part of the decision, so go/no-go stalls with no one able to make the call.
- Operations are not ready. There is no named owner, rollback trigger, or trained team yet. In regulated settings, the governance documents may not reflect the new process.

This is where agreeing acceptance criteria early, with the right stakeholders, pays off. The approvers are confirming a bar they set with evidence they asked for.

## Phase 5: Sustain

Once the agent is signed off, the last phase is to roll it out and keep it working. Unlike Phases 1 to 4, this phase does not end until the agent is retired.

### 12 Plan the rollout

Teams need to decide whether to roll an agent out all at once, for certain case types first, or through a time-boxed pilot. In a phased rollout, the team starts with the case types where the agent did best in production shadow mode and then widens the scope.

Human review comes down the same way. Most agents in regulated work launch with a person checking some or all of their output, along with an agreement with the business and risk teams on the evidence that lets them move to reviewing smaller samples.

We also recommend planning the cutover before go-live, including cases already in flight, and defining a rollback trigger specific enough for whoever is on call to act on without a meeting.

The team also trains the people who will work with the agent. They need to know what it does, what it does not do, how to escalate, and how to override it. And they need to know that overriding it is expected rather than a sign that something has gone wrong.

Training is not enough on its own, so plan for change management too. Explaining how the agent works often does not change how people work. For each group of users, explain why they should use it: what gets easier for them, what changes in their day, and what stays with them.

### 13 Maintain the agent

We recommend naming an owner for the agent before it goes live, usually the tech lead for the use case along with the SME lead. The owner keeps the runbooks, eval suite, prompts, and rollback procedure current. This allows people other than the original build team to run and change the agent.

We also help the owner bring the agent into the company's existing release process, so that changes to prompts, tools, or the model are reviewed, tested against the eval suite, and rolled out in stages, as they would be for any other production system. In some cases, we review these release processes and governance frameworks ahead of the build and recommend changes to adapt them for agent building.

Once the agent is live, the owners are responsible for two key things:

- Measuring the agent. They should run sampled QA on live output and regression evals on every change, including model upgrades, and set alerts on drift and on cost per case. When reviewers find a case the agent got wrong, add it to the golden dataset so the next change is tested against it. With the eval suite in place, the team can treat a model upgrade as a routine change rather than a project.
- Keeping the agent and the SOP in step. When a procedure changes, update the agent's instructions at the same time, so the agent is not working from old and new guidance side by side. The same applies in reverse: each decision SMEs make during the build goes back into the SOP, so the enterprise ends up with sharper procedures for its people as well as for its agent.

## A repeatable process is as valuable an output as the agent

The production agent is just one output. The others are:

- Use case prioritization checkpoints
- MCP servers
- Agent runtime
- Eval suite
- Acceptance criteria framework
- Runbooks
- A team that has now been through the loop once and has a deeper understanding of the agent build methodology

We are often asked how long this takes. In our experience, the build itself is rarely the long pole. Environment setup, system access, expert availability, scope definition, and sign-off are.

Teams shorten this long pole by checking technical readiness before kickoff, naming SMEs with time actually allocated, and agreeing acceptance criteria with the approvers up front.

## Additional resources

- Building effective agents: workflows versus agents, and the patterns between them.
- Scaling Managed Agents: Decoupling the brain from the hands
- Self-hosted Claude Managed Agents: how to run Claude Managed Agents on your own infrastructure.
- Claude Agent SDK overview
- Securely deploying AI agents: how to sandbox agents, manage credentials, and control network access.
- Writing effective tools for agents: how to design tools an agent can use well.
- Define success criteria and build evaluations: how to turn acceptance criteria into evals you can measure against.
- Demystifying evals for AI agents

## Acknowledgements

Written by Abby Sticha, with contributions from Giorgio Demarchi, Alex Paris, Garvan Doyle, Joe Sweeny, Alena Fedorenko, and the rest of Anthropic's FDE team.

## Related articles

Explore more product news and best practices for teams building with Claude.

ArticleNov 25, 2026

### Migrating our Messages API to Rust

How we used the existing Messages API to verify the new one, with teams of Claude agents tracking down and fixing differences between the Python and Rust versions.

Claude Platform

(opens in new tab)

ArticleNov 23, 2026

### The enterprise guide to securing coding agents

How security and technical leaders can understand and bound risk as they scale Claude Code

Claude Code

ArticleNov 17, 2026

### Using a "chaos loop" to harden the Claude Docs launch: 60 server errors across billions of requests

How Claude spent two weeks load testing a staging cluster, breaking the Claude Docs service on purpose and fixing what fell over before launch, and what made the service legible enough for Claude to close the loop.

Claude CodeClaude apps

(opens in new tab)

ArticleNov 16, 2026

### How the Claude Code team thinks about verification

How end-to-end, property and differential tests let coding agents verify their work with evidence, and what the Claude Code team does to keep its verifiers honest.

Claude Code

(opens in new tab)
