---
title: "Claude Tag is now generally available in Slack"
url: https://claude.com/resources/articles/claude-tag-generally-available-in-slack
slug: claude-tag-generally-available-in-slack
fetched: 2026-12-09 12:18 UTC
---

# Claude Tag is now generally available in Slack

> Source: https://claude.com/resources/articles/claude-tag-generally-available-in-slack

> Claude Tag is now generally available in Slack, so teams can hand Claude work in a thread while admins control access, oversight, and spend.


# Claude Tag is now generally available in Slack

Tag @Claude in Slack like a teammate or have it monitor a channel to triage, investigate, and finish work alongside your team.

-

Category Product updates

-

Product Claude Tag

-

Date December 8, 2026

-

Reading time 6 min

-

ShareCopy link

Claude Tag is now generally available in Slack, so you can tag @Claude in a thread and hand it work where your team already chats.

When you invite Claude to a channel, it can understand conversations and threads, so it can jump in or take on work without needing anyone to explain the larger context. Claude participates like another member of the team and adapts as new messages come in, so your team can steer it together or it can pick up where somebody left off.

Today, more than 20,000 organizations in over 100 countries use Claude Tag each week, and they have new capabilities and admin controls we've added since its initial beta (opens in new tab) release in June. Users can let Claude use their personal connectors (opens in new tab) for their own requests and add it to group DMs. Admins can now turn Claude Tag on in Slack Connect channels (opens in new tab). On Enterprise, admins also get delegated administration and the Claude Tag API (opens in new tab), in beta, to manage Claude Tag and its access.

## What teams get done in a thread

Claude decides when to step in based on the channel's recent messages, its memory, and the instructions your team gives it. It keeps notes for each channel that members can correct, so over time it builds up context on how your team works and draws on it to decide whether to join in untagged (opens in new tab). To turn that off, set the channel to Only when @-mentioned.

With specific instructions, given simply by talking to it, Claude can take on more behaviors and roles unique to your organization. An engineering team with GitHub connected can report a bug and get a draft pull request back (opens in new tab). With a warehouse like Snowflake connected, anyone in the channel can ask a data question in plain language and get a query and a chart (opens in new tab), the way our own teams do.

Many teams have set up Claude to be their first responders for triaging and investigating on-call alerts, bug reports, and support requests. About four in five of its incident investigations start without anyone tagging it.

Once you set it up to watch your alerts (opens in new tab), Claude can investigate with the tools you’ve connected, and when it picks up an alert it typically replies in under a minute.

“Our teams are using Claude Tag to move from a production alert in Slack to investigation, a pull request, human review, and ultimately resolution,” said Alex Devkar, SVP of Engineering and Analytics at Carvana. Alert volume in its retail science channel dropped 56% (opens in new tab) as Claude helped teams address recurring root causes rather than clear the same alerts over and over.

When roughly 44 tests on one of our own new services at Anthropic stopped running, Claude traced it to a feature flag (opens in new tab) turned on that morning and confirmed the error rate was back to baseline once the team reverted it.

## Roll it out with control and visibility

Claude starts with no access of its own to your external systems, and admins choose which channels share each connector they add. The first credential saved for a service on the connectors tab applies across all of Slack. Each member can also connect their own accounts, like a calendar, drive, or a CRM, so Claude can do more for them. Claude can be set up to work in channels under its own service accounts (opens in new tab) that show in each tool's audit log, and anything it does with a member's own connectors is recorded under that member's name.

Anthropic-hosted channel sessions run in a sandbox, and the credentials admins add aren't placed in it. By default, Claude can search public channels it isn't in. An Owner can limit that search access, and search doesn't include private channels.

Anyone in the paired workspace can tag Claude until an Owner limits it (opens in new tab), and it stays off in guest and Slack Connect channels until an admin turns it on. A permission checker in channels can also flag or stop an action Claude is about to take.

Adding Claude to Slack has no per-seat charge, and work in channels and group DMs bills by usage under spend limits (opens in new tab) where available. One-to-one DMs from a connected account bill to that person's seat, outside those limits.

## Getting started

Claude Tag is available on Team and Enterprise plans. An Owner sets up Claude Tag and turns it on (opens in new tab) by pairing your workspace and setting a spend limit. Team plans buy usage credits first.

Claude Tag isn't available to organizations with zero data retention, customer-managed encryption keys, or the HIPAA configuration for Claude Code and Cowork, and it doesn't support data residency. It isn't covered by the BAA, so it's only for work that doesn't involve protected health information. The Help Center (opens in new tab) and security and data docs (opens in new tab) cover the details.

Start with a busy triage or on-call channel: add Claude there and tag it on the next request.

## Related articles

Explore more product news and best practices for teams building with Claude.

Article Dec 8, 2026

### Workload Authorization Grant: an open standard for secure agent access

Claude Managed Agents Claude Tag

Article Dec 8, 2026

### Bringing QuickBooks Financial Platform into Claude

Intuit’s QuickBooks and Accountant Suite plugins let businesses and accountants manage their books in Claude and review changes before they're saved.

Claude

Article Dec 2, 2026

### Claude Managed Agents for Amazon Bedrock is now available in public preview

Build and deploy agents with Claude under the AWS governance controls you already use on Bedrock.

Claude Managed Agents

Article Dec 2, 2026

### Run Claude on premises via AWS AI Factories

Access Claude’s family of models in your own data center, on infrastructure built and operated by AWS.

Claude Platform
