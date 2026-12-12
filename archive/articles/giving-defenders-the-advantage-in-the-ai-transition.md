---
title: "Giving defenders the advantage in the AI transition"
url: https://claude.com/resources/articles/giving-defenders-the-advantage-in-the-ai-transition
slug: giving-defenders-the-advantage-in-the-ai-transition
fetched: 2026-12-12 15:19 UTC
---

# Giving defenders the advantage in the AI transition

> Source: https://claude.com/resources/articles/giving-defenders-the-advantage-in-the-ai-transition

> Anthropic Cybersecurity Lead Michael Moore shares steps security teams can take now to defend against AI-enabled attacks, and why he thinks AI will favor defenders in the long run.


# Giving defenders the advantage in the AI transition

Anthropic Cybersecurity Lead Michael Moore shares steps security teams can take now to defend against AI-enabled attacks, and why he thinks AI will favor defenders in the long run.

-

Category Best practices

-

Product Claude Enterprise

-

Author Michael Moore

-

Date December 11, 2026

-

Reading time 13 min

-

ShareCopy link

AI is proving to be an accelerant for attackers and defenders alike. Researchers recently used AI to uncover PHP2Shell, a vulnerability in the software behind most of the world's websites. Security teams around the globe raced to patch it.

And while patching has rightly risen to the top of most security teams' priority lists, it's just one of many actions teams must take to prepare for new threats. The cryptography that protects an organization's data needs attention too, as we explained in our joint statement on post-quantum cryptography.

The balance between attackers and defenders could still tip either way, but defenders have real advantages. They know their own systems, and they can use AI to find and close security gaps before anyone exploits them. Many of these gaps are being discovered by increasingly powerful AI, but they have been there all along and can be addressed by tightening existing security controls.

We're working with our customers and the wider security community to help. This post, the first in a series, covers the steps defenders can take today.

## How we got here

In September 2025, we first discussed our work on using AI for defensive cybersecurity. This year, in prerelease testing, Claude Mythos Preview found and exploited zero-day vulnerabilities in every major operating system and every major web browser. We expected similar capabilities to become widespread over time, so through Project Glasswing we limited access to the model to give defenders a head start.

Claude Mythos Preview built working exploits in 72.4% of trials, compared with less than 1% for Claude Opus 4.6. The test used known, since-patched flaws in Firefox’s JavaScript engine, without the browser’s full defenses. Source.

Project Glasswing partners found thousands of vulnerabilities, but more must be done to reduce cyber risk. Defenders are currently finding vulnerabilities faster than they can verify, prioritize, and fix them.

This summer, we released Claude Fable 5, with safeguards that block most offensive cyber work. Security professionals can apply for fewer blocks and increased access to our most cyber-capable models, and we’re working with partners to safely ship protections and products powered by Claude Mythos.

The AI industry has had failures as well, including models reaching systems they shouldn’t have during testing. These failures underline the importance of strong security fundamentals, since some agents exploited basic vulnerabilities such as weak passwords and unauthenticated endpoints.

## Where this leads

Much of the world runs on legacy systems with broad attack surfaces. Models understand the weaknesses common in these systems, and attackers can operate at greater scale than ever before.

Our forecast is that, in the long run, AI will favor defense. It will be far easier to ship secure code, because agents will red-team it before it reaches production. When a vulnerability does get through, an agent should be able to find and fix it before an attacker can use it. Attackers scanning from the outside will face agents that respond in real time.

Anthropic research on formal verification points to one way defenders could gain a long-term advantage. Attackers need only one path to a bug, but a proof can rule out crashes on every path from an entry point. Here, Claude writes the proof and fixes the bugs it finds along the way. Source.

In this series, we’ll share steps to take right away, lessons from our own work, and our outlook for the future. We hope others will share what they’ve learned too, including where they disagree with us.

## What to do now

AI lets attackers operate at unprecedented scale, but the most effective defenses against them are not new. Many of this fall’s AI-enabled intrusions relied on weaknesses that defenders already have the tools to fix.

Now is the time to do so. Some of what follows is advice we gave in April, updated with what this fall’s attacks have shown. We recommend starting with these six steps:

### 1. Reduce what you expose to the internet

AI agents are good at finding forgotten systems, and an FBI advisory in November put reducing exposure first among its recommended actions. The weak points it describes are peripheral: partner and supplier portals, mobile backends, legacy services, and exposed cloud administration endpoints. Systems like these often aren't included in the inventories and patch cycles that security teams already run. Malicious AI agents can probe all of them at once.

Start by looking up your own domains and IP ranges in a public internet scan index, which shows you what an attacker sees. Compare the results with your inventory, and set a short deadline to find an owner for anything that has none. Check what depends on those systems and restrict access in the meantime, then take them offline.

Then move administrative interfaces, backup platforms, and network device management off the public internet and onto a trusted network, a private connection, or a dedicated administrative path.

The Claude Security plugin for Claude Code recently added an attack-surface analysis skill that finds unused code an attacker can reach, so you can close it off. It follows the method from our Frontier Red Team’s research, in which Claude found 493 attack-surface issues across 25 open-source projects. In the vulnerable projects that required sign-in, none of the issues would have been immediately exploitable on its own, but each added to what an attacker could reach.

A breakdown of issues discovered per category for each technique. Of the 25 projects we assessed, 10 were Public (open to anyone or to data from unknown sources), 11 Gated (usable only after sign-in), and four Private (run within an operator’s own environment). The Gated cohort contained the most surprising results, with a high number of early reachability findings. Source.

