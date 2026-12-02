---
title: "Claude Managed Agents for Amazon Bedrock"
url: https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock
slug: claude-managed-agents-for-amazon-bedrock
fetched: 2026-12-02 22:21 UTC
---

# Claude Managed Agents for Amazon Bedrock

> Source: https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock

> Teams can build and deploy agents with Claude under the AWS governance controls they already use with Claude Managed Agents for Amazon Bedrock.


# Claude Managed Agents for Amazon Bedrock is now available in public preview

Build and deploy agents with Claude under the AWS governance controls you already use on Bedrock.

-

CategoryProduct updates

-

ProductClaude Managed Agents

-

DateDecember 2, 2026

-

Reading time4 min

-

ShareCopy link

Claude Managed Agents for Amazon Bedrock is now available in public preview. Bedrock customers can build autonomous agents with the infrastructure and data processing managed by AWS.

This release gives AWS customers another way to build with Claude Managed Agents, alongside Claude Platform on AWS (opens in new tab).

## Building agents with Claude on Amazon Bedrock

Claude Managed Agents (opens in new tab) is a suite of composable APIs for building and deploying agents at scale, with the harness, security controls, and infrastructure to get long-running agents into production. The harness is tuned to Claude, so tool calls, context handling, and retries match how the model behaves. Teams on Amazon Bedrock can now build with Claude Managed Agents under the governance and infrastructure they already use.

### Bedrock governance

AWS operates Claude Managed Agents for Amazon Bedrock. Your prompts, outputs, agent memory, and session history stay within AWS, and the tools and environment your agents use to run code stay in your own AWS account. Security and compliance teams can govern agents through their usual Bedrock reviews and policies. Encryption at rest, IAM policies, and CloudTrail are included.

### AWS infrastructure

Claude Managed Agents for Amazon Bedrock inherits the same AWS primitives your teams build on today, enabling them to add agents to existing workflows:

- Agent tools run in AgentCore Runtime sandboxes in your own AWS account, with one container per session.
- Agents can use files mounted from your Amazon S3 bucket, and reach MCP tools and internal systems through AgentCore Gateway, which holds credentials and applies the IAM roles you define.

## Ways to use Claude Managed Agents for Amazon Bedrock

Claude Managed Agents is ideal for long-running, complex work that spans many systems.

Developers can build agents to:

- Rewrite codebases in a new language, refactor logic, or replace outdated APIs to modernize legacy systems.
- Manage incidents, patch vulnerabilities, and write detection rules to protect against threats.
- Run experiments, analyze the results, and iterate until they reach the target to speed up research.
- Gather evidence, test controls, and report what needs to be fixed when running audits.

While Claude Managed Agents for Amazon Bedrock can serve any industry, public sector teams in particular will find it effective at putting agents to work on tasks like preparing benefits cases for staff review, document processing, or IT modernization, all under the AWS security controls they already run.

Early access customers include Above Security, Ripple, Nomura Research Institute, and KnowBe4, and they have been building and testing agents for complex, long-running work, including tasks with approval steps.

“Claude Managed Agents for Amazon Bedrock lets us run an advanced agent platform inside the AWS controls we already rely on, such as IAM roles, VPC endpoints, and endpoint policies. In our evaluation, agents ran in a closed VPC with no internet access, and asynchronous business workflows with human approval resumed correctly after waiting overnight. For industries where both data location and where inference runs matter, we expect this service to have a major impact.”

Yuki Kitamura, General Manager, AI Solution Promotion Department

“At Ripple, we’re integrating AI agents into our engineering workflows to accelerate software development while maintaining control over security and approvals. With Claude Managed Agents for Amazon Bedrock, we were able to move from initial testing to running scheduled release and post-deployment review agents in a matter of days.”

Zach Taylor, Senior Staff Engineer

“Security is what KnowBe4 sells, so our agents have to meet the same bar. With Claude Managed Agents for Amazon Bedrock, Amazon Bedrock operates the agent loop and our agents’ tools stay in our own AWS account, all of it with the IAM, VPC, and audit controls we already use. In early testing, we saw measurable improvements to our software factory without building the orchestration ourselves.”

Brandon Vicinus, Senior Director of Enablement Engineering

“We moved Discovery, one of our most demanding agents, onto Claude Managed Agents for Amazon Bedrock in a few days. We were able to keep every tool we have already built on AWS, and matched its accuracy at 41% lower model cost with every session leaving a trail in AWS CloudTrail.”

