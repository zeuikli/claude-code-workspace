---
title: "The path to an AI-native SDLC: where and how to start"
url: https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start
slug: the-path-to-an-ai-native-sdlc-where-and-how-to-start
fetched: 2026-12-18 06:11 UTC
---

# The path to an AI-native SDLC: where and how to start

> Source: https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start

> How to start building an AI-native SDLC with Claude Code: the prerequisites, then three steps to set targets, find your longest wait, and fix one bottleneck.


# The path to an AI-native SDLC: where and how to start

The prerequisites and three steps for getting started: agree on targets, find your biggest bottleneck, and fix it with one team.

-

Category Best practices

-

Product Claude Code

-

Authors Louis Claxton, Reshmi Krishna, Bernard Park

-

Date December 17, 2026

-

Reading time 16 min

-

ShareCopy link

The most popular article on Claude.com, the AI-native SDLC playbook, lays out a comprehensive and practical blueprint for what an enterprise software development lifecycle looks like when each stage (plan, design, build, test, deploy, maintain) is fully enabled by AI. The goal is to ensure acceleration at one stage isn't bottlenecked by another.

Speeding up one stage isn't enough. AI-assisted coding gets more work moving, but it backs up at code review and release evidence.

It was written based on our experience at Anthropic, which moves fast, as well as our work with large, regulated enterprises undergoing ambitious transformations. Governance and auditability were essential components within each step.

Since its publication two things have prompted us to expand on its guidance:

- We've worked with more teams with different levels of maturity, tech debt, budget, and organizational structures.
- We've launched Claude Ship and made significant updates to Claude Security, which provide additional options that teams can adopt to streamline their processes from build to maintain.

The original article and free Claude Academy course remain the best place to understand the final state—this article will go deeper into the question we've heard most frequently from technical and business leaders on this topic, "how do we get started?"

We'll cover the pre-requisites for this evolution and the three steps you can take to determine where to start so you can show meaningful progress (and continue to build on that progress).

You don't have to change everything at once. Find the stage where work waits the longest, fix it with one team, then move to the next one. Let's start with the prerequisites.

## Before you begin: the pre-requisites

You are ready for Step 1 when these statements are true for at least one team:

1. The team uses Claude Code on real work every week. In other words the build phase starts first. If you are rolling Claude Code out for the first time, make setup easy. Stripe deployed Claude Code to 1,370 engineers with a zero-configuration setup that worked immediately on every developer's machine.

2. Agents can read and check your codebase and ticket systems. Start with a repo where it's easier for Claude to act with full context. For example, one with a corrected and merged repo map and a short, shared `CLAUDE.md`. Make sure you can track all sessions there so you can produce evals to iterate downstream. Claude should also be able to connect to the tools your coding team uses whether internal tools or third-party plugins.

You'll also want to review how different features work with your stack. For example, Code Review is part of Claude Ship, which needs GitHub repositories and a Claude Team or Enterprise plan. Claude Ship isn't available with Zero Data Retention, the HIPAA configuration or customer-managed encryption keys. Find out if your teams use Claude directly or through a cloud provider. Identify what must stay in your network. Some features depend on the provider, so decide this before you choose tools.

3. Claude Code sessions export telemetry to a system you already monitor. You can see usage, cost and tool failures for each team. This data helps you identify bottlenecks, build the business case, and quickly catch technical issues.

4. Set limits on what agents can reach before you give them more autonomy. Claude Code's sandbox limits where shell commands can write and which sites they can reach. In our internal use, the sandbox cut permission prompts by 84%. Anthropic's engineers code on remote virtual machines (VMs), where agents can reach only an approved list of destinations. The enterprise guide to securing coding agents provides detailed best practice guidance.

5. You are set up technically for success. Tests and the build run with one command, so Claude can check its own work. If you repeat a code check by hand, make it a verification skill. Claude can query at least one internal system through a tool your team designed, such as an MCP server. This gives Claude the internal knowledge of your stack, company, and domain.

