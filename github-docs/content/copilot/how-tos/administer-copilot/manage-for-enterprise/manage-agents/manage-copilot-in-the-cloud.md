# Managing GitHub Copilot in the cloud for your enterprise or organization

Copilot in the cloud is a connected experience that lets users start and resume cloud sessions across the GitHub website, GitHub Mobile, Copilot CLI, and the Copilot app. See [Copilot On GitHub](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-on-github).

The **Copilot in the cloud** policy determines:

* Whether users can access the chat interface or assign work to Copilot on the GitHub website
* Whether users can start sessions in cloud sandboxes from local clients (Copilot CLI and the Copilot app)
* Whether the **Copilot in GitHub Mobile** child policy can allow access in GitHub Mobile

The feature is enabled by default for eligible members, subject to enterprise and organization policies. By default, a chat session is scoped to one organization or the user's personal repositories. If an organization requires single sign-on (SSO), users must authenticate with SSO to access session data associated with its repositories.

For a comparison of the previous policies and the controls available now, see [Whats Changing With Copilot In The Cloud](https://docs.github.com/en/copilot/get-started/whats-changing-with-copilot-in-the-cloud).


<a id="what-if-i-already-set-policies-for-copilot-cloud-agent-and-copilot-chat-in-github"></a>

## How your existing settings were migrated

The **Copilot in the cloud** policy replaced the separate policies for chatting on GitHub.com, chatting on GitHub Mobile, and assigning work to Copilot. To see which organizations can use the feature now, check the current policy in your enterprise's **AI controls** tab. If your enterprise lets organizations decide, check the policy in your organization's Copilot settings.

Your organization's **Repository access** selection carried over. If you previously excluded a repository from delegated work, it remains excluded even when the new policy is enabled. People cannot chat with Copilot about that repository on GitHub.com or GitHub Mobile.


To check which controls apply to your deployment, see [Controls for security and governance](/copilot/get-started/whats-changing-with-copilot-in-the-cloud#controls-for-security-and-governance).

## Prerequisites

Before enabling Copilot in the cloud, you may want to review your enterprise policies, repository protections, and runner settings to ensure agents will operate in a secure environment. See [Build Guardrails](https://docs.github.com/en/copilot/tutorials/cloud-agent/build-guardrails).

## Managing the Copilot in the cloud policy

**Copilot in GitHub Mobile** is a child policy of **Copilot in the cloud**. It controls all Copilot features in the GitHub Mobile app, including starting, continuing, and viewing cloud sessions. People can use Copilot in GitHub Mobile only when both policies allow it.

The mobile policy starts enabled and doesn't restore choices from the former mobile policy. To block mobile access, turn off the mobile policy. Copilot in the cloud stays available on other surfaces.

When you turn off the mobile policy, sessions already open in the app can continue until they reconnect or the user reopens the app.



1. In the top-right corner of GitHub Enterprise Server, click your profile picture, then click **Enterprise settings**.


1. At the top of the page, click **{% octicon "copilot" aria-hidden="true" aria-label="copilot" %} AI controls**.

1. In the sidebar, click **{% octicon "copilot" aria-hidden="true" aria-label="copilot" %} Copilot**.
1. Under "Features & clients", click **Configure features & clients**.

1. Select a global policy for Copilot in the cloud, then communicate your decision with your organizations.

   If you select **Enabled for selected organizations**, click **Manage organizations**, then **Select organizations**. In the "Copilot in the cloud" dialog, select the organizations to enable, then click **Save**.

1. Under **Copilot in the cloud**, select a policy for **Copilot in GitHub Mobile**.

   * **Let organizations decide:** Each organization owner chooses whether to allow mobile access.
   * **Enabled everywhere:** People can use Copilot in GitHub Mobile in every organization where Copilot in the cloud is enabled. Organization owners can't disable it.
   * **Disabled everywhere:** No one who receives a license from your enterprise can use Copilot in GitHub Mobile. Other Copilot in the cloud access is unaffected. Organization owners can't enable it.

1. Ask organization owners to review **Repository access** in the selected organizations. A repository must be included for people to chat about it or delegate work there. See [Configuring repository access](/copilot/how-tos/administer-copilot/manage-for-organization/manage-copilot-in-the-cloud#disabling-the-cloud-agent-in-your-repositories).

## Configuring permissions for tool calls

By default, cloud sandbox sessions run in interactive mode with assisted tool approvals. Users can also enable "allow-all" mode unless your enterprise has blocked this option.

To disable "allow-all" mode or assisted approval, or configure permissions for specific operations, you can use your enterprise's `managed-settings.json` file. See [Get Started](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-enterprise/use-managed-settings/get-started).

## Configuring MCP servers and web access

Copilot automatically has access to a small number of default MCP servers. See [MCP And Cloud Agent](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/mcp-and-cloud-agent#default-mcp-servers).

You can enable third-party MCP servers for your enterprise.

1. In the sidebar, click {% octicon "mcp" aria-hidden="true" aria-label="mcp" %} **MCP**.

1. Set a policy for **MCP servers in Copilot**.

For cloud sandbox sessions, you can restrict which servers can run with an allowlist or denylist in your enterprise's `managed-settings.json` file. These lists do not apply to sessions running on GitHub Actions. See [Configure Enterprise Allowlist](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-mcp-usage/configure-enterprise-allowlist).

Organization owners can configure the firewall for their organization to determine which external hosts and URLs the cloud agent can access. For more information, see [Customize The Firewall](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-firewall).

## Configuring session environments

Agent sessions on GitHub can run in a cloud sandbox or on GitHub Actions. Compute costs from both environments draw on the same monthly allowance.

* A cloud sandbox is a faster, lightweight environment that allows users to resume sessions in GitHub's chat interface or in other clients.
* GitHub Actions gives you more control over the environment, such as secrets and variables, setup steps to install dependencies, and access to self-hosted runners or private networking.

For a detailed comparison, see [Copilot On GitHub](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-on-github#comparison-of-the-two-experiences).


Coverage of policies and enterprise managed settings currently varies between environments. Where users can choose between these environments, cloud sandboxes are the default. However, currently, some interfaces can only run on GitHub Actions (such as assigning an issue to Copilot or mentioning `@Copilot` in a pull request).


For the default environment by entry point, see [Where Copilot uses cloud sandboxes](/copilot/concepts/security-governance-and-network-settings/about-cloud-sandboxes#where-copilot-uses-cloud-sandboxes). Check the column for that environment in [Supported Surfaces For Policies](https://docs.github.com/en/copilot/reference/supported-surfaces-for-policies) and [Client support by key](/copilot/reference/enterprise-administrators/enterprise-managed-settings#client-support-by-key).

Enabling the **Copilot in the cloud** policy automatically makes cloud sandboxes available to users, and cloud sandboxes cannot be disabled separately. See [Enabling Or Disabling Cloud Sandboxes For Your Organization](https://docs.github.com/en/copilot/how-tos/cloud-and-local-sandboxes/enabling-or-disabling-cloud-sandboxes-for-your-organization).

For more information about configuring the GitHub Actions environment, see [Customize The Agent Environment](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment) and [Configure Runner For Coding Agent](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-organization/configure-runner-for-coding-agent).

## Enabling agent apps and third-party agents

Enterprise owners can enable third-party agents, including agent apps, for their organizations. Once enabled at the enterprise level, organization owners can choose which agents to allow. For more information, see [Agent Apps](https://docs.github.com/en/copilot/concepts/agent-capabilities/about-agents/agent-apps) and [About Third Party Coding Agents](https://docs.github.com/en/copilot/concepts/agent-capabilities/about-agents/about-third-party-coding-agents).
