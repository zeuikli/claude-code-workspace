---
title: "New ways to build with Claude on AWS"
url: https://claude.com/resources/articles/new-ways-to-build-with-claude-on-aws
slug: new-ways-to-build-with-claude-on-aws
fetched: 2026-12-02 22:21 UTC
---

# New ways to build with Claude on AWS

> Source: https://claude.com/resources/articles/new-ways-to-build-with-claude-on-aws

> Claude Managed Agents for Amazon Bedrock and Claude via AWS AI Factories give AWS customers new options for where Claude runs and who operates it.


# New ways to build with Claude on AWS

Claude Managed Agents for Amazon Bedrock and Claude via AWS AI Factories give customers more choice in how they build agents and where they deploy Claude.

-

CategoryEnterprise

-

ProductClaude Managed Agents

-

DateDecember 2, 2026

-

Reading time6 min

-

ShareCopy link

This week at re:Invent, we’re announcing two new ways to build with Claude on AWS: Claude Managed Agents for Amazon Bedrock and Claude via AWS AI Factories.

Claude Managed Agents for Amazon Bedrock (opens in new tab) lets teams build and run agents that can work for hours at a time, with AWS operating the service and processing the data.

Claude via AWS AI Factories (opens in new tab) brings Claude models into a customer’s own data center, on infrastructure that AWS deploys and operates.

## New: Claude Managed Agents for Amazon Bedrock

Running an agent for hours usually means building an environment to run it and a way to save its progress. With Claude Managed Agents for Amazon Bedrock, now in public preview, AWS operates the service that handles both. Teams can build with Claude Managed Agents under the AWS governance controls they already use, including IAM to manage agent access and CloudTrail to log activity.

Claude Managed Agents is ideal for long-running complex work that spans many systems. A manufacturer, for example, could build an agent to move a decades-old system to a modern language while its engineers review the changes. A financial services firm could use an agent to test controls ahead of an audit and report what needs fixing. Software companies could build agents into their own products for their customers, like a project management tool where an agent drafts a campaign brief based on a project’s tasks and files, and then returns it for review.

## New: Claude via AWS AI Factories

Regulation and sovereignty rules require some organizations to keep their most sensitive data in their own data centers, where Claude hasn't been available until now. With Claude via AWS AI Factories, AWS and Anthropic are bringing Claude models on premises for the first time.

Customers will have access to Claude Opus, Claude Sonnet, and Claude Haiku models. Access to Claude Fable will vary by geography. With AWS AI Factories, inference runs entirely in the customer’s own data center, so prompts and outputs stay on premises by default.

For example, a bank operating in a country where regulations require account records to remain in its own data centers could work with Claude for critical work, like fraud prevention or anti-money laundering investigations that need to correlate sensitive financial activity across millions of transactions.

## Enterprise Frontier Safeguards for AWS customers

As customers decide how to build with Claude on AWS, many in regulated industries like financial services and healthcare need to prevent misuse of AI, without giving up control over where their data is stored or who has access to it. Enterprise Frontier Safeguards (EFS), developed with more than 100 customers and with cloud partners including AWS, provides state-of-the-art detection of sophisticated misuse while remaining compatible with zero data retention (ZDR). With EFS, automated safety monitoring analyzes data stored directly on infrastructure controlled by the customer.

EFS is in public beta for eligible customers and will also be available in AWS AI Factories. On Amazon Bedrock, AWS operates the safeguards. Once the customer connects its own Amazon S3 bucket, prompts and responses stay within the AWS boundary, in storage the customer controls, and findings go to the customer’s own team. Neither Anthropic nor AWS retains the customer’s data. EFS doesn't currently cover Claude Managed Agents sessions.

## Other ways to build with Claude and AWS

Many companies choose based on who will work with Claude, whether that’s developers building products or employees doing everyday work. They also consider whether they want AWS or Anthropic to operate the service. Customers can combine options as their needs change.

- Claude on Amazon Bedrock: Developers build with Claude models through AWS’s own service. This option suits customers that want AWS as their data processor or inference kept in a supported geography, and it includes select models in AWS GovCloud (US).
- Claude Platform on AWS: Developers can access the full Claude Platform, operated by Anthropic. New features and betas typically arrive the same day as on the native Claude Platform.
- Claude Enterprise in AWS Marketplace: Companies can give employees Chat, Claude Cowork, and Claude Code in a single seat, with enterprise admin controls.
- Claude Desktop on Amazon Bedrock: Employees work in the Claude desktop app, including Chat, Claude Cowork, and Claude Code, with requests running through Amazon Bedrock in the company’s own AWS account.

To get started, contact your AWS or Anthropic account team.

## Related articles

Explore more product news and best practices for teams building with Claude.

ArticleNov 12, 2026

### J. Crew brings its signature approach to styling to life with Claude

J.Crew's new Style Advisor uses Claude to offer a more personalized way to shop online, with complete looks instead of individual products.

Claude Code

ArticleNov 9, 2026

### JPMorganChase expands Claude Code to more employees across the firm

Claude Code

ArticleOct 28, 2026

### IDC brings Quanta into Claude and adopts Claude across the company

IDC integrated Claude as part of its Quanta platform, and it has rolled Claude out across its own business

Claude CoworkClaude Code

1 more: Claude EnterpriseClaude Enterprise

ArticleOct 21, 2026

### HCLTech joins the Claude Partner Network as a Global Premier partner

HCLTech will bring Claude into the solutions it provides for banks, hospitals, telecom companies, and manufacturers.
