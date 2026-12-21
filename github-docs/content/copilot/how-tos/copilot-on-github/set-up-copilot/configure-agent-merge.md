# Enabling Agent Merge automatically with pull request policies

## Introduction

When you enable Agent Merge for a pull request, Copilot watches the pull request and automatically addresses issues like failing tests, merge conflicts, code scanning alerts and code review feedback.

As a repository administrator or organization owner, you can set up a pull request policy to enable Agent Merge automatically for new pull requests from an eligible user, without the user having to do anything.

You can create a policy for a single repository, or for multiple repositories in an organization. The policy sets what actions Copilot will take automatically—for example, you can configure a pull request policy to automatically fix tests and merge conflicts, but leave code review comments to be addressed manually.

For more information about Agent Merge, see [Watch And Fix Pull Requests](https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/watch-and-fix-pull-requests).

## Prerequisites

* You don't need a Copilot license yourself to set up a pull request policy.
* To create a policy for a repository, you must have admin access to the repository.
* To create a policy for an organization, you must be an organization owner.
* The policy only applies to pull requests where the repository has the **Enable automations** Copilot policy enabled. It does not apply to pull requests from forks.
* The policy only applies to pull requests opened by users with access to Copilot in the cloud. It does not apply to pull requests opened by bots, which cannot have Copilot in the cloud licenses.

## Creating a pull request policy for a repository

A repository policy applies to every pull request in the repository.

1. On GitHub, navigate to the main page of the repository.

1. Under your repository name, click **{% octicon "gear" aria-hidden="true" aria-label="gear" %} Settings**. If you cannot see the "Settings" tab, select the **{% octicon "kebab-horizontal" aria-label="More" %}** dropdown menu, then click **Settings**.

   ![Screenshot of a repository header showing the tabs. The "Settings" tab is highlighted by a dark orange outline.](/assets/images/help/repository/repo-actions-settings.png)

1. In the sidebar, under "Code, planning, and automation",
 click **Pull requests**, then click **Policies**.
1. Click **New pull request policy**.
1. In the "Policy name" field, type a name for the policy.
1. Under "Policies," select **Automatically enroll pull requests in Copilot Agent Merge**.
1. Under "Initial actions," select at least one action for Copilot to take:
   * **Fix failing checks**
   * **Resolve merge conflicts**
   * **Respond to reviewers**
   * **Respond to Copilot code reviews**
   * **Address code scanning alerts**
1. Click **Create**.


## Creating a pull request policy for repositories in an organization

1. In the upper-right corner of GitHub, click your profile picture, then click **{% octicon "organization" aria-hidden="true" aria-label="organization" %} Organizations**.

1. Select an organization by clicking it.
1. Under your organization name, click **{% octicon "gear" aria-hidden="true" aria-label="gear" %} Settings**. If you cannot see the "Settings" tab, select the **{% octicon "kebab-horizontal" aria-label="More" %}** dropdown menu, then click **Settings**.

   ![Screenshot of the tabs in an organization's profile. The "Settings" tab is outlined in dark orange.](/assets/images/help/discussions/org-settings-global-nav-update.png)


1. In the sidebar, under "Code, planning, and automation",
 click **Pull requests**, then click **Policies**.
1. Click **New pull request policy**.
1. Under "Target repositories," next to "Repository targeting criteria," choose which repositories the policy applies to:
   * **All repositories**: Target every repository in the organization.
   * **Selected repositories**: Choose individual repositories.
   * **Repositories matching a name**: Include or exclude repositories using `fnmatch` patterns, such as `*-service`.
   * **Matching a filter**: Target repositories by custom or system properties, such as `props.team:infra`.

   Targeting works the same way as for rulesets. See [Creating Rulesets For Repositories In Your Organization](https://docs.github.com/en/organizations/managing-organization-settings/creating-rulesets-for-repositories-in-your-organization#choosing-which-repositories-to-target-in-your-organization).
1. In the "Policy name" field, type a name for the policy.
1. Under "Policies," select **Automatically enroll pull requests in Copilot Agent Merge**.
1. Under "Initial actions," select at least one action for Copilot to take:
   * **Fix failing checks**
   * **Resolve merge conflicts**
   * **Respond to reviewers**
   * **Respond to Copilot code reviews**
   * **Address code scanning alerts**
1. Click **Create**.


Repository administrators can see organization policies that apply to their repository, but only organization owners can edit them.

## Usage and billing

The AI credits that Agent Merge uses are charged to the pull request's author, including when a policy enables it.