6. A directly responsible individual (DRI) or a specific team owns the rollout and a senior leader has agreed to serve as champion of the overall initiative.

## Step 1: Agree on your overall targets

Engineering, security, product and release must be aligned on the same targets and desired outcomes or teams can start working at cross purposes. While you can also have stage specific goals, overall targets help focus efforts and scope.

### Set goals you can measure

Pick one number for speed and one for quality. The first identifies the bottleneck and the second ensures additional speed doesn't come from reducing the integrity of the final output.

Example

### An example of effective target setting

In the next 30 days, median days from ticket to deploy will be decreased from 20 to 15 with no increase in regression rate (reverted PRs divided by total merged PRs).

The target for the Claude Code team was for most PRs to merge with at most one person involved (inclusive of the author) without an increase in reverts or incidents.

From June to September, merged PRs to the Claude Code codebase more than doubled while the share we had to revert fell by more than 40%.

Intercom used slightly different speed and quality metrics: averaged PRs merged for everyone in R&D and downtime from breaking code changes.

Note

### Using PRs as a metric: pros and cons

PRs are an easily available metric for most teams and can provide a directional sense of productivity, but it is imperfect. For speed we're seeing more organizations start to focus on metrics like effective output that aim to better measure the value of the code delivered. For example, the effective output metric Salesforce created with Stanford looks at each commit's quality, complexity, and effort.

### Set your risk levels

Each organization will have different approaches to measuring and tolerating risk. This is an essential step because, like a quality target, it creates a necessary constraint on what bottlenecks you can remove.

Ask a senior engineer and your control owner to sort recent changes into three lists with rationale: exploration, routine, and critical. These ideally should be decisions driven from a review of industry regulations and the scope of the impact as well as from data on past incidents, issues, reverts, and fix forwards.

At the risk of stating the obvious, if the team doesn't work to move more changes toward requiring fewer human approvals then the bottlenecks will remain. This should be the stated goal. The common misconception, however, is that this means having the enterprise take on more risk.

If every change gets the same level of review, the bottleneck will remain. The goal is to focus reviewers on the changes that carry the most risk, and to lighten review on lower-risk changes as your data supports it.

Getting there starts with stronger safeguards. Put guardrails in place to monitor changes, and use AI to reduce the burden on reviewers (e.g. with code review) before you reduce approvals.

As described in Our PRs doubled every 45 days. Here's how code review kept up, the Claude Code team used a classifier to identify risky changes based on their description of the product and risks (you can use Claude Approvals for this currently in beta). They also made design choices like starting to reduce the Claude Code CLI's startup path to isolate risk in smaller components.

Note

### A person can still approve every change

The lists tell that person how closely to look. The same migration can be low risk in one codebase and high risk in another. In Step 3, you can test whether low risk changes can safely use fewer approvals.

For example, Block might merge a thousand agent-orchestrated pull requests (PRs) in one migration. However their head of AI capabilities says: "We always leave merges to main and deploys to production up to people."

### Build a small eval set

Evals are test cases that define correct results for your team. Look for them in your repos. We built our reviewer's eval set from past PRs that caused incidents, with their reverts and fix-forwards. Engineers who knew the code confirmed each bug. `/eval-builder` (beta) can help you build one from your own PRs. Start with:

- Incidents, reverts and fix-forwards
- Bugs that review missed
- Review comments that found real problems

If you save session transcripts, point Claude at them and ask how engineers actually used the skill or workflow you want to evaluate. It can pull out the tasks people gave it, where they corrected it, and which models, settings, and costs were involved. The corrections make good test cases.

Use a small sample as your first eval set. Test Claude's work against your own code and reviewers. Keep this step short.

### Assign your owners

Most organizations need:

