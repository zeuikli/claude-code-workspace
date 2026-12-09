---
title: "Workload Authorization Grant: an open standard for secure agent access"
url: https://claude.com/resources/articles/workload-authorization-grant
slug: workload-authorization-grant
fetched: 2026-12-09 12:18 UTC
---

# Workload Authorization Grant: an open standard for secure agent access

> Source: https://claude.com/resources/articles/workload-authorization-grant

> WAG is an open standard built on OAuth that gives each agent its own traceable identity and scoped access to tools and systems.


# Workload Authorization Grant: an open standard for secure agent access

-

Category Product updates

-

Product Claude Managed Agents, Claude Tag

-

Date December 8, 2026

-

Reading time 5 min

-

ShareCopy link

Today we're introducing support for Workload Authorization Grant (WAG), an open standard built on OAuth that lets agents access tools and systems with a traceable identity and scoped access. This gives enterprises more control and visibility over their agents, making it easier to scale them securely.

WAG is co-authored by Anthropic and is supported in Claude Tag and Claude Managed Agents in beta.

## Agents need their own credentials for scalable and secure access to systems

Authorization today often assumes a person is behind every request. This works when an agent acts for one person and can use their sign-in, but it breaks down when agents work on behalf of teams and organizations, where they often rely on a shared API key or a service account. When credentials aren't tied to a single agent:

- Systems can't tell which agent is calling
- Agents often get more access than they need
- Cutting off one agent means replacing the key for all of them

With WAG, each agent gets its own short-lived credential from its platform, such as Claude Tag or Claude Managed Agents. The agent presents it to a system's authorization server, which checks that it came from a trusted platform and returns an access token. There are no shared keys, and access is scoped to the agent's permissions.

This approach gives enterprises more visibility and control. Each agent can be traced across systems and given only the access required. With no shared key, access can easily be revoked without affecting other deployments.

## Agent platforms, MCP servers, and identity providers add support

WAG is an open standard, so any agent platform, MCP server or identity provider can adopt it:

- Agent platforms issue WAGs so agents can operate across an organization with access their security team can see and control. Claude Managed Agents issues WAGs from a credential vault, so long-running agents can reach MCP servers without stored API keys. In Claude Tag, admins use federated agent access to choose which Slack channels can reach a system.
- MCP servers accept WAGs so agents can take actions in them, with every request tied to a specific agent. Datadog and PostHog support WAG in their MCP servers. Datadog's agents, built on Claude Managed Agents, use WAG to sign in to its MCP server and complete tasks for users.
- Identity providers sit between agents and MCP servers, so a server only needs to trust a company's identity provider, rather than every agent platform separately. Defakto, an agentic IdP, supports WAG today, and Okta is building support.

CVS Health uses WAG to connect agents built on Claude Managed Agents to its internal MCP servers. By adding this setup to its supported reference architecture, teams across the organization can build agents without an administrator setting each one up by hand.

## Built as an open standard

WAG is proposed as an IETF draft, co-authored by engineers from Anthropic, Defakto, Okta, OpenAI, and Ping Identity. It builds on OAuth, the standard most apps already use to grant access. We encourage developers of agent platforms and MCP servers to learn more about supporting WAG.

## Getting started

WAG is available today as a public beta in Claude Tag and a private beta in Claude Managed Agents for hosted and self-hosted deployments. To get started, explore the docs for Claude Tag or request access for Claude Managed Agents.

If you're building an MCP server, you can learn how to accept WAGs from Claude Managed Agents, or add support for any agent platform using the protocol extension.

To adopt WAG in an agent platform or other tool, read the specification and follow its development on GitHub.

## Related articles

Explore more product news and best practices for teams building with Claude.

Article Dec 8, 2026

### Claude Tag is now generally available in Slack

Tag @Claude in Slack like a teammate or have it monitor a channel to triage, investigate, and finish work alongside your team.

Claude Tag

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
