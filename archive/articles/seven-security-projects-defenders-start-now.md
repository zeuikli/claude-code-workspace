---
title: "Seven security projects for defenders to start now"
url: https://claude.com/resources/articles/seven-security-projects-defenders-start-now
slug: seven-security-projects-defenders-start-now
fetched: 2026-12-19 05:54 UTC
---

# Seven security projects for defenders to start now

> Source: https://claude.com/resources/articles/seven-security-projects-defenders-start-now

> Anthropic Cybersecurity Lead Michael Moore shares seven longer-term projects that security teams should start now to keep hardening against AI-enabled attacks.


# Seven security projects for defenders to start now

Anthropic Cybersecurity Lead Michael Moore shares seven longer-term projects that security teams should start now to keep hardening against AI-enabled attacks.

-

Category Best practices

-

Product Claude Enterprise

-

Author Michael Moore

-

Date December 18, 2026

-

Reading time 18 min

-

ShareCopy link

In the first post (opens in new tab) in our series Giving defenders the advantage, we covered six steps defenders can take right away to find and close security gaps. Most of them are within a security team's reach in days or weeks. Now we’re sharing the work that requires more investment.

These projects take time and budget, and many need buy-in from teams beyond security. None of them are new ideas, but what has changed is how much time defenders have when something goes wrong. In our September threat intelligence report (opens in new tab), we described a compromise that went from one stolen developer token to full administrative control of a cloud environment in roughly three hours.

We know most security teams are already deep in fixing vulnerabilities, and a list of multi-quarter projects may feel daunting. In our experience, AI can now take on much of the work that used to stall projects like these, and we point out where in the sections below. Each project has a first step you can take now, and each makes the routine work easier once it's in place.

## 1. Build observability that agents can use

The first step: Pick the 10 questions you would need answered in the first hour of an incident, and time how long each takes today.

What did this identity touch in the last 30 days? Which hosts talked to this address? Who owns this service, and what breaks if we turn it off?

In our previous post (opens in new tab), we recommended collecting logs centrally, keeping them well beyond 90 days, and giving agents read-only access. The longer project is making that data complete and accessible.

Mandiant reports that attackers deliberately target (opens in new tab) edge and core network devices such as VPNs and routers, which typically lack endpoint detection and response (EDR) telemetry. Bring logs from those devices, along with hypervisors, SaaS applications, build systems, and your own AI agents, into the same pipeline.

Then make the data easy to understand and analyze. When possible, normalize events to a common schema such as OCSF (opens in new tab), synchronize clocks and record events in UTC, and use consistent identifiers for users, hosts, and workloads. Document what each field means. An agent, like a new analyst, may draw the wrong conclusion from an undocumented field.

Logs say what happened, but not whether it matters. Give agents read access to the context analysts carry in their heads: source code, asset inventory, service ownership, network topology, change records, and past incident reports. That combined access would be valuable to an attacker, so give each agent its own identity, limit it to the sources it needs, and treat what it reads in logs as untrusted input. At Anthropic, human analysts can query all security-critical logs (opens in new tab) in natural language, and each investigation can be audited for exactly what Claude examined.

Remember that logs themselves can be compromised or altered. Protect your observability infrastructure at least as strongly as your most critical systems, and have backup plans for what happens if it’s compromised or becomes untrustworthy.

## 2. Build an evergreen estate map

The first step: Pick 10 hosts, services, or cloud accounts from last week's alerts and look each one up in your asset inventory. Count how many are listed, have a current owner, describe the asset’s function, and show what they connect to.

Many asset inventories are incomplete, out of date, or not easily accessible by an agent. That costs time during an attack, when responders have to work out what a compromised system is and what it can reach before they can act. Responders who already have those answers can act much faster.

To have those answers ready, build a complete, current map of your assets. Include anything an attacker could target, use to get in, or use to move laterally within your organization. Make sure to include network and operational technology (OT) devices as well as servers and workstations. For each asset, record what it is, who owns it, what it does, what data it holds, and how it connects to everything else. For OT, the asset inventory guidance (opens in new tab) from CISA and its partners is a good place to start.

Keep the map evergreen by having agents maintain it, so that it stays accurate as your environment changes. They can reconcile data from cloud accounts, identity providers, EDR, network scans, and code repositories, and update the map with what is learned during investigations.

You don’t need to build or buy a complex system. An agent can create the map and store it on infrastructure you already have, such as a cloud object store, a git repository, or a database. If you already have an inventory system, make sure it covers every asset type in enough detail and is accessible to agents. Keep a versioned backup copy of the map in a place outside your core infrastructure. Secure the map and limit who and what can read it, because it could show an attacker where to go next.

## 3. Design infrastructure for resilience and flexibility