- An executive sponsor for engineering, security and assurance. This person is the DRI for priorities and agrees to one approach for all teams.
- A product owner for the specs and the intent. The intent states what to build.
- A tech lead who writes the review policy.
- A security lead, from the start. Claude Code's security tools run in addition to your current scanners. If you can't use our managed products, the practices still apply. You can run /security-review and the open-source security review GitHub Action yourself.
- A platform engineer and a release or change manager who build and run the approval gates.

## Step 2: Find your bottleneck

At the end of this step, you should have identified one bottleneck with an owner and a baseline.

### Map your current state and find your longest wait

Identify the path from idea to production for the work produced by the team. Gather data from the last month to three months at each stage.

StageMeasure the time from…Data source

PlanRequest created → requirements approvedTracker

DesignRequirements approved → spec approvedTracker or design docs

Build and testReady to build → PR ready for reviewTracker and PR history

Deploy: CICI triggered → final result, including queue time and rerunsCI history

Deploy: reviewPR ready for review → required approvals completePR history

Deploy: releasePR merged → live in productionPR history and deployment logs

MaintainProblem detected → fix live in productionIncident tracker and deployment logs

Identify the stage with the longest wait. Make sure it has a willing owner with time reserved each week.

Then determine what maturity stage you are at currently and your desired end state. Generally:

- Crawl: People prompt
- Walk: People approve
- Run: People set limits and/or policies

### Diagnose the issue and plan your AI native solution

The implementation details of each stage and solution can be found in the AI-native SDLC playbook, but at a high level:

StageCommon issuesSuggested progression

PlanIdeas, including those from customers and the field, lose context or stall before product owners can decide on them.Crawl: A product owner works with Claude to draft a PRD.Walk: A person asks Claude to draft `intent.md` using a governed skill. Accepted or closed by the product owner.Run: Your product organization defines what an intent looks like, and distributes the definition as a plugin. The intent.md is automatically drafted by Claude as the product owner brings in business context and requirements, and is merged into the feature branch of the git repository for Claude Code to reference as a source of truth.

DesignTime and detail is lost between the plan and design stages. Security, compliance, brand or UX assessments are lengthy and issues still arise later in the process.Teams spend too long debating how something should work before they have anything to try.Crawl: An engineer works with Claude to produce a design doc. Security, compliance, and privacy impact assessments are separate.Walk: Claude uses the accepted `intent.md` as a trigger to write one `spec.md` covering requirements and design. Claude applies policies maintained by security, compliance and privacy teams as it writes the spec.Run: For Claude Code, we now plan more in PRs and prototypes and less in design docs. Many internal users try the prototypes, and we act on their feedback. If Claude rates a launch low risk, the team can approve its own project security review.

BuildEngineers have to guide and approve each step, so they can only manage a few tasks at once.Code quality and consistency vary.Crawl: An engineer agrees the approach with Claude before any code is written, including which files will change and which tests to run. They review each edit and command as Claude works.Walk: Claude builds from `spec.md` in auto mode using shared skills, hooks, and a well-maintained `CLAUDE.md`Run: Engineers run several sessions at once, each in its own environment within the limits you set, with a clear definition of done.

TestDefects are found late so people have to check Claude's work multiple times.Crawl: Engineers run some checks before opening a PR but it's not consistent or systemic.Walk: `CLAUDE.md` tells Claude to run the build, tests and lint before saying the work is done. Claude fixes any problems and shows the results. Engineers step in if Claude gets stuck or needs a decision.Run: Before a PR opens, Claude also uses verification loops with skills like `/code-review` to find bugs and `/verify` to check that the change works in the app. Evals use real tasks to show whether changes to Claude's setup make its work better or worse.