Amir Boldo, CPTO, Above Security

“Claude Managed Agents for Amazon Bedrock lets us run an advanced agent platform inside the AWS controls we already rely on, such as IAM roles, VPC endpoints, and endpoint policies. In our evaluation, agents ran in a closed VPC with no internet access, and asynchronous business workflows with human approval resumed correctly after waiting overnight. For industries where both data location and where inference runs matter, we expect this service to have a major impact.”

Yuki Kitamura, General Manager, AI Solution Promotion Department

“At Ripple, we’re integrating AI agents into our engineering workflows to accelerate software development while maintaining control over security and approvals. With Claude Managed Agents for Amazon Bedrock, we were able to move from initial testing to running scheduled release and post-deployment review agents in a matter of days.”

Zach Taylor, Senior Staff Engineer

“Security is what KnowBe4 sells, so our agents have to meet the same bar. With Claude Managed Agents for Amazon Bedrock, Amazon Bedrock operates the agent loop and our agents’ tools stay in our own AWS account, all of it with the IAM, VPC, and audit controls we already use. In early testing, we saw measurable improvements to our software factory without building the orchestration ourselves.”

Brandon Vicinus, Senior Director of Enablement Engineering

“We moved Discovery, one of our most demanding agents, onto Claude Managed Agents for Amazon Bedrock in a few days. We were able to keep every tool we have already built on AWS, and matched its accuracy at 41% lower model cost with every session leaving a trail in AWS CloudTrail.”

Amir Boldo, CPTO, Above Security

“Claude Managed Agents for Amazon Bedrock lets us run an advanced agent platform inside the AWS controls we already rely on, such as IAM roles, VPC endpoints, and endpoint policies. In our evaluation, agents ran in a closed VPC with no internet access, and asynchronous business workflows with human approval resumed correctly after waiting overnight. For industries where both data location and where inference runs matter, we expect this service to have a major impact.”

Yuki Kitamura, General Manager, AI Solution Promotion Department

“At Ripple, we’re integrating AI agents into our engineering workflows to accelerate software development while maintaining control over security and approvals. With Claude Managed Agents for Amazon Bedrock, we were able to move from initial testing to running scheduled release and post-deployment review agents in a matter of days.”

Zach Taylor, Senior Staff Engineer

1/4

## Choosing the right deployment option for your business

AWS customers can run Claude Managed Agents two ways. The difference is who operates the service and processes the data.

Claude Managed Agents for Amazon Bedrock is the right fit for enterprises that need AWS as their data processor or want inference kept in a supported geography. AWS operates the service.

Claude Managed Agents on Claude Platform on AWS is the right fit for teams that want the full Claude Platform, with new features typically available the day they launch. Anthropic operates the service and processes the data. Access and billing run through your AWS account, and usage counts toward your AWS commitments.

Claude Managed Agents is also available on the native Claude Platform, with Anthropic running the infrastructure. You can also run agents in your own environment with self-hosted Claude Managed Agents, in private beta.

## Getting started

There's no additional charge for Claude Managed Agents. You pay existing Amazon Bedrock pricing for Claude model usage, including your agents' usage, and existing pricing for the AWS resources your agents use, all billed through your AWS account.

To learn more and deploy your first agent, read the Claude Managed Agents documentation (opens in new tab) or the Amazon Bedrock documentation (opens in new tab).

## Related articles

Explore more product news and best practices for teams building with Claude.

ArticleDec 2, 2026

### Run Claude on premises via AWS AI Factories

Access Claude’s family of models in your own data center, on infrastructure built and operated by AWS.

Claude Platform

ArticleNov 30, 2026

### Claude projects are now in beta on Team and Enterprise plans

Start one conversation, and Claude runs the work in parallel threads.

ArticleNov 30, 2026

### Verified U.S. public sector cyber defenders can now find and fix hidden vulnerabilities with Claude Mythos in AWS GovCloud

Verified U.S. public sector security teams can now use Claude Mythos 5.2, Opus 5.5, and Sonnet 5.5 for cyber defense, available in AWS GovCloud (US).

Claude Platform

ArticleNov 24, 2026

### Turn artifacts into Mac and Windows apps

Open the artifacts you use every day like any other app, and let them do more on your computer

Claude apps
