# Agentic code review


> [!NOTE]
> Through December 31, 2026, automatic Copilot code reviews run with Adaptive effort will receive a 30% discount. [Terms](http://gh.io/ccr-holiday-promotion-2026) apply.



## Introduction

Copilot code review reviews code written in any language, and provides feedback. It reviews your code from multiple angles to identify issues and suggest fixes. You can apply suggested changes with a couple of clicks.

## Availability

Copilot code review is supported on the following surfaces. To learn how to request a code review on each surface, see the links below.

* GitHub.com, see [Copilot Code Review](https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/copilot-code-review).
* GitHub CLI. For the cloud experience, see [Use Code Review?Tool=Cli](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-code-review?tool=cli). For local reviews, see [Local code review](#local-code-review).
* GitHub Copilot app. For the cloud experience, use the CLI instructions linked above. For local reviews, see [Local code review](#local-code-review).
* GitHub Mobile, see [Use Code Review?Tool=Mobile](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-code-review?tool=mobile).
* VS Code, see [Use Code Review?Tool=Vscode](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-code-review?tool=vscode). For local reviews, see [Local code review](#local-code-review).
* Visual Studio, see [Use Code Review?Tool=Visualstudio](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-code-review?tool=visualstudio). For local reviews, see [Local code review](#local-code-review).
* Xcode, see [Use Code Review?Tool=Xcode](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-code-review?tool=xcode). For local reviews, see [Local code review](#local-code-review).
* JetBrains IDEs, see [Use Code Review?Tool=Jetbrains](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-code-review?tool=jetbrains). For local reviews, see [Local code review](#local-code-review).
* Azure DevOps, see [Get started with Copilot code review for pull requests](https://learn.microsoft.com/en-us/azure/devops/repos/git/copilot-code-reviews?view=azure-devops) in the Microsoft Learn documentation.

> [!NOTE]
> If you receive Copilot from an organization, your organization must enable the **Copilot code review** option in the Copilot policy settings. This applies to reviews on GitHub.com or in GitHub Mobile. See [Manage Policies](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-organization/manage-policies).

## Local code review

You can ask Copilot to review your local code changes before you commit them or open a pull request. You can start a local review in the surfaces below, using the `/review` slash command.

* **Copilot CLI**: Reviews your code changes. You can add a prompt, path, or file pattern to narrow the review. See [Agentic Code Review](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/agentic-code-review).
* **GitHub Copilot app**: Reviews the changes in your current session. See [Slash Commands](https://docs.github.com/en/copilot/reference/github-copilot-app-reference/slash-commands).
* **In your IDE**: Reviews the changes in your current session. See [Agentic Code Review](https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/use-copilot-agents/agentic-code-review).

## Copilot code review without a Copilot license

Organization members **without a Copilot license** can use Copilot code review on GitHub.com. An enterprise administrator or organization owner must enable it. This capability is available to organizations on **Copilot Business** and **Copilot Enterprise** plans, and to organizations in enterprises that use **Copilot access**. The organization doesn't need to assign any Copilot licenses. For steps, see [Enable Copilot Code Review](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-organization/enable-copilot-code-review) or [Enable Copilot Code Review](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/enable-copilot-code-review#allowing-reviews-without-a-copilot-license).

### Enabling code review for users without a license

To allow organization members without a Copilot license to use Copilot code review, you must enable two policies:

1. **AI credits paid usage**. Enable this policy first. It allows the enterprise or organization to incur charges for Copilot code review AI credits usage.
1. **Allow members without a Copilot license to use Copilot code review in GitHub.com**. This sub-policy enables Copilot code review for users without a license.

The second policy has these characteristics:

* It is disabled by default.
* Once this policy is set at the enterprise level, it becomes **visible, but not editable** at the organization level.
* The policy is **most restrictive**. Copilot code review is only available in repositories under an organization where you have explicitly enabled the policy.

### How it works for users without a license

When both policies are enabled, users without a Copilot license can request a review from Copilot code review on their pull requests in the organization's repositories.

In repositories where automatic code review is enabled, Copilot automatically reviews all pull requests. This happens regardless of whether the author has a Copilot license. For more information about how to configure automatic code review, see [Configure Code Review](https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/configure-code-review).


Copilot code review for users without a license is not available in IDEs.

## Agentic capabilities for Copilot code review

Copilot code review utilizes agentic capabilities to extend its functionality.

* **Full project context gathering**. This provides more specific, accurate, and contextually aware code reviews. This capability analyzes your entire repository to better understand the context of code changes.
* **Cross-repository context**. On GitHub.com, Copilot can search the default branch of related public repositories during a review to find code that depends on your change and related context, such as documentation. Repository administrators can manage this with the **Search public repositories** setting. If you receive Copilot from an organization or enterprise, the **Opt in to preview features** policy must be enabled. See [Opting in to previews or feedback](/copilot/how-tos/administer-copilot/manage-for-organization/manage-policies#opting-in-to-previews-or-feedback).

  > [!NOTE]
  > Cross-repository context for Copilot code review is in public preview and subject to change.


* **The ability to pass suggestions to Copilot cloud agent**. This automates creating a new pull request against your branch with the suggested fixes applied. Passing suggestions to Copilot cloud agent is in public preview and subject to change.

These capabilities are enabled automatically for all plans that include Copilot code review. See [Review effort level](#review-effort-level) later in this article for information about choosing between Lite, Balanced, and Max analysis levels.

If GitHub Actions is unavailable or if Actions workflows used by Copilot code review fail, reviews will still be generated. However, they will not include the additional features provided by the agentic capabilities.

### Usage of GitHub Actions runners for agentic capabilities in code review

Copilot code review uses GitHub Actions to run the agentic capabilities, including full project context gathering and passing suggestions to Copilot cloud agent. By default, Copilot code review uses standard GitHub-hosted runners. You can also upgrade to larger GitHub-hosted runners for better performance, or use self-hosted runners.

> [!NOTE]
> Usage of larger GitHub-hosted runners is billed at a higher per-minute rate. Self-hosted runners do not consume GitHub Actions minutes.

You do not need to have GitHub Actions enabled in your organization or enterprise to use the agentic capabilities in code review.

If your organization has disabled GitHub-hosted runners, the agentic capabilities will not be available. In this case, code reviews will fall back to a more limited review. Organizations in this situation can use self-hosted runners.

For more information on configuring runners, see [Configure Runners](https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/configure-runners).

You can view the GitHub Actions minutes associated with Copilot code review runs. For more information, see [GitHub Actions minutes for code review](/copilot/reference/copilot-billing/models-and-pricing#pricing-and-usage-cost-considerations-for-copilot-code-review).

### Estimated consumption

The following table shows the estimated AI credits consumption of a single review at each review effort level.

| Review effort level | Typical range per review | Approximate average per review |
| ------------------- | ------------------------ | ------------------------------ |
| Lite | $0.05 USD to $1 USD | $0.25 USD |
| Balanced | $0.25 USD to $5 USD | $1.50 USD |
| Max | $1.50 USD to $25 USD | $10 USD |

These figures are estimates only. Consumption generally increases with pull request size and repository custom instructions. Actual costs can fall outside these ranges and may change as models evolve. Estimates exclude GitHub Actions minutes.

If you choose Adaptive as the review effort level, Copilot selects Lite, Balanced, or Max within the configured maximum review effort. Estimated consumption varies depending on the effort level selected.


Repository and organization administrators can set the default review effort level for automatic code reviews. For configuration steps, see [Configure Code Review](https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/configure-code-review#customizing-copilot-code-review-1).

## Code review usage and billing


> [!NOTE]
> Through December 31, 2026, automatic Copilot code reviews run with Adaptive effort will receive a 30% discount. [Terms](http://gh.io/ccr-holiday-promotion-2026) apply.



Each time Copilot reviews a pull request or reviews code in your IDE, the interaction consumes AI credits. The amount depends on the model used and the number of tokens processed.

Code reviews have two cost components: AI credits for the model interaction (the review itself), and GitHub Actions minutes for the agentic capabilities (context gathering and tool use). For more information on GitHub Actions usage, see [Usage of GitHub Actions runners for agentic capabilities in code review](#usage-of-github-actions-runners-for-agentic-capabilities-in-code-review).

When a repository automatically requests a review billed to a member, AI credits consumption is attributed to the pull request author. If another user manually requests a review, consumption is attributed to that user instead.

For pull requests authored by Copilot cloud agent, usage is attributed first to the human co-author associated with the change. If the co-author cannot be billed, usage is billed directly to the organization.

For pull requests authored by other bots, or when a bot requests the review, usage is billed directly to the organization. These pull requests are eligible for agentic review.

Dependency vulnerability and license compliance scans add to the AI credits a review uses.

Enterprise or organization owners can choose the billing source for requests associated with organization members who have paid Copilot licenses. They can bill the member's entitlement or the organization that owns the repository. Billing the organization requires AI credits paid usage, but a budget is optional. This choice applies to both manually requested and automatic code reviews, and changes billing only. On its own, it does not grant access to Copilot code review.

### Default billing for licensed members

If an administrator has not saved a billing choice, eligible reviews associated with members who have paid Copilot licenses are billed to the organization that owns the repository. Organization settings respect inherited enterprise policies.

To bill members' entitlements instead, select **Member** in your enterprise or organization settings. Organization-funded reviews can increase your organization's spending.

The separate setting for members without a Copilot license is off by default. Choosing a billing source for licensed members does not enable access for members without a license or change GitHub Actions billing.

### Users without a Copilot license or plan that includes Copilot code review

Users without access to Copilot code review do not have a monthly allowance of AI credits for it. This includes users who have no Copilot license and users on the Copilot Free plan, which does not include Copilot code review.

When Copilot code review is enabled for these users, any AI credits they consume are billed directly to the organization or enterprise as paid additional usage. This applies to both manually requested reviews and automatic code reviews.

AI credits consumed by these users are not attributed to any individual user's budget. They appear as additional usage in billing reports.

### What happens when a budget is reached

For Copilot Business and Copilot Enterprise, code review access is governed by the budgets that apply to the selected billing source. If usage is billed to a user, code reviews are blocked when the user reaches their budget. If usage is billed to an organization, code reviews are blocked when the applicable organization budget, cost center budget, or enterprise spending limit is exhausted. Code reviews are blocked along with other AI credits-consuming features. See [Budgets](https://docs.github.com/en/copilot/concepts/billing-and-usage/organizations-and-enterprises/budgets#what-happens-when-a-user-is-blocked).

### Reviews requested with an external Copilot license

An external Copilot license is one that is not provided by the organization or enterprise that owns the repository, such as a personal license or a license from another enterprise. Licenses assigned by another organization in the same enterprise are not external.

Organization owners and repository administrators can optionally block reviews that people request with an external license. This setting does not stop automatic reviews configured by repository or organization rulesets. When the setting is enabled, Copilot is not offered as a reviewer to people using an external license, API review requests from those people do not start a review, and automatic reviews from their personal settings do not run. In personal repositories, only the repository owner or a direct collaborator can request a review. For configuration steps, see [Configure Code Review](https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/configure-code-review#customizing-copilot-code-review).

## Model usage

Copilot code review is a purpose-built product that uses a carefully tuned mix of models, prompts, and system behaviors to deliver consistent, high-quality feedback across a wide range of codebases. Model switching is not supported, as changing the model is likely to compromise reliability, user experience, and the quality of review comments.


> [!NOTE]
> Copilot code review may use models that are not enabled on your organization's "Models" settings page. The "Models" settings page only controls Copilot Chat.
>
> Since Copilot code review is generally available, all model usage will be subject to the generally available terms. See [Manage Policies](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-organization/manage-policies).


## Automatic pull request reviews

By default, Copilot only reviews a pull request if you assign it to the pull request. However, you can configure automatic reviews.

* **Users** can configure Copilot to automatically review the pull requests they create. This is available on the Copilot Pro, Copilot Pro+, and Copilot Max plans, and with a Copilot Business or Copilot Enterprise license. It is not available for managed user accounts.
* **Repository owners** can configure Copilot to automatically review all pull requests in the repository that are created by people with access to Copilot.
* **Organization owners** can configure Copilot to automatically review all pull requests in some or all of the repositories in the organization where the pull request is created by a Copilot user.

Copilot evaluates pull requests against two separate configurations: a user's settings and any applicable ruleset. These configurations are not hierarchical; neither inherits from or overrides the other. A pull request is reviewed automatically when at least one configuration is enabled. If both configurations are enabled on a pull request, Copilot still posts only one review.

If your organization has enabled Copilot code review without a Copilot license, automatic reviews also apply to pull requests created by organization members without a license. This applies to repositories covered by a policy where automatic reviews are enabled. For more information, see [Copilot code review without a Copilot license](#copilot-code-review-without-a-copilot-license).


### Triggering an automatic pull request review

The triggers for automatic code review depend on the configuration settings.

* Basic setting:
  * When you create a pull request as an "Open" pull request.
  * The first time you switch a "Draft" pull request to "Open".
* Review new pushes:
  * Every time you push a new commit to the pull request.
* Review draft pull requests:
  * Pull requests are automatically reviewed while they are still drafts, before you switch them to "Open".

When a pull request qualifies for automatic review, **Review new pushes** and **Review draft pull requests** apply if either the author's settings or an applicable ruleset turns them on. You cannot use your own settings to turn off push or draft reviews that a ruleset has turned on.

For full instructions, see [Configure Code Review](https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/configure-code-review).

> [!NOTE]
> Unless Copilot has been configured to review each push to a pull request, it will only review a pull request once. If you make changes to the pull request after it has been automatically reviewed and you want Copilot to re-review it, you can request this manually. Click the {% octicon "sync" aria-label="Re-request review" %} button next to Copilot's name in the **Reviewers** menu.

## Secret Protection AI Scan

The **Secret Protection AI Scan** setting enables secret detection in Copilot code review. When a review runs, the scan uses known patterns to detect credentials with recognizable formats. It also uses large language models and GitHub's purpose-built model to identify secrets without recognizable formats, such as passwords and credentials in connection strings. The scan checks added lines in pull request changes and reports findings in review comments.

Secret Protection scans consume
Secret Protection AI credits. Secret detection does not require a separate plan, but you need access to Copilot code review.

Once you enable the setting, secret detection runs at all review effort levels (Lite, Balanced, and Max), including when Adaptive selects the effort level. The setting remains opt in.

For enablement steps, see [Configure Code Review](https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/configure-code-review#enabling-secret-protection-ai-scan).

### Estimated secret detection consumption

The following table shows the estimated AI credits consumption of the secret detection component of a Copilot code review review. This consumption is in addition to the review consumption in [Estimated consumption](#estimated-consumption).

| Copilot code review review effort level | Typical range per scan |
| -------------------------- | ---------------------- |
| Lite, Balanced, or Max | 2 to 10 AI credits ($0.02 USD to $0.10 USD) |


These figures are estimates only and cover the secret scanning component of a review. They are not a range for the total consumption of the review. The estimates assume one scan of 1 to 5 different files, each submitted once with up to 1 MiB of scanned content.

Secret scanning rounds the scanned content of each file up to a whole MiB. Each whole MiB uses 2 AI credits (1 AI credit = $0.01 USD). For example, a 1.5 MiB file counts as 2 MiB and uses 4 AI credits ($0.04 USD), and 10 files of up to 1 MiB each use 20 AI credits ($0.20 USD).

Consumption depends on the amount of content and the number of files scanned, not on the number of secrets found. Actual consumption can fall outside these ranges and can change.


## Review effort level

Copilot code review offers several review effort levels:

* **Lite**: Standard review. Provides fast, targeted feedback on common issues such as bugs, security vulnerabilities, and style inconsistencies.
* **Balanced**: Routes pull requests to a higher-reasoning model for longer analysis of complex logic, security-sensitive code, and cross-service changes (default). Balanced reviews use more AI credits, and may consume marginally more GitHub Actions minutes, than Lite reviews.
* **Max**: The highest-effort review. Uses multiple high-reasoning models for the most intensive review of pull requests that require the most scrutiny.

You can select **Adaptive** to let Copilot choose Lite, Balanced, or Max based on the complexity and risk of your pull request. Adaptive never picks a level above the maximum review effort level set for your enterprise, organization, or repository. Unless you set a different default, the review effort level defaults to Balanced.

Alternatively, you can choose an effort level yourself:

* Use Max for high-risk or release-critical pull requests that need the most thorough review.
* Use Balanced for security-sensitive code, multi-service pull requests, or repositories with strict quality standards.
* Use Lite for routine changes where fast feedback is more important than exhaustive analysis.

Higher effort levels consume more AI credits. On average, a review costs an estimated $0.25 USD with Lite, $1.50 USD with Balanced, and $10 USD with Max. For typical ranges, see [Estimated consumption](#estimated-consumption).

You can select an effort level or Adaptive when requesting a review in the pull request, under the **Reviewers** section where Copilot appears as a reviewer.

You can also set an effort level or set Adaptive as the default Copilot review effort in your Copilot code review settings. Organization owners can set a default Copilot review effort for automatic code reviews in their organization. Repository administrators can override the organization default for a specific repository.

When Copilot determines which review effort to use, it checks the following options in order and uses the first one that applies:

1. A Copilot review effort chosen when the review is requested
1. A Copilot review effort previously used on this pull request
1. The requestor's Copilot review effort. For a new pull request, the requestor is the author. When someone marks a draft ready for review, that person is the requestor.
1. A Copilot review effort set for the repository
1. A Copilot review effort set for the organization, or the repository owner's Copilot review effort on a user-owned repository
1. A Copilot review effort set for the enterprise
1. GitHub's built-in default, which is Balanced

After Copilot code review reviews a pull request, the pull request overview comment shows the effort level used for each review run.

For configuration steps, see [Configure Code Review](https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/configure-code-review).

## Copilot approvals

Every Copilot code review includes an approval assessment in the overview comment, indicating whether Copilot has determined the pull request ready to approve after reviewing it. By default, Copilot's reviews do not count toward required approvals for the pull request.

When Copilot approvals are enabled in repository, organization, and enterprise settings, Copilot can submit an approving review that satisfies your repository's required-approval rule the same way a teammate's approval would. If new commits are pushed after Copilot approves, the approval is dismissed, and you can re-request a review.

## MCP servers and agent skills for code review

Copilot code review can use repository-level agent skills and MCP servers when they are relevant to the review.

Copilot code review is more likely to use skills and MCP context when your repository or pull request gives clear signals, including review-focused skill directory names, custom instructions that reference MCP context, and pull request descriptions that include identifiers referencing configured MCP servers such as issue keys or incident IDs.

### Agent skills

If your repository includes agent skills, Copilot code review can automatically use relevant skills when reviewing a pull request, extending Copilot beyond its built-in analysis.

When reviewing a pull request, Copilot reads repository custom instructions, agent instructions, and agent skills from the head branch (the branch with your changes), not the base branch. For example, when merging `my-feature-branch` into `main`, Copilot uses the instructions and skills in `my-feature-branch`, so you can test changes to them in the same pull request without merging them first.


For setup details, see [Add Skills](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills).

### MCP servers

Copilot code review can use MCP servers to pull context directly into the review from the third-party platforms and internal systems your team uses, including issue tracking, documentation, service catalogs, and incident tooling.

The GitHub MCP server and Playwright MCP server are enabled by default.

You can configure MCP servers in your repository settings. Repository MCP configuration on GitHub applies to both Copilot cloud agent and Copilot code review. Changes you make to repository MCP settings affect both features. For setup details, see [Configure MCP Servers](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/configure-mcp-servers).

In repository settings, **Allow Copilot to use MCP tools when reviewing pull requests** is enabled by default. Disable this setting if you want MCP servers available only for Copilot cloud agent, and not for Copilot code review. For step-by-step instructions, see [Configure MCP Servers](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/configure-mcp-servers#disabling-mcp-tools-for-code-review).

## Dependency scans

On GitHub.com, repository administrators and organization owners can enable scans for dependencies added or changed in pull requests. The scans are off by default.

* **Dependency vulnerabilities** checks for GitHub-reviewed advisories in the GitHub Advisory Database. Low-severity advisories are not reported.
* **License compliance** checks licenses against a built-in set of commonly allowed open source licenses, not your enterprise's license policy. If a ruleset with the **Require license compliance results before merging** condition applies to the pull request's base branch, this scan does not run.

The scans check supported package manager manifests, such as `package.json`, `pyproject.toml`, and `go.mod`. They can also check transitive dependencies, but only those that the pull request adds or changes in a lockfile. They do not run on lockfile-only changes. Both scans support npm, pip, Maven, NuGet, Composer, Go modules, Rust, RubyGems, and pub. The vulnerability scan also supports Erlang and Swift.

Copilot reports findings as review comments on added manifest lines. If license information is unavailable, the scan does not report it as a license finding. If a scan cannot check a package, Copilot might not approve the pull request.

## Excluded files

Some file types are excluded from Copilot code review:

* Some dependency management files, such as Gemfile.lock
* Log files
* SVG files

If you include these file types in a pull request, Copilot code review will not review the file.

For more information, see [Review Excluded Files](https://docs.github.com/en/copilot/reference/review-excluded-files).

## Enhancing Copilot's knowledge of a repository

The more Copilot knows about the code in your repository, the tools you use, and your coding standards and practices, the more accurate and useful its reviews will become. You can enhance Copilot's knowledge of your repositories in two ways.

### Custom instructions

These are short, natural-language statements that you write and store as one or more files in a repository. If you are the owner of an organization on GitHub, you can also define custom instructions in the settings for your organization. For more information, see [Custom Instructions](https://docs.github.com/en/copilot/concepts/prompting-and-context/custom-instructions#about-repository-custom-instructions).

### Choosing between custom instructions, AGENTS.md, and skills

Copilot code review can draw on several sources of customization, and each serves a different purpose. Use `.github/copilot-instructions.md` for repository-wide rules specific to Copilot, use path-specific `*.instructions.md` files under `.github/instructions/` for rules that apply only to certain files or directories, use `AGENTS.md` for standing rules you want to share across AI tools and agents, and use skills for task-specific workflows that Copilot runs on demand. The following table summarizes when to use each and how to provide rules.

| Use | `copilot-instructions.md` | Path-specific `*.instructions.md` | `AGENTS.md` | Skills |
| --- | --- | --- | --- | --- |
| Best for | Repository-wide, always-on rules for Copilot | Always-on rules for specific paths, file types, or directories | Always-on rules shared across AI agents | Task-specific review workflows |
| Stored in | `.github/copilot-instructions.md` | `.github/instructions/**/*.instructions.md` | Repository root (`AGENTS.md`) | `.github/skills/...` |
| Examples | Coding standards, architecture defaults, test expectations | `content/**` writing rules, `src/**` coding conventions, language-specific guidance | Shared repository conventions that should apply beyond Copilot | Reviews, releases, migrations, analysis |
| Activation | Automatic | Automatic when the changed files match the instruction scope | Automatic (read from repository root) | Automatic when relevant (e.g. review-focused skills such as `code-review`), or on demand |
| Scope | Repository-wide and Copilot-specific | Repository sub-paths and Copilot-specific | Cross-tool / agent-agnostic | Invoked per task |
| Rule | "Copilot, always know this for this repository" | "Copilot, always know this when working in these paths" | "Any agent, always know this" | "Do this when needed" |

For more information, see [Add Skills](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills) and [Add Repository Instructions](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions).

### Copilot Memory

When repository settings and applicable policies allow it, Copilot can store useful details it has learned about a repository and use them when reviewing pull requests. Copilot code review uses repository-level facts, not user-level preferences. For defaults and settings, see [Copilot Memory](https://docs.github.com/en/copilot/concepts/prompting-and-context/copilot-memory#default-settings).

## Getting detailed code quality feedback across your repository

GitHub Copilot code review reviews the changes in a pull request and suggests fixes. To add systematic feedback on the reliability and maintainability of your code, on pull requests and across your default branch, enable GitHub Code Quality.

GitHub Code Quality complements Copilot code review by adding:

* **Rules-based  CodeQL-powered analysis** on pull requests and on your default branch.
* **Test-coverage metrics** on pull requests, so you can see whether a change maintains or reduces coverage.
* **One-click, Copilot-powered fixes**, including delegating remediation to Copilot cloud agent.
* **Optional merge gating** with rulesets, so pull requests with unresolved rules-based findings (or that miss a coverage threshold) can be blocked from merging.

For more information, see [Code Quality](https://docs.github.com/en/code-security/concepts/code-quality/code-quality).

## Validating Copilot code reviews

Copilot is not guaranteed to spot all problems or issues in a pull request. Sometimes it will make mistakes. Always validate Copilot's feedback carefully. Supplement Copilot's feedback with a human review.

For more information, see [Agents](https://docs.github.com/en/copilot/responsible-use/agents).

## Next steps

* [Configure Code Review](https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/configure-code-review)
