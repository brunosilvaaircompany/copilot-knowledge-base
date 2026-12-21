# Managing GitHub Copilot in the cloud for your organization

Copilot in the cloud is a connected experience that lets users start and resume cloud sessions across the GitHub website, GitHub Mobile, Copilot CLI, and the Copilot app. See [Copilot On GitHub](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-on-github).

The **Copilot in the cloud** policy determines:

* Whether users can access the chat interface or assign work to Copilot on the GitHub website
* Whether users can start sessions in cloud sandboxes from local clients (Copilot CLI and the Copilot app)
* Whether the **Copilot in GitHub Mobile** child policy can allow access in GitHub Mobile

The feature is enabled by default for eligible members, subject to enterprise and organization policies. By default, a chat session is scoped to one organization or the user's personal repositories. If an organization requires single sign-on (SSO), users must authenticate with SSO to access session data associated with its repositories.

For a comparison of the previous policies and the controls available now, see [Whats Changing With Copilot In The Cloud](https://docs.github.com/en/copilot/get-started/whats-changing-with-copilot-in-the-cloud).


## Enabling Copilot in the cloud for your members

> [!NOTE]
> Copilot policies are also managed at the enterprise level. If your enterprise owner has selected a specific policy, such as enabling a feature everywhere, disabling it everywhere, or enabling it for selected organizations only, you cannot override that setting at the organization level. For information on how policies combine, see [Policies](https://docs.github.com/en/copilot/concepts/enterprise/policies).


Copilot in the cloud is enabled by default for organization members assigned a GitHub Copilot Enterprise or Copilot Business license by your organization.

**Copilot in GitHub Mobile** is a child policy of **Copilot in the cloud**. It controls all Copilot features in the GitHub Mobile app, including starting, continuing, and viewing cloud sessions. People can use Copilot in GitHub Mobile only when both policies allow it.

The mobile policy starts enabled and doesn't restore choices from the former mobile policy. To block mobile access, turn off the mobile policy. Copilot in the cloud stays available on other surfaces.

When you turn off the mobile policy, sessions already open in the app can continue until they reconnect or the user reopens the app.


Organizations with Copilot Enterprise or Copilot Business can enable or disable these features for members on the Copilot policies page for their organization. See [Enabling Copilot features in your organization](/copilot/how-tos/administer-copilot/manage-for-organization/manage-policies#enabling-copilot-features-and-models-in-your-organization).

* For the "Copilot in the cloud" policy, select "Enabled".
* For the **Copilot in GitHub Mobile** policy, select **Enabled** or **Disabled**. If your enterprise has set this policy, you can't change it here.
* Optionally, for the **MCP servers in Copilot** policy, select **Enabled**.

<a id="disabling-the-cloud-agent-in-your-repositories"></a>

## Disabling the cloud agent in your repositories

When **Copilot in the cloud** is enabled, all repositories in your organization are included by default unless you restrict **Repository access**. If you exclude a repository, people can't chat with Copilot about it on GitHub.com or GitHub Mobile, or delegate work in it. For the effect of an existing exclusion, see [If you can no longer chat with Copilot about a repository](/copilot/get-started/whats-changing-with-copilot-in-the-cloud#if-you-can-no-longer-chat-with-copilot-about-a-repository).

1. In the upper-right corner of GitHub, click your profile picture, then click **{% octicon "organization" aria-hidden="true" aria-label="organization" %} Organizations**.

1. Select an organization by clicking it.
1. Under your organization name, click **{% octicon "gear" aria-hidden="true" aria-label="gear" %} Settings**. If you cannot see the "Settings" tab, select the **{% octicon "kebab-horizontal" aria-label="More" %}** dropdown menu, then click **Settings**.

   ![Screenshot of the tabs in an organization's profile. The "Settings" tab is outlined in dark orange.](/assets/images/help/discussions/org-settings-global-nav-update.png)


1. In the sidebar, under "Code, planning, and automation",
 click **{% octicon "copilot" aria-hidden="true" aria-label="copilot" %} Copilot**, and then click **Cloud**.

1. Use **Repository access** to choose which repositories allow Copilot in the cloud.
1. If you choose **Selected repositories**, select the repositories you want to include, then click **Select**.

Once the agent is enabled for a repository, any user with access to Copilot and write permission for the repository can delegate work to Copilot.

## Controlling automations in your repositories

Automations let users run Copilot sessions automatically, on a schedule or in response to events. See [About Automations](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/about-automations).

Automations are allowed by default in repositories where Copilot in the cloud is available. You can control whether automations are allowed in repositories owned by your organization, separately from the Copilot in the cloud policy.

1. In the upper-right corner of GitHub, click your profile picture, then click **{% octicon "organization" aria-hidden="true" aria-label="organization" %} Organizations**.

1. Select an organization by clicking it.
1. Under your organization name, click **{% octicon "gear" aria-hidden="true" aria-label="gear" %} Settings**. If you cannot see the "Settings" tab, select the **{% octicon "kebab-horizontal" aria-label="More" %}** dropdown menu, then click **Settings**.

   ![Screenshot of the tabs in an organization's profile. The "Settings" tab is outlined in dark orange.](/assets/images/help/discussions/org-settings-global-nav-update.png)


1. In the sidebar, under "Code, planning, and automation",
 click **{% octicon "copilot" aria-hidden="true" aria-label="copilot" %} Copilot**, and then click **Cloud**.

1. To allow or block automations, update the **Allow automations** setting.

## Managing the agent firewall for your organization

Organization owners can configure the firewall for their organization to determine which external hosts and URLs the cloud agent can access. For more information, see [Customize The Firewall](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-firewall).

## Next steps

* Tell the members of repositories where Copilot in the cloud is available that they can start cloud sessions and delegate work to Copilot on GitHub.
* Encourage members to educate themselves about setting up their repository to get the most from Copilot. Useful resources:

   * [Get The Best Results](https://docs.github.com/en/copilot/tutorials/cloud-agent/get-the-best-results)
   * [Customize The Agent Environment](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment)
   * [Risks And Mitigations](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/risks-and-mitigations)
