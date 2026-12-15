---
title: "Introducing a model router for Claude Enterprise"
url: https://claude.com/resources/articles/auto-model-router
slug: auto-model-router
fetched: 2026-12-15 19:58 UTC
---

# Introducing a model router for Claude Enterprise

> Source: https://claude.com/resources/articles/auto-model-router

> A model router for the unified Claude experience, which brings chat and Cowork together, is available today in beta for Claude Enterprise.


# Introducing a model router for Claude Enterprise

-

Category Product updates

-

Product Claude Enterprise, Claude apps

-

Date December 14, 2026

-

Reading time 5 min

-

ShareCopy link

A model router for the unified Claude experience, which brings chat and Cowork together, is available today in beta for Claude Enterprise. Once an admin turns it on, Auto becomes the default in the model picker. Claude then reads the first message of each new chat to choose the model (Claude Haiku 5.5, Sonnet 5.5, or Opus 5.5) and effort level.

People use Claude for everything from fixing grammar to building a strategic plan, and it isn’t always clear which model to choose. To manage cost, some organizations set one default model for all users or limit access to frontier models, but that can also keep employees from using a more capable model when their work calls for one.

The model router is designed to match the model to the task, so complex work gets a more capable model and simple work doesn't use more than it needs. That helps balance cost and intelligence, and team members don't have to choose a model for every chat.

“From a rollout perspective, the new model router takes away a decision we’d otherwise have to train every user on. Staff get the right model for the job without having to think about it.”

Dan Powell Head of Platform, Tourplan

### Matching the model to the task

At launch, Auto picks a model based on the type of work in the first message:

- Haiku 5.5 takes on short, simple tasks, such as summarizing an email thread, extracting data, or fixing grammar.
- Sonnet 5.5 handles everyday work, such as drafting documents, updating records across connected apps, and completing finance and accounting tasks.
- Opus 5.5 takes on multi-step or high-stakes work, such as data analysis, and strategy and planning.

How Auto matches models to tasks may change over time, including as new models become available.

Auto picks a model once there's a specific task, such as drafting a document or analyzing data. If a chat opens with a greeting like "Hi, Claude" or a general question, it usually starts on Sonnet 5.5 until there's a task to match. Once it picks, the rest of the conversation generally stays on that model to preserve the prompt cache. With prompt caching, Claude can reuse the earlier conversation, typically at about 5–10% of the standard input cost, instead of reprocessing it with every message. Each model has its own cache, so switching mid-chat means reprocessing the full conversation at a higher cost.

Once admins enable Auto, it becomes the default in the model picker for members who have access to it. Team members can still switch to any other model available to them.

## Managing cost

Auto’s impact on cost depends on your organization’s mix of work and the models you use today. Organizations with more complex work may see more Opus usage, while those with simpler work may see more Sonnet and Haiku. In Anthropic’s testing, Auto was roughly cost neutral overall, though results varied by organization. Those that previously defaulted to smaller models, like Sonnet or Haiku, tended to pay slightly more after enabling Auto.

Organizations can use the model router in place of other model controls, such as defaulting everyone to a smaller model or restricting access to frontier models. Although Auto isn’t designed to cost less than those controls, it helps you direct frontier model spend to the work that benefits most.

There’s no additional charge for using the router, and each chat session is billed at the standard rate for the model Auto picks.

## Measuring impact

Admins can see how Auto is working for their organization on a new page in Analytics, which shows how many members and chats use Auto, which models handle those chats, and how usage and spend have changed since Auto was enabled.

## Managing Auto access

Auto is opt-in only. Admins can turn it on for the whole organization or for custom roles, and it becomes the default in the model picker for those team members.

Turning on Auto overrides any model and effort limits you’ve set for Haiku 5.5, Sonnet 5.5, and Opus 5.5 in the unified Claude experience, so members with Auto can use all three models. Your limits for other models, including Fable, won’t change.

Members on Efficient mode don’t have access to Auto, and it isn’t yet available for some organizations, including those that use zero data retention, a HIPAA-ready configuration, or customer-managed encryption keys.

## Getting started

Visit the Help Center to learn how to turn on Auto for your organization.

## Related articles

Explore more product news and best practices for teams building with Claude.

Article Dec 15, 2026

### Making Claude Science easier to use and share

Researchers can now use Claude Science alongside their other projects and tools in Claude.

Claude Science

Article Dec 15, 2026

### Bringing Salesforce into Claude

Sellers can now research companies, prep for calls, review pipeline, and draft CRM updates with our new Salesforce in Claude plugin.

Claude Enterprise

Article Dec 14, 2026

### Make your own phone widgets with Claude

You can now ask Claude to build custom widgets for your iPhone, iPad, or Android Home Screen. Widgets are available in beta on Pro, Max, and Ultra plans. Update the Claude app to get started.

Claude apps

Article Dec 10, 2026

### Work has a new rhythm with Claude Duet

Claude Duet is now out of research preview and available in more than 150 countries for Pro, Max, Ultra, and Team plans, with no waitlist. We're working to bring it to the EEA, the UK, and Switzerland next.

Claude Duet
