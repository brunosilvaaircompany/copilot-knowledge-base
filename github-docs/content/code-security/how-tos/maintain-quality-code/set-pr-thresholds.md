# Setting code quality thresholds for pull requests

You can block pull requests that don't meet your code quality standards by adding Code Quality thresholds to a ruleset. If a pull request doesn't meet a threshold, it can't be merged.

You can set thresholds for:

* **CodeQL findings**, by the lowest severity of results you require to be resolved.
* **Code coverage**, by the minimum percentage of lines that must be covered by tests.

You can enforce these thresholds at the **repository** level, or at the **organization** level to apply the same standard across many repositories at once. Choose the organization level when you want a consistent quality bar across teams, and the repository level when a single project needs its own standard. Code Quality AI findings cannot be set as a threshold.

## Prerequisites

* Code Quality is enabled. See [Enable Code Quality?Utm_Campaign=Code Quality Ga July 2026&Utm_Medium=Docs&Utm_Source=Docs Set Quality Thresholds Enable Cq](https://docs.github.com/en/code-security/how-tos/maintain-quality-code/enable-code-quality?utm_campaign=code-quality-ga-july-2026&utm_medium=docs&utm_source=docs-set-quality-thresholds-enable-cq)
* Code in a supported language. See [Supported languages](/code-security/concepts/code-quality/code-quality#supported-languages).

> [!NOTE]
> The threshold will have an impact only if the repository has code in one or more of the supported languages, see [Enable Code Quality](https://docs.github.com/en/code-security/how-tos/maintain-quality-code/enable-code-quality).

## Confirming Code Quality runs successfully on pull requests

Before you add or update a ruleset to include a threshold for Code Quality, confirm that the Code Quality workflow is running and reporting results back to pull requests. Otherwise, the ruleset could block the merging of **all** pull requests.

1. Open a recent pull request and scroll to the "Checks" summary at the bottom of the pull request.
1. Confirm that the "CodeQL - Code Quality" check ran successfully and reported its status.

For more information, see [Codeql Detection](https://docs.github.com/en/code-security/reference/code-quality/codeql-detection).

## Adding or updating a ruleset to include Code Quality

The following steps create or update a ruleset at the repository level. To enforce the same threshold across multiple repositories at once, create an organization ruleset with the same **Require code quality results** rule instead. See [Creating Rulesets For Repositories In Your Organization](https://docs.github.com/en/organizations/managing-organization-settings/creating-rulesets-for-repositories-in-your-organization).

1. Navigate to the "Settings" tab of your repository.
1. In the left sidebar, under "Code and automation", expand {% octicon "repo-push" aria-hidden="true" aria-label="repo-push" %} **Rules**, then click **Rulesets**.
1. If you don't already have a ruleset to protect your default branch, expand **New ruleset** and click **New branch ruleset**. Alternatively, open your existing ruleset for the default branch and move to step 5.
1. If you are creating a new ruleset:
   * Define a name for the ruleset.
   * Set the "Enforcement status" to "Evaluate" while you calibrate the threshold during a pilot. If you want to enforce the threshold immediately, select "Active."
   * Under "Target branches" add a target of "Include default branch."
1. Under "Branch rules", enable "Require code quality results".
1. Set "Severity" to define the lowest severity of code quality results that must be resolved before a pull request can be merged into the default branch. For example:
   * Set "Errors" to block pull requests with unresolved code quality **errors** being merged.
   * Set "Warnings and higher" to block pull requests with unresolved code quality **warnings** or **errors** being merged.
   * Set "Notes and higher" to block pull requests with unresolved code quality **notes**, **warnings** or **errors** being merged.
   * Set "All" to block pull requests with **any** unresolved code quality results being merged.
1. When you have finished defining or editing the ruleset, click **Create** or **Save changes**.

If you selected "Evaluate", review the ruleset insights to see which pull requests would have been blocked. When the results match the quality bar you want, change the enforcement status to "Active."

### Direct pushes and Git CLI merges

When Code Quality is enabled on a repository and an active ruleset includes the **Require code quality results** rule, GitHub also blocks direct pushes (including API branch updates without a pull request) and Git CLI merges to targeted branches. This applies even if the ruleset doesn't include the **Require a pull request before merging** rule. Changes to targeted branches must be merged through a pull request via the GitHub UI, the GitHub API, or a merge queue. Roles, teams, or GitHub Apps with "Always allow" bypass permissions on the ruleset can still bypass this rule.


Blocked direct pushes and Git CLI merges return the error `Code quality checks require merging via API or UI.`

## Setting a code coverage threshold

You can also block pull requests that fall below a code coverage threshold. This uses a separate **Restrict code coverage** rule, not the **Require code quality results** rule used above, and your repository must upload code coverage data first. For the full procedure, see [Restrict Code Coverage](https://docs.github.com/en/code-security/how-tos/maintain-quality-code/restrict-code-coverage).
