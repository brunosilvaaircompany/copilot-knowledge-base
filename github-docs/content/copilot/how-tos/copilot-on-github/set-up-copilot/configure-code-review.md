# Configuring code review by GitHub Copilot

## Introduction

You can configure Copilot code review to review pull requests automatically, set your Copilot review effort, and control who can request reviews. For an overview, see [Code Review](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review#automatic-pull-request-reviews).

## Configuring automatic code review for your own pull requests

You can set Copilot code review to review the pull requests you create, in any repository where Copilot code review is available to you.

> [!NOTE]
> Configuring automatic code review is available on the Copilot Pro, Copilot Pro+, and Copilot Max plans, and with a Copilot Business or Copilot Enterprise license. It is not available for managed user accounts.

1. In the upper-right corner of any page on GitHub, click your profile picture, then click **{% octicon "copilot" aria-hidden="true" aria-label="copilot" %} Copilot settings**.

1. In the sidebar, under **{% octicon "copilot" aria-hidden="true" aria-label="copilot" %} Copilot**, click **Code review**.

1. Enable **Automatic Copilot code review**.
1. Optionally, to review each new push to a pull request that Copilot is already reviewing, enable **Review new pushes**.
1. Optionally, to review pull requests while they are still marked as drafts, enable **Review draft pull requests**.

A pull request can qualify for automatic review from several independent sources: your user settings, repository rulesets, or organization rulesets. These sources are evaluated separately. If more than one source applies, Copilot still posts a single review. Your user settings cannot disable push or draft reviews that a ruleset has enabled. For more information, see [Code Review](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review#automatic-pull-request-reviews).

## Configuring your Copilot review effort

You can choose the Copilot review effort (**Lite**, **Balanced**, or **Max**) that Copilot code review uses for the reviews you request.

Alternatively, you can set **Adaptive** and let Copilot choose the review effort level based on the complexity and risk of your pull request. Adaptive never picks a level above the maximum review effort level set for your enterprise, organization, or repository. Unless you set a different default, the review effort level defaults to Balanced.

Your choice applies to automatic reviews and to reviews you request manually. For an overview of the levels and how Copilot decides which to use, see [Code Review](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review#review-effort-level).

1. In the upper-right corner of any page on GitHub, click your profile picture, then click **{% octicon "copilot" aria-hidden="true" aria-label="copilot" %} Copilot settings**.

1. In the sidebar, under **{% octicon "copilot" aria-hidden="true" aria-label="copilot" %} Copilot**, click **Code review**.

1. Next to "Review effort level," select the Copilot review effort for reviews you request.
   * **Lite**: Standard review.
   * **Balanced**: Deeper analysis of complex logic, security-sensitive code, and cross-service changes.
   * **Max**: The highest-effort review. Uses multiple high-reasoning models for the most intensive review of pull requests that require the most scrutiny.
   * **Adaptive**: Let Copilot choose the review effort level based on the complexity and risk of your pull request.

To return to the built-in default, select the **Default** option at the top of the menu. Until you choose a specific level, the control shows the built-in default, **Default (Balanced)**.

Your Copilot review effort is independent of **Automatic Copilot code review**. Turning automatic review off does not clear your Copilot review effort or stop it from applying to reviews you request manually.

## Configuring automatic code review for a repository

You can enable automatic code reviews for a repository and customize how code reviews are performed.

### Enabling automatic reviews

1. On GitHub, navigate to the main page of the repository.

1. Under your repository name, click **{% octicon "gear" aria-hidden="true" aria-label="gear" %} Settings**. If you cannot see the "Settings" tab, select the **{% octicon "kebab-horizontal" aria-label="More" %}** dropdown menu, then click **Settings**.

   ![Screenshot of a repository header showing the tabs. The "Settings" tab is highlighted by a dark orange outline.](/assets/images/help/repository/repo-actions-settings.png)

1. In the left sidebar, under "Code, planning, and automation"{% elsif ghes %} "Code and automation", click **Rulesets**, then click **Rulesets**.

1. Click **New ruleset**.
1. Click **New branch ruleset**.
1. Under "Ruleset name," type a name for the ruleset.
1. To activate the ruleset, under "Enforcement Status", select **Active**.

1. Under "Target branches," click **Add target** and choose one of the options—for example, **Include default branch** or **Include all branches**.
1. Under "Target branches," click **Add target** and choose one of the target options.
1. Under "Branch rules," select **Automatically request Copilot code review**.

1. Optionally, if you want Copilot to review all new pushes to the pull request, select **Review new pushes**.

   If this option is not selected, Copilot will only review the pull request once.

1. Optionally, if you want Copilot to review pull requests while they are still drafts, select the **Review draft pull requests**.

   This can be a useful option for catching errors early, before requesting a human review.

1. At the bottom of the page, click **Create**.


### Customizing Copilot code review

You can configure how Copilot code review completes code reviews in your repository.

1. On GitHub, navigate to the main page of the repository.

1. Under your repository name, click **{% octicon "gear" aria-hidden="true" aria-label="gear" %} Settings**. If you cannot see the "Settings" tab, select the **{% octicon "kebab-horizontal" aria-label="More" %}** dropdown menu, then click **Settings**.

   ![Screenshot of a repository header showing the tabs. The "Settings" tab is highlighted by a dark orange outline.](/assets/images/help/repository/repo-actions-settings.png)

1. In the sidebar, under "Code, planning, and automation",
 click **{% octicon "copilot" aria-hidden="true" aria-label="copilot" %} Copilot**, then **Code review**.
1. To choose the depth of Copilot code reviews, next to "Review effort level," select the effort level for automatic reviews in this repository.
   * **Lite**: Standard review.
   * **Balanced**: Deeper analysis of complex logic, security-sensitive code, and cross-service changes.
   * **Max**: The highest-effort review. Uses multiple high-reasoning models for the most intensive review of pull requests that require the most scrutiny.
   * **Adaptive**: Let Copilot choose the review effort level based on the complexity and risk of your pull request.

   Balanced and Max reviews use more AI credits, and may consume marginally more GitHub Actions minutes. See [Code Review](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review#estimated-consumption).
1. To limit the review effort available within the repository, next to "Maximum review effort," select **No limit**, **Lite**, **Balanced**, or **Max**.

   If Adaptive is the default for the repository, Copilot won't select a review effort level above the configured maximum.
1. To choose whether Copilot can approve pull requests in your repository, configure the settings under "Auto-approval."
   * **Allow Copilot to approve pull requests**: Toggle on to let Copilot submit approving reviews.
   * **Allow Copilot approvals to count toward merge requirements**: Toggle on so Copilot approvals can satisfy pull request approval requirements.
   * **File paths**: Optionally, limit which pull requests count toward merge requirements. Enter one file glob per line to count approvals only on pull requests where every changed file matches one of the globs. Leave blank to count approvals for all files. Up to 15 globs are supported.

1. Optionally, to block reviews that people request with an external Copilot license in this repository, enable **Block reviews requested with an external Copilot license**. This setting does not stop automatic reviews from rulesets. If it is enabled for your organization, you cannot turn it off for the repository. See [Code Review](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review#reviews-requested-with-an-external-copilot-license).
1. To prevent Copilot from searching public repositories for context during reviews, turn off **Search public repositories**. This setting is on by default.

   > [!NOTE]
   > Cross-repository context for Copilot code review is in public preview and subject to change.


1. To choose which comments Copilot includes in reviews, next to "Filter comments by severity," select an option. Copilot always includes high-severity comments.
   * **Show all comments**: Include comments of every severity. This is the default.
   * **Show medium and high**: Filter out low-severity comments.
   * **Show high only**: Filter out low- and medium-severity comments.

   The filter applies to both manual and automatic reviews in the repository. Copilot doesn't post the comments it filters out.

## Configuring automatic code review for repositories in an organization

You can enable automatic code reviews for repositories in your organization and customize how code reviews are performed.

### Enabling automatic reviews

1. In the upper-right corner of GitHub, click your profile picture, then click **{% octicon "organization" aria-hidden="true" aria-label="organization" %} Organizations**.

1. Select an organization by clicking it.
1. Under your organization name, click **{% octicon "gear" aria-hidden="true" aria-label="gear" %} Settings**. If you cannot see the "Settings" tab, select the **{% octicon "kebab-horizontal" aria-label="More" %}** dropdown menu, then click **Settings**.

   ![Screenshot of the tabs in an organization's profile. The "Settings" tab is outlined in dark orange.](/assets/images/help/discussions/org-settings-global-nav-update.png)


1. In the sidebar, under "Code, planning, and automation",
 click **{% octicon "repo" aria-hidden="true" aria-label="repo" %} Repository**, then click **Rulesets**.

1. Click **New ruleset**.
1. Click **New branch ruleset**.
1. Under "Ruleset name," type a name for the ruleset.
1. To activate the ruleset, under "Enforcement Status", select **Active**.

1. Under "Target repositories," click **Add target** and choose either **Include by pattern** or **Exclude by pattern**.
1. Type a pattern that matches the repository names you want to target—for example, `*feature` to match all repositories with names ending in `feature`.

   For pattern-matching syntax, see [Creating Rulesets For Repositories In Your Organization](https://docs.github.com/en/organizations/managing-organization-settings/creating-rulesets-for-repositories-in-your-organization#using-fnmatch-syntax).

1. Click **Add inclusion pattern** or **Add exclusion pattern**.
1. Repeat for any additional patterns.

   > [!NOTE]
   > You can add multiple targeting criteria to the same ruleset. Exclusion patterns are applied after inclusion patterns. For example, you could include any repositories matching the pattern `*cat*`, and specifically exclude a repository matching the pattern `not-a-cat`.

1. Under "Target branches," click **Add target** and choose one of the target options.
1. Under "Branch rules," select **Automatically request Copilot code review**.

1. Optionally, if you want Copilot to review all new pushes to the pull request, select **Review new pushes**.

   If this option is not selected, Copilot will only review the pull request once.

1. Optionally, if you want Copilot to review pull requests while they are still drafts, select the **Review draft pull requests**.

   This can be a useful option for catching errors early, before requesting a human review.

1. At the bottom of the page, click **Create**.


### Customizing Copilot code review

You can configure how Copilot code review completes code reviews in repositories in your organization.

1. In the upper-right corner of GitHub, click your profile picture, then click **{% octicon "organization" aria-hidden="true" aria-label="organization" %} Organizations**.

1. Select an organization by clicking it.
1. Under your organization name, click **{% octicon "gear" aria-hidden="true" aria-label="gear" %} Settings**. If you cannot see the "Settings" tab, select the **{% octicon "kebab-horizontal" aria-label="More" %}** dropdown menu, then click **Settings**.

   ![Screenshot of the tabs in an organization's profile. The "Settings" tab is outlined in dark orange.](/assets/images/help/discussions/org-settings-global-nav-update.png)


1. In the sidebar, under "Code, planning, and automation",
 click **{% octicon "copilot" aria-hidden="true" aria-label="copilot" %} Copilot**, then **Code review**.
1. To choose the depth of Copilot code reviews, under "General," next to "Default review effort level," select the default effort level for automatic reviews in repositories in your organization. Repositories can override this default.
   * **Lite**: Standard review.
   * **Balanced**: Deeper analysis of complex logic, security-sensitive code, and cross-service changes.
   * **Max**: The highest-effort review. Uses multiple high-reasoning models for the most intensive review of pull requests that require the most scrutiny.
   * **Adaptive**: Let Copilot choose the review effort level based on the complexity and risk of your pull request.

    Balanced and Max reviews use more AI credits, and may consume marginally more GitHub Actions minutes. See [Code Review](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review#estimated-consumption).
1. To limit the review effort available across the organization, next to "Maximum review effort," select **No limit**, **Lite**, **Balanced**, or **Max**. This maximum applies to every repository in the organization. Repositories can choose the selected effort level or a lower level, but cannot exceed the maximum.

   If Adaptive is the default, Copilot won't select a review effort level above the configured maximum.
1. To choose how AI credits usage associated with members who have paid Copilot licenses is billed, next to **Choose how members with a Copilot license are billed**, select an option.
   * **Default**: Bill the organization that owns the repository. This option appears when an administrator has not saved a billing choice.
   * **Member**: Use the member's Copilot entitlement. If the member's quota is exhausted, the code review fails.
   * **Organization**: Bill the organization that owns the repository.

   If your enterprise enforces a billing choice, you cannot override it at the organization level.

   This choice applies to both manually requested and automatic code reviews, and changes billing only. It does not grant access to Copilot code review or enable reviews for members without a license. To use **Organization**, AI credits paid usage must be enabled for the organization. Setting a budget is optional. See [Billing](https://docs.github.com/en/copilot/concepts/billing-and-usage/organizations-and-enterprises/billing#what-happens-if-i-exceed-my-included-ai-credits).
1. To choose whether Copilot can approve pull requests in your repositories, select an option under "Approvals," next to "Count Copilot approvals toward merge requirements."
   * **Enabled everywhere**: Copilot approvals can count toward merge requirements in every repository in the organization.
   * **Let repositories decide**: Repository admins can decide this in repository settings.
   * **Enable for selected repositories**: Copilot approvals can count toward merge requirements only in the repositories you select. If you choose this option, also assign the repositories you want to enable this for.
   * **Disabled everywhere**: Copilot approvals cannot count toward merge requirements in any repository in the organization.

1. Optionally, to block reviews that people request with an external Copilot license in your organization's repositories, enable **Block reviews requested with an external Copilot license**. This setting does not stop automatic reviews from rulesets. It applies to every repository in the organization, and repository administrators cannot turn it off.

## Configuring automatic code review for an enterprise

You can enable automatic code reviews for your enterprise and customize how code reviews are performed.

### Enabling automatic reviews

1. Create an enterprise-level branch ruleset. See [Enforcing Policies For Code Governance](https://docs.github.com/en/enterprise-cloud@latest/admin/enforcing-policies/enforcing-policies-for-your-enterprise/enforcing-policies-for-code-governance).
1. Target the organizations and repositories where Copilot code review should run automatically.
1. Enable the **Automatically request Copilot code review** policy.
1. Optionally, enable automatic reviews for draft pull requests and after each push to a pull request.
1. Click **Create**.

### Customizing Copilot code review

You can configure how Copilot code review completes code reviews for your enterprise.


1. In the top-right corner of GitHub Enterprise Server, click your profile picture, then click **Enterprise settings**.


1. At the top of the page, click **{% octicon "copilot" aria-hidden="true" aria-label="copilot" %} AI controls**.

1. In the sidebar, click **{% octicon "copilot" aria-hidden="true" aria-label="copilot" %} Copilot**.
1. Under "Features & clients", click **Configure features & clients**.

1. Next to "Copilot code review", select a policy.
1. To choose the depth of Copilot code reviews, next to "Default review effort level," select the default effort level for your enterprise. Organizations and repositories can override this default. Alternatively, select **Adaptive** to let Copilot choose the review effort level based on the risk and complexity of the pull request.
1. To limit the review effort available across the enterprise, next to "Maximum review effort," select **No limit**, **Lite**, **Balanced**, or **Max**. Organizations and repositories can choose the selected effort level or a lower level, but cannot exceed the maximum.

   If Adaptive is the default, Copilot won't select a review effort level above the configured maximum.
1. To choose who is billed for Copilot code review usage by members with a paid Copilot license, next to "Choose how members with a Copilot license are billed," select a policy.
   * **Default**: Bill the organization that owns the repository. This option appears when an administrator has not saved a billing choice.
   * **Member**: Use the member's Copilot entitlement for organizations in the enterprise.
   * **Organization**: Bill the organization that owns the repository.
   * **Let organizations decide**: Organization owners can choose how to bill usage associated with members who have paid Copilot licenses.

   This policy changes billing only and does not enable reviews for members without a license.

   Organizations billed must have AI credits paid usage enabled. Setting a budget is optional.
1. To choose whether Copilot can approve pull requests in your organizations, next to "Allow Copilot to approve pull requests," select a policy.
   * **Let organizations decide**: Organization owners can choose whether to enable Copilot approvals.
   * **Enable for selected organizations**: Copilot approvals are enabled only for the organizations you select.
   * **Disabled everywhere**: Organizations cannot enable Copilot approvals. This is the default.

## Configuring dependency scans

Enable **Dependency vulnerabilities** or **License compliance** to include the respective scan in pull request reviews on GitHub.com. The scans are off by default.

Organization settings provide the default for repositories in the organization. A repository administrator can override either setting for an individual repository. After a repository setting is changed, the repository keeps its own value.

For information about what the scans check and their limits, see [Code Review](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review#dependency-scans).

### Set the organization defaults

1. In the upper-right corner of GitHub, click your profile picture, then click **{% octicon "organization" aria-hidden="true" aria-label="organization" %} Organizations**.

1. Select an organization by clicking it.
1. Under your organization name, click **{% octicon "gear" aria-hidden="true" aria-label="gear" %} Settings**. If you cannot see the "Settings" tab, select the **{% octicon "kebab-horizontal" aria-label="More" %}** dropdown menu, then click **Settings**.

   ![Screenshot of the tabs in an organization's profile. The "Settings" tab is outlined in dark orange.](/assets/images/help/discussions/org-settings-global-nav-update.png)


1. In the sidebar, under "Code, planning, and automation",
 click **{% octicon "copilot" aria-hidden="true" aria-label="copilot" %} Copilot**, then **Code review**.
1. Under "Security," turn **Dependency vulnerabilities** or **License compliance** on or off.

### Override a setting for a repository

1. On GitHub, navigate to the main page of the repository.

1. Under your repository name, click **{% octicon "gear" aria-hidden="true" aria-label="gear" %} Settings**. If you cannot see the "Settings" tab, select the **{% octicon "kebab-horizontal" aria-label="More" %}** dropdown menu, then click **Settings**.

   ![Screenshot of a repository header showing the tabs. The "Settings" tab is highlighted by a dark orange outline.](/assets/images/help/repository/repo-actions-settings.png)

1. In the sidebar, under "Code, planning, and automation",
 click **{% octicon "copilot" aria-hidden="true" aria-label="copilot" %} Copilot**, then **Code review**.
1. Under "Security," turn **Dependency vulnerabilities** or **License compliance** on or off.

## Enabling Secret Protection AI Scan

Enable **Secret Protection AI Scan** to include secret detection in pull request reviews. The setting is opt in. Once enabled, secret detection runs at all review effort levels (Lite, Balanced, and Max). For more information, see [Review effort level](/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review#review-effort-level).

Organization settings provide the default for repositories in the organization. Repository administrators can override the default for individual repositories.

### Set the organization default

1. In the upper-right corner of GitHub, click your profile picture, then click **{% octicon "organization" aria-hidden="true" aria-label="organization" %} Organizations**.

1. Select an organization by clicking it.
1. Under your organization name, click **{% octicon "gear" aria-hidden="true" aria-label="gear" %} Settings**. If you cannot see the "Settings" tab, select the **{% octicon "kebab-horizontal" aria-label="More" %}** dropdown menu, then click **Settings**.

   ![Screenshot of the tabs in an organization's profile. The "Settings" tab is outlined in dark orange.](/assets/images/help/discussions/org-settings-global-nav-update.png)


1. In the sidebar, under "Code, planning, and automation",
 click **{% octicon "copilot" aria-hidden="true" aria-label="copilot" %} Copilot**, then **Code review**.
1. Under "Security," turn **Secret Protection AI Scan** on or off.

### Override the setting for a repository

1. On GitHub, navigate to the main page of the repository.

1. Under your repository name, click **{% octicon "gear" aria-hidden="true" aria-label="gear" %} Settings**. If you cannot see the "Settings" tab, select the **{% octicon "kebab-horizontal" aria-label="More" %}** dropdown menu, then click **Settings**.

   ![Screenshot of a repository header showing the tabs. The "Settings" tab is highlighted by a dark orange outline.](/assets/images/help/repository/repo-actions-settings.png)

1. In the sidebar, under "Code, planning, and automation",
 click **{% octicon "copilot" aria-hidden="true" aria-label="copilot" %} Copilot**, then **Code review**.
1. Under "Security," turn **Secret Protection AI Scan** on or off. If you have not set a repository override, the repository uses the organization default.

To run a review, request Copilot on a pull request or configure automatic reviews. See [Use Code Review](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-code-review).

For information about what the scan detects and how it is billed, see [Code Review](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review#secret-protection-ai-scan).

## Configuring Copilot code review with the API

You can use the GitHub REST and GraphQL APIs to manage some Copilot code review settings.

* **Enterprise**: Enable or disable Copilot code review for all organizations, or let organization owners decide.
* **Organization**: Enable or disable Copilot code review when the enterprise lets organization owners decide, set the default review effort level, and configure the runner that Copilot code review uses.
* **Repository**: Set the review effort level, filter comments by severity, and choose whether reviews use custom instructions and MCP servers.

Other settings on this page, such as maximum review effort, billing, and approvals, are not available through the API. For more information, see [Copilot Code Review](https://docs.github.com/en/rest/copilot/copilot-code-review) and [GraphQL API reference for Copilot](/graphql/reference/copilot).