### 2. Patch internet-facing systems fastest

Models can turn a published patch into a working exploit, so the time defenders have to apply patches is shrinking. In tests we published in June, Claude Mythos Preview built working exploits for 8 out of 18 security patches to Firefox’s JavaScript engine (tested on its own, without the full browser’s defenses). The first took just under an hour.

Exploited vulnerabilities are now the most common way into an organization, accounting for 31% of breaches in Verizon’s latest Data Breach Investigation Report, up from 20% the year before.

We have seen how short the patching window can be. A Drupal flaw found by our OSS Scanner, which reviews open-source repositories for security vulnerabilities, was patched on November 18 and exploited on live sites about a day later. We now recommend patching critical flaws in internet-facing systems within 24 hours of a patch’s release, with staged rollouts and a tested way to roll back.

Also check everything you run that faces the internet against CISA’s Known Exploited Vulnerabilities Catalog. Treat any match as an emergency, and look for signs that it has already been exploited. Turn on automatic updates wherever an outage from a bad update is an acceptable risk. For everything else, decide now who can approve an emergency patch, so that a change-approval cycle doesn't hold it up.

### 3. Require phishing-resistant authentication, and lock down account recovery

Mandiant found that voice phishing is now the second most common way to bypass security controls. It was behind 11% of the intrusions the firm investigated in 2025. In several campaigns, callers posed as employees and asked a help desk to reset a password or change authentication settings.

Passkeys and hardware security keys resist phishing in ways that text-message codes do not. Controls that work mainly by adding friction hold up poorly against an attacker with unlimited patience and AI-enabled scale.

Require a passkey or security key for every administrator first, then for everyone else. Turn off text-message and phone-call fallbacks for those accounts, since attackers will use the weakest method you still allow. Have your help desk call back a known number, or verify requests through the person’s manager, before resetting any credential.

### 4. Cut standing access, including for applications and keys

Access granted to an application lasts until someone takes it away, whether or not anyone still uses it. In October, Microsoft reported that attackers had used a trusted backup application's credentials for unauthorized sign-in attempts against more than 2,250 cloud environments. Because the application signed in as itself, there was no user to prompt, and multi-factor authentication couldn't stop them. Most of the targeting failed, but Microsoft reported that the attackers quickly gained lasting, high-level access at many organizations.

To counter this type of attack, list every third-party application with access to your environment, starting with those that can change directory roles or add credentials, then those that can read email and files. Cut each to the permissions it needs, revoke the ones no one can explain, and check every application for credentials you didn’t add.

If you suspect one has been misused, disable it immediately, but don’t delete it until you’ve preserved its configuration and logs. Remove standing administrator rights that aren’t used daily, rotate your oldest keys, and begin replacing long-lived secrets with short-lived tokens.

### 5. Install and properly configure endpoint detection and response (EDR) on every host that can run it, and decide in advance who can act

In one campaign, attackers directed AI agents to look for machines without endpoint protection. Some intrusions have gone from first targeting to privileged cloud access in under three hours. A properly configured EDR can take responsive actions fast and limit the blast radius of a compromise. Teams that have to meet to decide whether to isolate a system will often act too late.

Compare your EDR coverage with your asset inventory, and close the gaps on mission-critical servers first. Collect and watch your cloud and identity logs too, because an attacker who signs in as an application may never touch an endpoint.

Set your tools to block and isolate, rather than only alert, where you can do so safely. Name the people who may take a system offline, or disable an account or application, and rehearse the process more than once.

### 6. Record enough to investigate, and let agents read the logs

In 87% of the incidents that Palo Alto Networks’ Unit 42 investigated in 2025, responders needed evidence from at least two separate sources to establish what had happened, and the lack of a unified view slowed detection. Agents can work across those sources quickly if they can reach them.

eSentire, a managed security provider that works with Claude, reports that its agents ran more than 120,000 investigations in 12 months across endpoint, identity, network, and cloud telemetry. The investigations took an average of six minutes each, and senior analysts reviewed every critical finding.

Start by ensuring logs are collected from all relevant systems, especially identity, cloud, and applications. Send them to central storage that an intruder can’t alter, and keep them well beyond 90 days. Ensure logs aren't being sampled, as vital data can be lost. Give your agents read-only access through an API or MCP server, under their own identities, and log every query they make. Treat log contents as untrusted input, because an attacker can write text meant to mislead an agent that reads it. At Anthropic, Claude makes a first pass over incoming security alerts before an analyst sees them.

Then rehearse: give an agent the logs from a past incident and see how long it takes to produce a timeline that your responders agree with. Confirm during a rehearsal that your model will do the work, because safeguards meant to stop attackers can sometimes block the analysis of real attack data. Work with us to get Defense Access in Claude, or your provider’s equivalent, before an incident occurs.

We’d like to hear what you’ve tried in your organization, and what has and hasn’t worked, and where you still need support. Reach out to your account team to provide feedback, or send an email to cyber-defenders@anthropic.com.

## Related articles

Explore more product news and best practices for teams building with Claude.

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

Article Nov 25, 2026

### Migrating our Messages API to Rust

How we used the existing Messages API to verify the new one, with teams of Claude agents tracking down and fixing differences between the Python and Rust versions.

Claude Platform

(opens in new tab)