DeployCI takes long because it runs more tests than necessary or jobs wait for available machines.There are more PRs than people can review.Crawl: CI runs the same tests on every PR. An engineer reviews their peer's PR manually and with Claude. Authors revise, then ask for another review.Walk: Claude helps diagnose CI failures and reviews every PR using the team's `REVIEW.md`. Engineers run a slash command like `/ship` to open a PR and have Claude work on review comments and failed checks. A code owner approves every PR. A hook blocks Claude’s Bash deploy commands until a release manager approves.Run: Teams use test impact analysis to choose which tests to run on each PR. PR Steward (beta) works on review feedback and failed CI checks. Claude Approvals (beta) uses rules and risk levels set by the team to decide who needs to approve each change and when Claude can approve it.

MaintainUrgent incidents wait for someone to respond.New vulnerabilities are found between scans.Crawl: People respond to alerts and incidents as they come in. Security scans run before releases or audits.Walk: When a metric goes outside its normal range, a script starts Claude with read-only access. Claude investigates and writes an `intent.md`, then the service owner or on-call engineer decides whether to fix the problem now, schedule it or dismiss it. Claude Security (beta) scans code regularly, checks its findings and suggests patches for people to review.Run: For serious problems, Claude can open a PR for review or start a pre-approved runbook. Claude Tag is the first to respond to incidents in Slack. People guide it and authorize its actions. Teams add an eval for each incident they fix and each type of vulnerability they find.

## Step 3: Fix the bottleneck you picked

Apply the solution you chose to one real change using your own code and controls. At the end of this step, the change is in production and you can compare results to your baseline.

### Prepare for the new process

One option is a workshop where your team builds a feature together. Start these items early, because some take longer than the workshop:

One core feature on an existing repo, with its product owner present. A product requirements document (PRD) with eight features is too big. A one-person change is too small for a pod, which is a group of four to six people.

Real, masked examples of system inputs, and at least 10 acceptance cases with expected results

Your policies and standards in the repo, each with a named owner

Repo and CI access for all participants, and a way to deploy to production

Security, single sign-on and connector approvals for your tools and systems

Everyone on site. When people are remote, one person shares a screen and parallel work stops.

Check this list together two days before the workshop. If documents or test cases are missing, change the use case. You won't have time to create them during the workshop.

### Run the change

Follow the progression in Step 2 for the stage you picked. Prompt each step by hand, then automate the steps that work reliably. Write a policy as a skill before you enforce it. Use a hook for each rule that has no exceptions.

Run a new agent in shadow mode first:

- Grade it on your eval set.
- Let it assess live changes without taking action.
- Compare its output with your team's decisions.

At Anthropic, new AI reviewers start in shadow mode, and people approve their comments until they trust the reviewer. Claude Approvals (beta) has an observe-only mode for the same purpose. Shadow mode can continue after your first change ships. Run the eval set again when you change a rule, a skill or the model.

### Compare and expand

Compare your results to the baseline and record the gaps. Then add more teams if you hit your speed target while keeping reverts flat.

Share the standard from your first teams. When they agree on a framework, leaders should support it and help new teams adopt it. Without one standard, teams use different methods.

Use the same intent format, review policy and approval gates for all teams. Inside those limits, teams choose how they work and propose changes to the standard.

Record what you learned where the whole company can use it. To do this, move private laptop setups into shared skills, plugins and managed settings.

Give shared plugins clear owners. We suggest two or three engineers from different teams, who approve the content and keep it current. At minimum, give one person authority over settings and plugins. Managed settings can install the plugins for everyone.

## Your reward for all this hard work? A new bottleneck.

After you fix one bottleneck, a new one often appears. Our Deputy CISO writes that, in his experience, test and CI is the most painful bottleneck for engineering teams that make this change.

That doesn't mean your work was for naught. Each bottleneck is one step closer to completing your evolution to an AI-native SDLC.

## Acknowledgements

Thanks to Andrei Korchagin, Bernard Park, Morgan Westlee Lunt, Tom Deaney and Akshay Surve for reviewing and contributing to this guide.

## Addendum: frequent questions

### We already track work in other tools. Do we have to move everything to markdown in git?