The first step: Choose one critical service and find out how long it takes to rebuild from scratch, without using your production identity provider or any credential an intruder could hold.

Some attacks will get through, so the goal is to limit how far an intruder can go and how long it takes you to recover.

Attackers understand this, too. Mandiant found ransomware operators actively targeting (opens in new tab) backup infrastructure, identity services, and virtualization management planes. Keep immutable backups in a separate administrative domain, with credentials that don't depend on your production directory, and test full restores on a schedule.

To limit the blast radius, we recommend (opens in new tab) that teams authenticate and authorize every request between services as if it came from the internet. Isolate services by workload identity, with network segmentation as a backstop, and deny egress by default so that a compromised host has few places to send data. Hold the agents you deploy to the same standard, with their own identities, narrow permissions, and a sandbox.

Flexibility matters as much as hardening. If your infrastructure is defined in code and built from known-good images, you can replace a suspect host instead of cleaning it, once you’ve captured the evidence you need to investigate. If credentials are short-lived and rotation is automated, you can rotate quickly. Plan separately for signing keys, CA roots, and secrets held by third parties. Build and test the switches you would want in an emergency, such as cutting off a vendor's access, disabling a feature, or running a service in a degraded mode.

For legacy systems that can't be rebuilt, isolate them, monitor them closely, and put a date on their replacement. Migrations that were once too expensive to justify are worth considering again (opens in new tab), because models are increasingly efficient at reading old code, documenting it, writing the tests it lacks, and ensuring a migration or rewrite passes the tests.

## 4. Shorten vulnerability and patch timelines

The first step: Take your last 20 critical vulnerabilities and map where the time went between disclosure and a verified fix in production. Separate the hours spent working from the days spent waiting for an owner, an approval, a test environment, or a maintenance window.

In Verizon's latest Data Breach Investigations Report (opens in new tab), organizations fully remediated only 26% of the CISA Known Exploited Vulnerabilities found in their environments in 2025, down from 38% the year before. The median time to full resolution rose from 32 days to 43. We observed the same pressure in Project Glasswing (opens in new tab), where progress was limited by how quickly vulnerabilities could be verified, disclosed, and patched.

As of December 5, 2026, Claude models had surfaced 60,727 candidate vulnerabilities in open-source software. Anthropic had reported 5,279 of them to maintainers, and 1,424 had been patched. Source (opens in new tab).

We recommend patching critical flaws in internet-facing systems within 24 hours of a patch’s release, and other exploited or reachable vulnerabilities within days. A patch isn't the only way to get there. As we described in our previous post (opens in new tab), a configuration or security posture change can sometimes mitigate a vulnerability on its own.

Few organizations can get there by asking people to work faster. The process has to change:

- Assign every asset and repository an owner, so that findings route automatically.
- Prioritize by exploitation and reachability in your environment, using inputs like EPSS (opens in new tab) and SSVC (opens in new tab), rather than by CVSS (opens in new tab) score alone.
- Agree on classes of change that are pre-approved, such as OS updates, security fixes to dependencies, and base image rebuilds, and let them ship without slow processes like change boards.
- For routine dependency updates, pin versions and wait a reasonable period of time before adopting a new release, so that you don’t automatically ship a compromised package. Use a Software Composition Analysis (SCA) tool to scan dependencies for known risks before upgrading.
- Invest in automated tests, canary deployments, and fast rollback. Teams hesitate to patch because they fear an outage, and the way to fix that is to make a bad patch cheap to catch and undo. The resilience work we recommend above is vital here: if you can roll back or rebuild quickly, you can confidently let agents ship more patches.
- Verify the fix on the running system. A closed ticket is not evidence that the vulnerability is gone.

AI can help at each stage, by deduplicating and validating findings, writing the missing tests, and proposing fixes. Start with low-risk systems, measure how often the fixes hold, and widen the scope as the evidence supports it.

A one-time investment in a threat model and a sandbox supports a repeating cycle of discovery, verification, triage, and patching. Source (opens in new tab).

There will also be times when no patch exists. VulnCheck found that nearly 29% (opens in new tab) of the vulnerabilities first known to be exploited in 2025 were under attack on or before the day their CVE was published. Decide ahead of time which mitigations you can apply within hours, whether that is disabling a feature, restricting access, or taking a system offline. Ask your vendors how quickly they ship fixes, and write the answer into your contracts.

## 5. Require AI security review and threat modeling on every change

The first step: Take the last 10 vulnerabilities found in your own code and run an agent's review against the pull requests that introduced them. The number it catches shows how much of that work a required review could have prevented.

In April, we recommended adding AI code review to CI (opens in new tab) and blocking merges on high-confidence security findings. Make an agent's security review mandatory on every pull request, including the ones other agents write, and include infrastructure as code and pipeline configuration. Run it in advisory mode on a few repositories first and tune it until developers trust the findings, then make it a required check with a logged path for exceptions.

