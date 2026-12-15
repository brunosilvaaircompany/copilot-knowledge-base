# About .github directories and repositories

## About `.github` locations

GitHub and other tools use files in locations named `.github` to configure repository features and share information. These locations have different purposes:

* A directory named `.github` stores files for an individual repository.
* A repository named `.github` belongs to a personal account or organization and can provide selected defaults or shared resources.
* An organization's repository named `.github-private` can provide a member-only organization profile and store Copilot configuration.

The following example shows repositories owned by the `octo-org` organization. Each repository name includes the organization name and the repository name, such as `octo-org/octo-repo`. A repository named `.github` can also contain a directory named `.github`.

```text
octo-org/octo-repo/        # A project repository
  .github/                 # A directory in octo-repo
    CONTRIBUTING.md
    workflows/
      ci.yml
octo-org/.github/          # The .github repository
  .github/                 # A directory in this repository
    CONTRIBUTING.md
  profile/
    README.md
octo-org/.github-private/  # The .github-private repository
  profile/
    README.md
```

In this example, `octo-org/octo-repo` uses its own `CONTRIBUTING.md` file. If another repository owned by `octo-org` doesn't have contributing guidelines, it can use the default file from `octo-org/.github` instead.

## The `.github` directory

You can store configuration and community files in a `.github` directory at the root of a repository. The files are part of that repository. Some features also look for files in other locations, such as the repository root or the `docs` directory.

Each feature determines which files it uses, where it looks for them, and whether it needs to be enabled. Other tools and workflows can also use files stored in `.github`. A file doesn't necessarily have an effect just because it is in this directory.

### Files and directories in `.github`

The following table lists common files and directories you can store in a repository's `.github` directory. For entries marked "Repository or account default," an eligible `.github` repository can also supply a default for other repositories owned by the account. The linked articles explain the supported locations and requirements for each feature.

