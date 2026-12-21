# GitHub Code Quality billing

## How GitHub Code Quality billing is measured

Use of Code Quality incurs three types of costs for an organization:

* [GitHub Actions minutes](#github-actions-minutes)
* [GitHub AI Credits](#github-ai-credits)
* [Active and unique committers](#active-and-unique-committers)

### GitHub Actions minutes

Code Quality scans run as GitHub Actions workflows and consume GitHub Actions minutes, unless you use self-hosted runners. See [GitHub Actions](https://docs.github.com/en/billing/concepts/product-billing/github-actions).

In a detailed usage report, you can identify usage from Code Quality scans by filtering the `workflow_path` field for `dynamic/github-code-quality/codeql`.

### GitHub AI Credits

Code Quality features that use AI models consume AI credits from your shared AI credits pool, rather than a separate Code Quality allowance. Each interaction is priced based on the number of tokens consumed, where 1 AI credit = $0.01 USD. 

Code Quality is a purpose-built product that uses a carefully tuned mix of models, prompts, and system behaviors to deliver consistent, high-quality analysis across a wide range of codebases. Model switching is not supported, as changing the model is likely to compromise the reliability and accuracy of analysis results.

For more information about how AI credits work, see [Billing](https://docs.github.com/en/copilot/concepts/billing-and-usage/organizations-and-enterprises/billing).

### Active and unique committers

Code Quality is a standalone product with its own license, and does not consume GitHub Advanced Security or any other product's licenses. GitHub App bots are ignored. For information about differences between bot and machine accounts, see [Differences Between GitHub Apps And OAUTH Apps](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/differences-between-github-apps-and-oauth-apps#machine-vs-bot-accounts).

* Your license usage is calculated based on the number of unique, active committers to repositories with Code Quality enabled. 
* Each **active committer** uses **one Code Quality license**. 
* A committer is considered active if one of their commits has been pushed to the repository within the last 90 days, regardless of when it was originally authored.

To understand your license usage, and which licenses you can free up, it helps to distinguish between active and unique committers. You can see the number of licenses you're using on the **Licensing** page for your organization or enterprise, shown as **"Consumed licenses"**:
* **Active committers** are committers who contributed to at least one repository and have a GitHub Team or GitHub Enterprise license with your organization or enterprise. This includes members, enterprise-managed users, external collaborators, and people with a pending invitation to join your organization or enterprise.
* **Unique committers** is the number of active committers who contributed only to one repository, or only to repositories in one organization. You can free these licenses for the next billing period by disabling Code Quality for that repository or organization. This doesn't reduce your license charge for the current period.

Users can contribute to multiple repositories or organizations. Usage is measured across the whole organization or enterprise to ensure that each member uses one license regardless of how many repositories or organizations the user contributes to.

To see which committers and repositories contribute to your license usage, download the Code Quality CSV report from the **Licensing** page. See [Download License Use](https://docs.github.com/en/billing/how-tos/products/download-license-use).

## Billing prerequisites

Code Quality is available only for repositories owned by organizations. Personal repositories (public or private) cannot enable Code Quality. Plan and billing requirements depend on repository visibility and whether you use AI features.

### Billing requirements by repository visibility

For GitHub Team and GitHub Enterprise Cloud, if your organization or enterprise isn't on an active Code Quality trial, billing must be set up and active before you can enable Code Quality on private or internal repositories. Public repositories owned by organizations can enable Code Quality without a paid plan or an active billing path.

If billing lapses or is removed after Code Quality is already enabled, this check leaves existing settings unchanged on already-enabled repositories. New enablement on private or internal repositories is blocked until billing is restored.

To check or update your billing settings, see [Manage Payment Info](https://docs.github.com/en/billing/how-tos/set-up-payment/manage-payment-info). To enable Code Quality after resolving a billing issue, see [Enable Code Quality](https://docs.github.com/en/code-security/how-tos/maintain-quality-code/enable-code-quality).



### Behavior on GitHub Free

Organizations on GitHub Free can enable Code Quality on public repositories. Enabling Code Quality on private or internal repositories requires a paid organization plan.

Code Quality skips CodeQL scans on private or internal repositories, such as when a repository's visibility changes to private or an organization downgrades to GitHub Free. Existing settings are kept so scans can resume with the same settings if you upgrade your organization to a paid plan or make the repository public. See [Upgrade Plan](https://docs.github.com/en/billing/how-tos/manage-plan-and-licenses/upgrade-plan).



### Billing checks for AI features

Because AI features consume AI credits, GitHub checks billing eligibility for all repositories, including public repositories, before you turn on **AI findings** scans or assign findings to Copilot.

When billing is unavailable or does not allow additional usage:

* Turning on **AI findings** scans in repository settings or through the REST API is blocked. You can still turn off **AI findings** scans on a repository where they are already enabled.
* Assigning findings to Copilot is disabled on both the **Standard findings** and **AI findings** pages, with a banner and message explaining that AI usage is unavailable. You can still view and dismiss findings.

## Further reading

* [Catch Issues Before Merge](https://docs.github.com/en/code-security/tutorials/improve-code-quality/catch-issues-before-merge)
* [GitHub Actions](https://docs.github.com/en/billing/concepts/product-billing/github-actions)
* [Billing](https://docs.github.com/en/copilot/concepts/billing-and-usage/organizations-and-enterprises/billing)
