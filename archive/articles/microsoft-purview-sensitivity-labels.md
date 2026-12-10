---
title: "Claude Enterprise supports Microsoft Purview sensitivity labels (MIP)"
url: https://claude.com/resources/articles/microsoft-purview-sensitivity-labels
slug: microsoft-purview-sensitivity-labels
fetched: 2026-12-10 15:00 UTC
---

# Claude Enterprise supports Microsoft Purview sensitivity labels (MIP)

> Source: https://claude.com/resources/articles/microsoft-purview-sensitivity-labels

> Apply the classification your company uses for files and email to how your employees use Claude.


# Claude Enterprise supports Microsoft Purview sensitivity labels (MIP)

-

Category Product updates

-

Product Claude Enterprise, Claude apps

-

Date December 9, 2026

-

Reading time 5 min

-

ShareCopy link

Claude Enterprise now supports Microsoft Purview sensitivity labels (MIP), so you can apply the classification your company already uses for files and email to how your employees use Claude. You can block labeled content in the Microsoft 365 connector and in Claude for Microsoft 365, check files uploaded to chats and projects in real time with inference hooks, and see labels retroactively on uploaded files in the Compliance API.

The security center is also now generally available for Claude Enterprise, and admins can view their organization's connectors through the Admin API and Compliance API in beta.

### Block labeled files and emails in the Microsoft 365 connector and Claude for Microsoft 365

Owners can now choose which Microsoft Purview sensitivity labels to block. Connect your Microsoft Entra tenant in Organization settings, pick your labels, and Claude won’t act on files and email that have them in the Microsoft 365 connector or Claude for Excel, PowerPoint, Word, and Outlook. One list covers both the Microsoft 365 connector and the add-ins for each Office app.

When Claude tries to open a blocked file or email through the Microsoft 365 connector, Claude gets a notice instead of the content. In the add-ins, people see a message that Claude is unavailable for that document or email. Blocking a label doesn't change anyone's access in Microsoft 365.

Label blocking depends on the labels Microsoft reports and doesn't cover all files or surfaces, so review the Help Center to learn more about its limitations.

### Check files uploaded to chats and projects with inference hooks

Inference hooks connect Claude to the data security tools your organization already uses. With file checks, now in beta, your tools can allow or deny a file based on its Microsoft Purview sensitivity label or its content when someone attaches it in a chat or project, including chats in the unified Claude experience. Denied files aren't stored or passed to Claude.

You set the rules in your own tools. File checks are off by default for existing inference hook customers, and sending file content is a separate setting, so you can check labels without sending the file itself. File checks don't cover every file or every Claude surface. See our documentation for what is and isn't checked.

### See labels on uploaded files in the Compliance API

Your team can also see labels after a user uploads a file. For Word, Excel, PowerPoint, and PDF files, the upload event in the Compliance API's Activity Feed can now include the IDs of sensitivity labels read from the file. Not every label or upload is covered. The IDs appear in a new field on upload events, so your SIEM can read them from the same feed, with no new endpoint. For example, you can set an alert for the ID of your Highly Confidential label.

### Review your security posture in the security center

Beyond sensitivity labels, the security center is now generally available for Claude Enterprise customers. It compares your organization's settings for Claude Enterprise with Anthropic's configuration best practices. You can see each control's status, record attestations for controls Claude can't check, and download a PDF report. With role-based access controls, you can now create a custom role, such as a security auditor, that lets people view the security center without making them an Owner. Learn more about the security center.

### View your organization's connectors in the Admin API and Compliance API

Admins can now use the Admin API and Compliance API to see how each connector in their organization is configured, who created it, and who last updated it. This is available in beta for Claude Enterprise, excluding HIPAA-ready organizations.

### Getting started

Label blocking is generally available for Claude Enterprise, while file checks, label IDs in the Compliance API, and connector visibility are in beta, with availability varying by organization.

## Related articles

Explore more product news and best practices for teams building with Claude.

Article Dec 9, 2026

### Keep agents working while they wait for tools

Claude Platform Claude Managed Agents

Article Dec 9, 2026

### Find and build on artifacts your coworkers share

A new Explore page helps your team find what coworkers share, plus a public page for ideas

Claude apps

Article Dec 8, 2026

### Claude Tag is now generally available in Slack

Tag @Claude in Slack like a teammate or have it monitor a channel to triage, investigate, and finish work alongside your team.

Claude Tag

Article Dec 8, 2026

### Workload Authorization Grant: an open standard for secure agent access

Claude Managed Agents Claude Tag