| Path | Purpose | Scope | More information |
| --- | --- | --- | --- |
| `.github/README.md` | Provides information displayed on the repository's main page. | Repository | [About Readmes](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes) |
| `.github/CODEOWNERS` | Defines code owners who can be requested to review changes. | Repository | [About Code Owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners) |
| `.github/CODE_OF_CONDUCT.md` | Describes standards for participation in the project. | Repository or account default | [Adding A Code Of Conduct To Your Project](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/adding-a-code-of-conduct-to-your-project) |
| `.github/CONTRIBUTING.md` | Provides guidelines for contributing to the project. | Repository or account default | [Setting Guidelines For Repository Contributors](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/setting-guidelines-for-repository-contributors) |
| `.github/SUPPORT.md` | Tells people how to get help with the project. | Repository or account default | [Adding Support Resources To Your Project](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/adding-support-resources-to-your-project) |
| `.github/SECURITY.md` | Provides a security policy, including how to report vulnerabilities. | Repository or account default | [Add Security Policy](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/configure-vulnerability-reporting/add-security-policy) |
|  |
| `.github/ACCESSIBILITY.md` | Describes the project's accessibility information and how to report barriers. | Repository or account default | [Adding An Accessibility Page To Your Repository](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/adding-an-accessibility-page-to-your-repository) |
|  |
| `.github/ISSUE_TEMPLATE/` | Contains issue templates, issue forms, and optional configuration for the template chooser. | Repository or account default | [Configuring Issue Templates For Your Repository](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/configuring-issue-templates-for-your-repository) |
| `.github/PULL_REQUEST_TEMPLATE.md` or `.github/PULL_REQUEST_TEMPLATE/` | Provides a pull request template or a directory of templates. | Repository or account default | [Creating A Pull Request Template For Your Repository](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/creating-a-pull-request-template-for-your-repository) |
| `.github/DISCUSSION_TEMPLATE/` | Contains forms for discussion categories. | Repository or account default | [Creating Discussion Category Forms](https://docs.github.com/en/discussions/managing-discussions-for-your-community/creating-discussion-category-forms) |
|  |
| `.github/FUNDING.yml` | Configures the repository's sponsor button. | Repository or account default | [Displaying A Sponsor Button In Your Repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/displaying-a-sponsor-button-in-your-repository) |
| `.github/VULNERABILITY_REPORT.yml` or `.github/VULNERABILITY_REPORT.yaml` | Customizes the form used for private vulnerability reports. This is separate from the security policy in `SECURITY.md`. | Repository or account default | [Configure For A Repository](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/configure-vulnerability-reporting/configure-for-a-repository#customizing-the-vulnerability-reporting-form) |
|  |
| `.github/dependabot.yml` or `.github/dependabot.yaml` | Configures Dependabot version and security updates. | Repository | [About The Dependabot Yml File](https://docs.github.com/en/code-security/concepts/supply-chain-security/about-the-dependabot-yml-file) |
| `.github/workflows/` | Contains GitHub Actions workflows. | Repository; workflows can also be reused | [Workflows](https://docs.github.com/en/actions/concepts/workflows-and-actions/workflows) |
| `.github/release.yml` | Configures automatically generated release notes. | Repository | [Automatically Generated Release Notes](https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes) |
| `.github/secret_scanning.yml` | Automatically closes alerts for selected paths and excludes those paths from push protection. | Repository | [Exclude Folders And Files](https://docs.github.com/en/code-security/how-tos/secure-your-secrets/customize-leak-detection/exclude-folders-and-files) |
|  |
| `.github/copilot-instructions.md`, `.github/instructions/`, `.github/agents/`, `.github/skills/`, `.github/prompts/`, and `.github/hooks/` | Provide customizations for supported Copilot clients and features. | Repository; support varies by client | [Customization Cheat Sheet](https://docs.github.com/en/copilot/reference/customization-cheat-sheet) |
| `.github/workflows/copilot-setup-steps.yml` or `.github/workflows/copilot-code-review.yml` | Customizes an GitHub Actions-based environment for Copilot agents or code review. | Repository | [Customize The Agent Environment](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment) |
|  |

You can use a `GOVERNANCE.md` file to document project roles and how decisions are made. GitHub doesn't use this file as a default community health file for other repositories.


When you work with a local checkout of a GitHub Enterprise Server repository, your Copilot client can use supported customization files from that checkout, such as `.github/copilot-instructions.md`. Support varies by client. See [Customization Cheat Sheet](https://docs.github.com/en/enterprise-cloud@latest/copilot/reference/customization-cheat-sheet#ide-and-surface-support).

For information about using local clients with GitHub Enterprise Server, see [About Copilot On Ghes](https://docs.github.com/en/copilot/copilot-on-ghes/about-copilot-on-ghes).


## The `.github` repository

A personal account or organization can have a repository named `.github`. Some files in this repository can provide defaults for other repositories owned by the same account. For example, if a repository has no contributing guidelines, GitHub can use a default `CONTRIBUTING.md` from the account's eligible `.github` repository. Default files are not copied into the other repositories.

Only supported file types provide defaults. For example, a `dependabot.yml`, `CODEOWNERS`, or workflow file in the `.github` repository does not automatically configure the account's other repositories.

For default community health files, an organization with managed users must use an internal `.github` repository. For other eligible accounts, the repository must be public. The requirements can differ for other uses of the repository.

An organization can also use its `.github` repository for shared resources:

* A `profile/README.md` file in a public `.github` repository provides the public organization profile README. See [Customizing Your Organizations Profile](https://docs.github.com/en/organizations/collaborating-with-groups-in-organizations/customizing-your-organizations-profile).
* A `workflow-templates/` directory at the root of the repository contains workflow templates for the organization. See [Create Workflow Templates](https://docs.github.com/en/actions/how-tos/reuse-automations/create-workflow-templates).
* An `agents/` directory at the root of the repository can contain organization-level custom agents. Organization members can use these agents even if they don't have access to the repository. See [Prepare For Custom Agents](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents).

## The `.github-private` repository

An organization can use a repository named `.github-private` for a member-only organization profile. The profile README is stored in `profile/README.md` at the root of that repository. The repository must have private visibility for this use. The name `.github-private` does not itself determine the repository's visibility.


An organization can also store its custom agents in an `agents/` directory at the root of its `.github-private` repository, instead of its `.github` repository. An enterprise can designate an organization's `.github-private` repository as a source of enterprise-level agents and managed settings. For example, the `copilot/managed-settings.json` file can provide managed settings to supported clients. See [Get Started](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-enterprise/use-managed-settings/get-started).

For enterprise governance, the designated repository can have internal or private visibility. Use private visibility if the same repository also hosts a member-only organization profile README.

To set up a governance repository, see [Create GitHub Private Repo](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/create-github-private-repo).


## Protecting configuration files

Changes to shared files can affect other repositories or users. You can use a `CODEOWNERS` file to assign owners to configuration files and to the `CODEOWNERS` file itself. You can then require code owner approval for changes using branch protection. See [About Protected Branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches#require-pull-request-reviews-before-merging).

## Forks and configuration

A fork is a separate repository that starts as a copy of an upstream repository. The copy includes files in the copied branches, such as files in a `.github` directory. The fork has its own settings, and some features aren't automatically enabled:

* GitHub Actions workflows don't run in a fork by default. You must enable GitHub Actions in the fork. See [Events That Trigger Workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#workflows-in-forked-repositories).
* Dependabot version updates aren't automatically enabled on a fork when a `dependabot.yml` file is present. See [Configure Version Updates](https://docs.github.com/en/code-security/how-tos/secure-your-supply-chain/secure-your-dependencies/configure-version-updates#enabling-version-updates-on-forks).
* If the upstream repository has Dependabot security updates enabled, they are disabled in a newly created fork. See [Dependabot Security Updates](https://docs.github.com/en/code-security/reference/supply-chain-security/dependabot-security-updates#enablement-for-forked-repositories).

By default, a fork has the same name as its upstream repository, although you can choose a different name when creating it. If you're forking a `.github` repository only to propose changes upstream, choose a different name for your fork. If you keep the `.github` name, review the files in the branches you copy. See [Fork A Repo](https://docs.github.com/en/pull-requests/how-tos/work-with-forks/fork-a-repo).

## Next steps

To share default community health files across your account's repositories, see [Creating A Default Community Health File](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file).
