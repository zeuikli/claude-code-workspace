---
title: "Offer zero data retention with Enterprise Frontier Safeguards to your eligible customers"
url: https://claude.com/resources/articles/offer-zero-data-retention-with-enterprise-frontier-safeguards
slug: offer-zero-data-retention-with-enterprise-frontier-safeguards
fetched: 2026-12-18 06:11 UTC
---

# Offer zero data retention with Enterprise Frontier Safeguards to your eligible customers

> Source: https://claude.com/resources/articles/offer-zero-data-retention-with-enterprise-frontier-safeguards

> Companies building products on Claude can now offer eligible customers zero data retention with Enterprise Frontier Safeguards, in public beta.


# Offer zero data retention with Enterprise Frontier Safeguards to your eligible customers

-

Category Product updates

-

Product Claude Platform

-

Date December 17, 2026

-

Reading time 2 min

-

ShareCopy link

Companies building products on Claude can now offer their eligible customers zero data retention (ZDR) with Enterprise Frontier Safeguards (EFS), available today in public beta. Your customers can get access to our most capable models, like Claude Fable 5.2, in your products with ZDR and automated safety monitoring to help detect sophisticated misuse.

We've been developing EFS with over 100 customers, including a quarter of the Fortune 100. Previously, EFS ZDR only covered a company's internal use of Claude. Customers like Blitzy, Grok Build, and Harvey have been working to bring it to their customers in private beta. Now you can offer it to your customers in the products you build on the Claude Platform, whether that's a coding agent, an analytics tool, a contract review tool for legal teams, or a research tool for financial teams.

“For our banking customers, zero data retention isn’t optional. With Enterprise Frontier Safeguards, we see a path to safely bringing eligible customers Claude’s most capable models while maintaining their requirements.”

Sid Pardeshi, CTO

“Client confidentiality and security are fundamental to legal work, and we take that responsibility as seriously as the teams we serve. Enterprise Frontier Safeguards lets us offer customers access to frontier models with strong safety controls and zero data retention.”

John LaBarre, Chief Legal Officer

“Financial institutions need access to the most capable AI models and confidence that those capabilities can be deployed safely. We’re excited to work with Anthropic on Enterprise Frontier Safeguards to bring more frontier AI capabilities to our clients.”

Strib Walker, Head of Product

## Offer ZDR to your customers

To offer legacy ZDR safely, we've historically relied on classifiers that screen individual requests for misuse. But sophisticated attacks generally span multiple queries, so any single request might look harmless on its own. To catch attacks like these, we use an additional defensive layer called automated safety monitoring. This layer looks for patterns of misuse across many requests. Through EFS, Anthropic can provide automated safety monitoring without storing any customer data. Instead, automated safety monitoring analyzes data stored entirely on infrastructure controlled by your customers or your company.

Automated safety monitoring can help businesses detect intentional misuse that could lead to serious harm (like offensive cyber operations). It can also help detect agents that take actions beyond a user's intentions.

With EFS, your customer or your company brings the storage for inputs and outputs, and neither Anthropic nor your cloud provider keeps a copy once it's delivered there. This provides the following guarantees:

- Zero data retention. Neither Anthropic nor your cloud provider retains your customers' data. The storage owner (your customer or your company) configures access policies and audit logging, and encrypts safety data with its own keys.
- No human review by Anthropic or your cloud provider. Only automated safety monitoring and the storage owner access stored inputs and outputs.
- We never train on your data. Inputs and outputs are used only for automated safety monitoring, never for model or classifier training.

To offer EFS ZDR, both your company and your customers need to be eligible. See the documentation for details on eligibility.

If you or your customers aren't eligible yet, you can register interest or talk to your account team. In the meantime, those customers can use Claude's most capable models in your product under the default data retention policy.

## How it works

With EFS ZDR, you control who manages the storage and assign each customer a User Profile. Automated safety monitoring then looks for misuse and flags potential risks as Safety Cases for the storage owner to review.

### Choose who manages the storage and the reviews

You have two options for who manages the storage and responds to Safety Cases:

- Your customer manages. Your customer stores safety data in its own cloud account, and its team reviews cases. This takes more setup and gives the customer more control. Your team can only see the Safety Cases, which don't include your customer's inputs and outputs. With this option, your customer has EFS ZDR.
- You manage. Your team stores safety data and reviews cases on your customers' behalf, which means less setup for each customer. Your team can access the flagged inputs and outputs. With this option, your company has EFS ZDR.

With either option, the storage owner can use Amazon S3 or Google Cloud Storage in its own account, billed by its cloud provider as usual for storage, reads, writes, key operations, and any network transfer.

### Assign each customer a User Profile

A User Profile is an ID for each customer that you send with every request you make on their behalf, so we can tell your customers' traffic apart. It doesn't need to include the customer's name, and you don't need to send us one. You mark which customers are eligible, then route their requests to an EFS workspace. If we ever need to act on misuse under our Usage Policy, User Profiles let us restrict a single customer instead of your whole organization. You don't need User Profiles for your company's internal use of Claude.

### Review Safety Cases

When automated safety monitoring finds a risk, it creates a Safety Case for your customer or your team to review, depending on your implementation. Customers who manage the storage can access cases from their cloud storage. You can read them through an API (where supported) or, if you manage the storage, from your cloud storage. Safety Cases can also be integrated with security information and event management systems. Only the team that manages the storage can access flagged inputs and outputs. No one at Anthropic or the cloud provider sees inputs and outputs.

## Get started

You can offer EFS ZDR to your eligible customers in public beta on the native Claude Platform, Claude Platform on AWS, Amazon Bedrock, and Claude on Google Cloud. Support for Microsoft Foundry is coming soon.

Companies eligible to offer EFS ZDR will be notified with instructions on how to get started. Read the developer docs to learn how to set up EFS and the security whitepaper for how the architecture works. You can also deploy EFS through consulting partners like Accenture, KPMG, and PwC.

## Keep exploring

Explore more product news and best practices for teams building with Claude.
Explore all resources

Article Dec 17, 2026

### Talk instead of type with Claude in more apps and languages

Dictate in almost any app on your computer, have Claude help you write, and translate conversations out loud.

Claude apps

Article Dec 16, 2026

### Let users sign up and connect to your plugin with their Claude account

Developers can now add Claude as a sign in option for their plugin. Available today in beta.

Claude apps

Article Dec 16, 2026

### Advancing Claude for Microsoft 365

Claude Enterprise

Article Dec 15, 2026

### Making Claude Science easier to use and share

Researchers can now use Claude Science alongside their other projects and tools in Claude.

Claude Science

Article Dec 15, 2026

### Bringing Salesforce into Claude

Sellers can now research companies, prep for calls, review pipeline, and draft CRM updates with our new Salesforce in Claude plugin.

Claude Enterprise

Article Dec 14, 2026

### Introducing a model router for Claude Enterprise

Claude Enterprise

1 more: Claude appsClaude apps

View more
