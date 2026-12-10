---
title: "Keep agents working while they wait for tools"
url: https://claude.com/resources/articles/async-tools
slug: async-tools
fetched: 2026-12-10 15:00 UTC
---

# Keep agents working while they wait for tools

> Source: https://claude.com/resources/articles/async-tools

> Async tools let Claude keep working while a tool runs. Generally available in the Messages API, and also available in Claude Managed Agents.


# Keep agents working while they wait for tools

-

Category Product updates

-

Product Claude Platform, Claude Managed Agents

-

Date December 9, 2026

-

Reading time 3 min

-

ShareCopy link

Today we're launching async tools, generally available in the Messages API. Async tools are also available in Claude Managed Agents, which is in public beta. With async tools, waiting for one tool no longer holds up the rest of the task, so Claude can keep working while a build or test run finishes.

## How async tools work

Without async tools, Claude waits for the result of every tool call before it continues. With async tools, your application can tell Claude that a result is coming later, so Claude can move on to other work. For example, say you ask Claude to run a 20-minute test suite and write unrelated release notes. Instead of waiting for the tests to finish, Claude can write the notes while they run.

Your application tells Claude that the tests are still running, and Claude moves on to the release notes. When the tests finish, your application sends the results, and Claude can look into any failures.

Running tests, analyzing large datasets, and searching across many documents are good uses for async tools, as long as Claude has other work to do while tool calls run. You can keep your existing tool definitions and decide, call by call, which results to send later.

In Claude Managed Agents, turn on async tools when you create a session, and Claude and its subagents can keep working while their tools run. Claude can also respond to your messages in the meantime.

## Getting started

Async tools are available on Claude Opus 4.8 and newer models. You can use async tools in both the Messages API and Claude Managed Agents on the Claude Platform, Claude Platform on AWS, and Claude Models on Google Cloud (Anthropic managed). On Amazon Bedrock, Claude Models on Google Cloud (Google managed), and Microsoft Foundry, async tools are available only in the Messages API.

To add async tools to your agent, read the documentation.

## Related articles

Explore more product news and best practices for teams building with Claude.

Article Dec 9, 2026

### Find and build on artifacts your coworkers share

A new Explore page helps your team find what coworkers share, plus a public page for ideas

Claude apps

Article Dec 9, 2026

### Claude Enterprise supports Microsoft Purview sensitivity labels (MIP)

Claude Enterprise Claude apps

Article Dec 8, 2026

### Claude Tag is now generally available in Slack

Tag @Claude in Slack like a teammate or have it monitor a channel to triage, investigate, and finish work alongside your team.

Claude Tag

Article Dec 8, 2026

### Workload Authorization Grant: an open standard for secure agent access

Claude Managed Agents Claude Tag
