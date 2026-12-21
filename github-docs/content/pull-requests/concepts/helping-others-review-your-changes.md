# Helping others review your changes

When you create a pull request, you’re asking others to review your changes and provide feedback. Pull requests that are focused, clear, and easy to follow help reviewers give better feedback and make confident suggestions.

## Making your changes easy to review

Clear context helps reviewers quickly understand what changed and why it matters. It reduces back-and-forth, makes review faster, and helps your team focus on the most important parts of the change. 

### Write small pull requests

Small, focused pull requests are easier to review and safer to merge. They help reviewers understand the purpose of the change, spot issues more quickly, and follow the history of the project later.

When a change grows large, consider splitting it into smaller pull requests that each serve one purpose.

### Provide context and guidance

A clear title and description help reviewers understand the problem, the approach, and the result. Good context often explains why the change is needed, what changed, and where reviewers should pay special attention.

Guidance is especially helpful when a pull request touches many files or requires a specific review order. For example, you can point reviewers to the most important files first or explain what type of feedback would be most useful. You can also use GitHub Copilot to generate a summary of your pull request.



### Share evidence with pull request artifacts

> [!NOTE]
> Pull request artifacts are in public preview. For more information, see [Pull Request Artifacts](https://docs.github.com/en/pull-requests/reference/pull-request-artifacts).

Pull request artifacts give reviewers one place to find evidence about a change, such as screenshots, diagrams, test results, or code review summaries. People, apps, workflows, and agents can publish artifacts to a pull request's **Artifacts** tab, instead of spreading that evidence across conversation comments.

An artifact can be associated with a specific commit, so reviewers can tell which version of the change it describes. 



### Review your own pull request first

Reviewing your own pull request before asking others to review it helps you catch mistakes early. It also shows reviewers that the pull request is ready for their attention.

A self-review can include reading the diff, checking for accidental changes, and making sure relevant builds or tests have run.

### Review for security

Security reviews help catch risk before a pull request is merged. This is especially important when a pull request changes dependencies, authentication, permissions, workflows, or code that handles sensitive data.

GitHub can surface security information in pull requests, such as dependency changes, dependency review results, and code scanning checks. Use these signals to resolve issues early or to highlight risks that need reviewer attention. 

If your repository has code scanning set up as a check, GitHub Copilot Autofix can suggest fixes for security vulnerabilities.

## Keeping your team informed

Pull requests can do more than document code changes—they’re also a way to keep your team informed about the status of your work. Visible progress helps reduce separate status updates and keeps everyone aligned.



### Use GitHub Copilot to generate pull request summaries

> [!NOTE]
> Copilot features require a Copilot plan. See [Plans](https://docs.github.com/en/copilot/get-started/plans).

Copilot can generate a pull request summary on GitHub. A generated summary can help reviewers understand the main changes, but you should review it carefully and add context that only you know.

Summaries are most useful when they explain the purpose of the change, call out important files, and highlight anything reviewers should examine closely. 



### Link to related issues or projects

Connecting a pull request to issues or projects shows how the work fits into the larger project. Links help reviewers understand priority, track progress, and find related discussions.

Use issue-closing keywords when a pull request should close an issue after merging. You can also link to Projects so people can track work in one place. 

### Highlight the status with labels

Status labels help reviewers understand whether a pull request is ready for review, blocked, or still in progress. Clear labels make it easier for people to prioritize reviews and avoid reviewing work before it is ready. 

## Further reading
* [Resolving Reviews](https://docs.github.com/en/pull-requests/concepts/resolving-reviews)
* [Linking A Pull Request To An Issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue)
* [Managing Labels](https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work/managing-labels)