No. You can use your current tools and markdown together. For each artifact, such as a spec or a ticket, choose one source of truth and link the two copies. Start with a link from each record to its commit.

### Will we ever stop reading code?

For some code, probably. Few engineers read assembly today, and some source code can go the same way. There is no one size fits all—each organization and team should decide based on its needs.

### How do we make our codebase easy for agents to read and check?

Agents need two things. They need context about your code, and they need deterministic checks, such as tests and lint rules, that show if their work is correct. Pick the approach for your type of codebase.

For modern apps that your team changes often, ask Claude to read the repo and draft the map. The repo owner corrects and merges it for use in later steps. The map should include:

- The main areas of the code
- How to build and test each area
- The team's conventions
- Common problems for new engineers

A map may not be enough for legacy apps and monorepos. Keep current technical and non-technical documentation where Claude can access it, such as a wiki. This can include:

- API documentation
- Business rules and logic
- How key workflows run

Also measure how long your test command takes. If yours takes more than about two minutes, find a faster subset for the area you plan to change.

### Our codebase is decades old. Where do we start?

This is the hardest case we see. Don't start on your most fragile system. Start with a small task, such as test coverage, on-call triage or one migration. Our guide to preparing for AI-driven code modernization covers the larger job.

### We have one very large monorepo. Will Claude Code work on it?

Yes, but a larger repo needs more careful setup:

- Start with one package or subsystem. Launch Claude from that directory, so it loads the local `CLAUDE.md` and the shared root file.
- Give each area its own test and lint commands.
- Prevent reads of generated and vendored code.
- Add a code intelligence plugin, so Claude can find symbols without a file scan.
- If a change crosses packages, plan it first and keep it in one session.
- Give the shared setup one owner.

The large codebase guide has the settings. Our post on large codebases covers rollout and ownership.

### Our work is in many repos and tools. How does Claude find what it needs?

Before you adjust review, connect Claude to the systems that a change uses:

- Take one real change. List each place that has information about it, such as repos, the tracker and design documents.
- Let Claude query each place under your current access rules.
- Test Claude with questions your senior engineers can answer. If an answer is wrong, fix the tool or remove the old document.

### What if one change spans several services and teams?

Give the spec one owner. Each team writes a sub-spec that links to the spec and states the team's responsibility. Compare the sub-specs for gaps and overlaps before the build starts. The playbook suggests a dedicated intent repo only when intent spans many repos.

## Keep exploring

Explore more product news and best practices for teams building with Claude.
Explore all resources

Article Dec 17, 2026

### How to evaluate new models: four best practices from six teams

Optiver, Rogo, Deloitte, Walleye Capital, Factory, and Box on building evals from real work and finding the right balance between quality and cost.

Article Dec 16, 2026

### How the Claude Code team uses Artifacts

Some artifacts serve a purpose for a short period of time, others become lasting tools a team comes back to. This is how the Claude Code team tells them apart and keeps the lasting ones up to date.

Article Dec 16, 2026

### Rethinking Claude Code best practices

Our best practices moved from the prompt to your setup. Here’s how to set up long-running sessions that are more secure, stay on task, and end up with code that passes your checks.

Claude Code

(opens in new tab)

Article Dec 14, 2026

### Don't let infrastructure slow down your agent build

Enterprise agent projects are rarely delayed because the agent is too hard to build. More often, they are blocked on data, access, and infrastructure.

Claude Platform

Article Dec 11, 2026

### Giving defenders the advantage in the AI transition

Anthropic Cybersecurity Lead Michael Moore shares steps security teams can take now to defend against AI-enabled attacks, and why he thinks AI will favor defenders in the long run.

Claude Enterprise

Article Dec 8, 2026

### Our PRs doubled every 45 days. Here's how code review kept up.

How we decide which changes need a human reviewer: across the Claude Code CLI and the Claude apps, reverts fell by about two thirds while we landed more than seven times as many changes.

Claude Code

(opens in new tab)

View more
