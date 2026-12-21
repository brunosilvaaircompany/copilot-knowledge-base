# Giving reviews

Reviewing pull requests is one of the main ways people collaborate on GitHub. When you review a peer's work, you help catch issues early, share knowledge, and decide whether a change is ready to merge. 

## Commenting on changes

Anyone with read access can review and comment on proposed changes. As a reviewer, you can:

* Leave general feedback on the overall pull request.
* Comment on specific lines to ask questions or explain concerns.
* Suggest exact changes that the author can apply with a single click.

Review conversations appear in the pull request timeline so the whole team can follow the discussion and track decisions. 

## Requesting changes and approving

When you finish a review, you submit it with a decision that tells the author what to do next:

* **Comment** leaves general feedback without explicitly approving or requesting changes.
* **Approve** signals that the changes are ready to merge.
* **Request changes** flags feedback that the author should address before the pull request merges.

## Reviewing changes with more depth

Thorough reviews go beyond reading the diff top to bottom. GitHub gives you tools to review large or complex changes with precision:

* **Review one file at a time**, mark each file as **Viewed** to collapse it, and use the progress bar to track how much of the pull request you've covered.
* **Assess security and dependencies.** Dependency review shows how a pull request changes dependencies and whether it introduces known vulnerabilities, and code scanning surfaces alerts on the proposed changes.

* **Check the Artifacts tab** for supporting evidence and confirm which commit an artifact describes before relying on its conclusions. Pull request artifacts are in public preview. See [Adding Artifacts To A Pull Request](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/adding-artifacts-to-a-pull-request#viewing-artifacts).
* **Automate reviews with Copilot.** Copilot can perform automated code reviews on a pull request, comment on specific lines, and suggest changes, helping you catch common issues before a human reviewer looks at the code.


## Further reading

* [Reviewing Pull Requests Quickstart](https://docs.github.com/en/pull-requests/get-started/reviewing-pull-requests-quickstart)
* [Reviewing Dependency Changes In A Pull Request](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/reviewing-dependency-changes-in-a-pull-request) 

* [Code Review](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review).
