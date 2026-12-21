# What changed with Copilot in the cloud




Copilot in the cloud brings conversations and delegated work together in a single experience on GitHub.com and GitHub Mobile. Developers can ask questions about a repository and request changes in the same conversation. The October 28, 2026, update brought these activities under one policy so your enterprise can enable and govern them together. See the [launch announcement in the GitHub Changelog](https://blog.github.com/changelog/2026-10-28-work-from-anywhere-with-a-new-connected-copilot-cloud-experience/).

Cloud sandboxes provide isolated, GitHub-managed environments for this work, rather than using developers' machines. Developers can run sessions in parallel, continue them across clients, and leave work running when they disconnect.

Enterprise managed settings give you central control over agent autonomy and third-party data access in cloud sandboxes. Firewall settings provide separate controls for outbound network access.

Cloud sessions are scoped to one organization or a user's personal repositories by default, with repository permissions governing access. Where an organization requires single sign-on (SSO), users must authenticate with SSO to access associated session data. The audit log records agent actions and identifies who initiated them.

Model usage draws on your Copilot plan's AI credits, while sandbox compute uses the account's included compute allowance. Separate budgets let you limit additional spending on model usage and sandboxes.

## What changed for administrators?

* **One policy controls access, with a separate mobile control.** The **Copilot in the cloud** policy covers web and mobile conversations and delegated work. You can enable it for all or selected organizations. Its **Copilot in GitHub Mobile** child policy lets you turn off mobile access without affecting other surfaces.

* **Repository access controls both activities.** The organization's existing repository selection now determines which repositories people can chat about as well as delegate work in. See [How your existing settings were migrated](#how-your-existing-settings-were-migrated).

* **Cloud sessions have different environments and costs.** Supported enterprise managed settings now also apply to cloud sessions, depending on where a session runs. Cloud sandboxes are the default when developers can choose an environment. Billing for cloud sandbox use began on November 23, 2026, and is separate from model usage. See [Where sessions run](#where-sessions-run).

## How your existing settings were migrated

The **Copilot in the cloud** policy replaced the separate policies for chatting on GitHub.com, chatting on GitHub Mobile, and assigning work to Copilot. To see which organizations can use the feature now, check the current policy in your enterprise's **AI controls** tab. If your enterprise lets organizations decide, check the policy in your organization's Copilot settings.

Your organization's **Repository access** selection carried over. If you previously excluded a repository from delegated work, it remains excluded even when the new policy is enabled. People cannot chat with Copilot about that repository on GitHub.com or GitHub Mobile.


### If you can no longer chat with Copilot about a repository

If the cloud policy is enabled but people can't chat about a repository, ask an organization owner to check **Repository access** under **Copilot** > **Cloud** in the organization's settings. To restore access to one repository, include it in **Selected repositories**. You don't need to enable every repository or change the enterprise policy. See [Configuring repository access](/copilot/how-tos/administer-copilot/manage-for-organization/manage-copilot-in-the-cloud#disabling-the-cloud-agent-in-your-repositories).

### If you want to turn off Copilot in GitHub Mobile

**Copilot in GitHub Mobile** is a child policy of **Copilot in the cloud**. It controls all Copilot features in the GitHub Mobile app, including starting, continuing, and viewing cloud sessions. People can use Copilot in GitHub Mobile only when both policies allow it.

The mobile policy starts enabled and doesn't restore choices from the former mobile policy. To block mobile access, turn off the mobile policy. Copilot in the cloud stays available on other surfaces.

When you turn off the mobile policy, sessions already open in the app can continue until they reconnect or the user reopens the app.


Enterprise owners can set the mobile policy under **Copilot in the cloud** in the enterprise's **AI controls** tab. See [Manage Copilot In The Cloud](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/manage-copilot-in-the-cloud#managing-the-copilot-in-the-cloud-policy). If the enterprise lets organizations decide, organization owners can set it in the organization's Copilot policies. See [Manage Copilot In The Cloud](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-organization/manage-copilot-in-the-cloud#enabling-copilot-in-the-cloud-for-your-members).

## What developers can do in a cloud session

A cloud sandbox is an isolated environment that GitHub hosts. For example, a developer can start a cloud session with `copilot --cloud` in Copilot CLI, disconnect, then review the proposed changes in the same session on GitHub Mobile or GitHub.com. Work continues in the sandbox, not on the developer's machine. Developers can run several such sessions in parallel.

Developers can also use automations to start sessions on a schedule or in response to a repository event. For example, an automation can ask Copilot to investigate a bug when someone opens an issue.

### Where sessions run

* **Cloud sandbox by default:** Cloud sessions started from a conversation on GitHub.com, GitHub Mobile, the Copilot app, VS Code, Slack, or Microsoft Teams. Copilot CLI runs locally by default unless the developer starts a cloud session.
* **Developer's choice:** For repository tasks started on the web or mobile, the environment picker shows the available options. Where both **Cloud** and **Actions** are available, **Cloud** is the default. Choose **Actions** for tasks that need repository setup steps or self-hosted runners.
* **GitHub Actions only:** Assigning an issue to Copilot or mentioning `@copilot` in a pull request runs the session on GitHub Actions.

Use the **sandbox** or **GitHub Actions** column in the policy reference for the environment where the work runs, not the client where the developer typed the prompt. See [Supported Surfaces For Policies](https://docs.github.com/en/copilot/reference/supported-surfaces-for-policies). For environment choices and customization options, see [Customizing a cloud sandbox session](/copilot/concepts/security-governance-and-network-settings/about-cloud-sandboxes#customizing-a-cloud-sandbox-session).

## Controls for security and governance

The **Copilot in the cloud** policy controls access to the cloud experience as a whole. Its **Copilot in GitHub Mobile** child policy controls access in the mobile app. You can restrict Copilot's access to repositories, and its use of tools and integrations, without disabling the feature. You cannot separately disable other features and surfaces, such as chatting and delegated work, or GitHub Actions sessions and cloud sandboxes.

The defaults below are not a record of how your settings migrated. If a feature policy is unconfigured, your **Default policy for new features and clients** can determine its effective setting. See [Default availability of features](/copilot/concepts/enterprise/default-availability#default-availability-of-features).

Choose controls based on what you need to restrict or monitor:

* **Feature access**: Use the **Copilot in the cloud** policy to control access for your enterprise, or let organizations decide. The feature is enabled for eligible members unless restricted by policy. See [Review your cloud policy](#review-your-cloud-policy).

* **Mobile access**: Use the **Copilot in GitHub Mobile** child policy to turn off Copilot in the mobile app while keeping other cloud access available. The policy starts enabled and doesn't restore choices from the former mobile policy. See [Turn off Copilot in GitHub Mobile](#if-you-want-to-turn-off-copilot-in-github-mobile).

* **Repository access**: Organization owners use **Repository access** to choose which repositories allow chatting and delegated work. All repositories are included by default unless a selection is in place. See [Restore repository access](#if-you-can-no-longer-chat-with-copilot-about-a-repository).

* **Tool approvals**: Interactive cloud sandbox sessions use assisted permissions by default. These can approve eligible requests to run commands, access files, or fetch URLs, and prompt users for requests that still need approval. See [Allowing Safe Commands](https://docs.github.com/en/copilot/concepts/customizations/allowing-safe-commands).

  Users can switch to allow-all unless your enterprise blocks it. To prevent blanket approval, set `permissions.disableBypassPermissionsMode` to `"disable"` in your enterprise managed settings. For rules governing specific operations, see [Tool permissions](/copilot/reference/enterprise-administrators/enterprise-managed-settings#permissions).

* **External tools and data**: Model Context Protocol (MCP) servers let Copilot use tools and data outside a repository. The **MCP servers in Copilot** policy controls third-party MCP access for an enterprise or organization. This access is off by default. See [MCP policy settings](/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-enterprise-policies#defining-policies-for-your-enterprise).

  Users can add personal servers and GitHub-verified servers (connectors). Installing a connector does not authorize its use: it can run in a sandbox session only if your policies allow it. See [github.com/copilot/customize](https://github.com/copilot/customize).

* **MCP server restrictions**: Use `allowedMcpServers` and `deniedMcpServers` in enterprise managed settings to restrict which third-party servers can run in cloud sandboxes. You can match by server name, URL, or command. See [Configuring an allowlist](/copilot/how-tos/administer-copilot/manage-mcp-usage/configure-enterprise-allowlist#defining-an-allowlist-or-denylist).

  Without an allowlist, servers permitted by policy can run unless denied. A deny rule takes precedence over an allow rule. The lists cover user and repository settings, not built-in servers or servers defined in repository custom agent profiles.

* **Outbound network access**: Cloud sandboxes use the agent firewall, with the **Recommended allowlist** enabled by default. Organization owners can configure rules and allow repository administrators to add their own. The firewall covers specific processes, not all network traffic. See [Firewall settings and limitations](/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-firewall#limitations).

* **Automations**: Organization owners can use **Allow automations** to control whether work starts automatically in their private and internal repositories. Automations are allowed by default where Copilot in the cloud is available. See [Controlling automations](/copilot/how-tos/administer-copilot/manage-for-organization/manage-copilot-in-the-cloud#controlling-automations-in-your-repositories).

* **Third-party agents**: Enterprise owners enable individual agents and **Agent apps**, then organization owners choose which to allow. An app must also be installed with its agent features enabled. See [Enabling agents and apps](/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/manage-copilot-in-the-cloud#enabling-agent-apps-and-third-party-agents).

* **Access to repository data**: Repository permissions and organization single sign-on (SSO) requirements govern access. Chat sessions are scoped to one organization or the user's personal repositories by default. See [Session data and access](#session-data-and-access).

* **Audit visibility**: Use the `actor:Copilot` filter in the enterprise audit log to inspect agent actions and identify who initiated them. The log retains these events for 180 days. See [Review agent activity](#review-agent-activity).

* **Spending limits**: Set separate budgets for AI credits and cloud sandboxes. An AI credits budget does not cap sandbox charges. See [Set spending limits](#set-spending-limits).

Server-managed settings apply to people who receive their seat from your enterprise or its organizations. For exceptions, you can mark a supported setting as overridable for an **enterprise team**, which can include people from different organizations. This is not an organization-level exception. See [Override Settings For Teams](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-enterprise/use-managed-settings/override-settings-for-teams).

Cloud sandboxes support the MCP server lists but not plugins. GitHub Actions sessions support plugins but do not enforce these managed server lists or the sandbox tool approval settings. See [Client support by key](/copilot/reference/enterprise-administrators/enterprise-managed-settings#client-support-by-key).

## Data privacy and handling

Consider how session data is used, where it is processed, and which files AI tools can access:

* **Model training**: GitHub does not use Copilot Business or Copilot Enterprise prompts, code, or outputs to train AI models. Data from individual plans may be used for training, depending on the user's settings. See [Model Hosting](https://docs.github.com/en/copilot/reference/ai-models/model-hosting).

* **Hosting and data residency**: Cloud sandbox sessions and snapshots use GitHub-hosted infrastructure. Model inference, the processing that generates a response, can use external providers. See [About Cloud Sandboxes](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/about-cloud-sandboxes).

  If your enterprise uses GitHub Enterprise Cloud with data residency, you can enable a policy to keep Copilot inference and associated logs within your enterprise's designated United States or European Union region. For supported models, client requirements, and pricing changes, see [GitHub Copilot With Data Residency](https://docs.github.com/en/enterprise-cloud@latest/admin/data-residency/github-copilot-with-data-residency).

* **Content exclusions**: Content exclusions apply to cloud sessions, but are not a filesystem security boundary. Third-party MCP servers or clients are not guaranteed to honor them. Use permissions and other access controls alongside exclusions. See [Content Exclusion](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/content-exclusion).

### Session data and access

By default, a chat session is scoped to one organization's repositories or to the user's personal repositories. If an organization requires SSO, the user must authenticate with SSO to access session data associated with its repositories. Without write access to a repository, the user's session is read-only for that repository.

Cloud sandbox sessions are unshared by default. In contrast, session logs for work on GitHub Actions are visible to people with access to the repository. See [Session Data](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/session-data).

## Review agent activity

Use `actor:Copilot` in the enterprise audit log to find actions such as creating a pull request. The `user` field identifies the person who initiated the action. When an event resulted from an agent session, `agent_session_id` links it to that session. These are records of actions, not transcripts. See [Agentic Audit Log Events](https://docs.github.com/en/copilot/reference/enterprise-administrators/agentic-audit-log-events).

You can retrieve events through the enterprise audit log API. For history beyond the audit log's 180 days, stream events to your security information and event management (SIEM) platform. See [Using The Audit Log API For Your Enterprise](https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/using-the-audit-log-api-for-your-enterprise) and [Review Audit Logs](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-enterprise/review-audit-logs).

To measure adoption rather than inspect individual actions, see [Per-user report fields](/copilot/reference/copilot-usage-metrics/copilot-usage-metrics#per-user-report-fields).

## Set spending limits

Model usage consumes AI credits. Copilot Business and Copilot Enterprise include a shared pool of credits. To limit credit usage or spending beyond the pool, see [Budgets](https://docs.github.com/en/copilot/concepts/billing-and-usage/organizations-and-enterprises/budgets).

Sandbox charges cover compute and memory while a session runs and snapshot storage while it is stopped. For a session that uses repositories, their owner is billed. For a session without a repository, the selected owner is billed, or the user's personal account if no owner is selected. Compute and memory draw on the account's included compute allowance, shared with eligible GitHub Actions runners.

Set a separate product- or SKU-level cloud sandbox budget. Select **Stop usage when budget limit is reached** to block additional sandbox usage in the budget's scope at 100%. See [Cloud And Local Sandboxes](https://docs.github.com/en/billing/concepts/product-billing/cloud-and-local-sandboxes).

## Review your cloud policy

In your enterprise's **AI controls** tab, review **Copilot in the cloud**. To roll it out to a subset of your enterprise, choose **Enabled for selected organizations**, then have those organization owners review **Repository access**. Then review **Copilot in GitHub Mobile**. It defaults to enabled. You can disable it if you don't want people to use Copilot in GitHub Mobile. See [Manage Copilot In The Cloud](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/manage-copilot-in-the-cloud).