Keep a threat model in each repository, and update it in the same pull request as any change that affects it. Many teams threat model once at design time, and the document goes stale as the code changes. If you don't have one yet, the Claude Security plugin (opens in new tab) (beta) can read your code and draft a version for you to review.

An agent can compare each change against the model and flag a new entry point, data flow, dependency, or trust boundary that it doesn't cover, then draft the update for the author to approve. A current threat model also gives the reviewing agent the context to tell which findings matter.

## 6. Plan for faster, overlapping incidents

The first step: List the steps in your incident response plan that need a person to act. For each one, ask whether it could be decided in advance, delegated to whoever is on call, or prepared by an agent so that a person only has to approve or reject it.

Many plans assume one incident at a time and a day or two to get organized. In the fastest quarter of cases (opens in new tab) investigated by Palo Alto Networks Unit 42, attackers went from initial access to data exfiltration in 72 minutes. CrowdStrike found that criminal intruders took 29 minutes on average (opens in new tab) in 2025 to move from the first system they compromised to another, and the fastest took 27 seconds. A low-severity alert can become a serious incident before anyone has opened the ticket.

Decide and document which containment actions can run automatically, which the on-call responder can take alone, and which need an escalation. Revoking a session or isolating a laptop is easy to reverse and is a good candidate for automation. Shutting down a revenue system is a business decision, and the business should make it before the incident, with the thresholds recorded.

Do what you can in advance to make sure this is an easy call for an executive, rather than requiring further deliberation. Agents are well suited to gathering evidence, building timelines, and drafting updates. People should still own the major containment calls, disclosure, and what you tell customers.

Plan for losing the tools you respond with. Set up out-of-band communications, break-glass accounts, and offline copies of your runbooks and contact lists. Put retainers in place with an incident response firm and outside counsel, and know your notification deadlines. If AI is part of your response, confirm that it is approved for incident data and apply for Defense Access (opens in new tab) in Anthropic’s Cyber Verification Program now.

Hold a practice exercise with the key personnel involved in incident response. In an earlier guide, we suggested a tabletop with five incidents in the same week (opens in new tab), and we still think it's the right exercise. Include legal, communications, and the executives who would have to make the hard calls, and add a scenario where a key supplier or your identity provider is the one compromised. CISA's tabletop packages (opens in new tab) and NIST SP 800-61 Rev. 3 (opens in new tab) are good places to start.

## 7. Accelerate the move to post-quantum cryptography

The first step: Name an owner for your post-quantum cryptography (PQC) migration and start the inventory, covering both key exchange and signatures.

Earlier this month, the US government urged organizations to move to NIST's post-quantum standards as soon as possible, and we joined others in the industry in strongly supporting (opens in new tab) that guidance. Our joint statement with OpenAI (opens in new tab) has more background, including our plan to move our own migration up to the first half of 2027, with critical systems finishing earlier.

The NSA's guidance (opens in new tab) is written for National Security Systems, but it is a good starting point for any security team. Start with an inventory of where you use cryptography across your applications, infrastructure, and suppliers, then assess the risk, prioritize, and make changes. Agents can do much of the searching by scanning code and configurations for cryptographic libraries, algorithms, and certificates, and they can keep the inventory current as your systems change.

NIST's paper on crypto agility (opens in new tab) covers how to approach a transition to systems that can swap algorithms without major rework, which is a good idea. Much of your cryptography lives in products you buy, so ask your vendors for their timelines as well.

This work depends on the other projects in this post. A good inventory, automated certificate and key rotation, and a fast, safe path to production all make the migration shorter.

## Kick these off now

All of these projects will take time, which is the reason to start them now. Give each one a named owner, a budget line, and a metric to track:

- Observability: how long it takes to answer your 10 incident questions.
- Estate map: the share of assets with a verified owner and a recent update.
- Resilience: how long it takes to rebuild a critical service from scratch.
- Patching: the median time from disclosure to a verified fix in production.
- Security review: the share of repositories with a required agent review and a current threat model.
- Incident response: the time from first alert to containment in your last real incident or live exercise.
- PQC: the share of your systems covered by a cryptographic inventory.

Measure where you stand today, even if you won’t like the numbers, and share the results with your leadership and board. Your own baseline is usually the most useful evidence in a budget request.

We remain optimistic that AI will favor defense (opens in new tab) in the long run. How much agents can help depends on the data they can reach and how safely you can ship changes, and these seven projects aim to improve both.

We'd like to hear what you've tried in your organization, what has and hasn't worked, and where you still need support. Reach out to your account team or write to us at cyber-defenders@anthropic.com.

Article

Giving defenders the advantage in the AI transition
Read more
