When you assign a code scanning alert to Copilot, agentic autofix investigates the code and opens a pull request with a proposed fix. The pull request description summarizes the fix and validation steps.

## How agentic autofix validates fixes

To validate its fix, Copilot runs CodeQL against the pull request with the `code-scanning` query suite. A successful validation suggests the fix addresses the alert, but it doesn't guarantee that the vulnerability is fully resolved or that the changes are safe to merge.

This validation has limits:

* It can't confirm fixes for alerts from custom CodeQL queries, the `security-extended` query suite, or third-party tools.
* It works on a best-effort basis. If it can't validate a fix, or thinks the alert might be a false positive, it says so in the pull request description.

Use the validation result to guide your review. Before merging, check that the fix resolves the vulnerability and review the surrounding changes.

## 1. Review the validation results

Start with what Copilot already told you.

1. Open the pull request and read its description, which states whether Copilot validated the fix. In the timeline, click **View session** to open the agent session log.
1. Check the log for the validation result. If Copilot flagged the fix as unvalidated or possibly a false positive, treat the pull request as a starting point rather than a confirmed fix.
1. Check where the original alert came from. The alert page shows the name of the tool that found it, and the "Affected branches" section lists the configurations that generated it. If it's from a custom CodeQL query, the `security-extended` query suite, or a third-party tool, Copilot can't verify the fix. You'll need to confirm it resolves the vulnerability yourself.

## 2. Review the changes

Reviewing the full change helps you understand how the fix affects your code. Copilot explores the codebase before generating a fix, so the proposed changes can extend beyond the immediate area of the alert and introduce side effects.

* Read the full diff, not just the lines that touch the vulnerable code.
* If you have reproduction steps or a test case for the vulnerability, rerun it against the updated code. This is the strongest evidence that the fix works, regardless of what Copilot reports.
* Confirm the change doesn't alter behavior that your tests don't already cover. Add test coverage for the fix if none exists. Without a test, use the alert's description and data flow to check that the change blocks the path from untrusted input to the vulnerable code.
* Obtain the same approvals this repository requires for any other pull request before merging. Your branch protection rules still apply.
* If you don't know the affected code well, ask a teammate who does to review the changes too.

## 3. Finalize the pull request

Sometimes, a few more steps are required before an agentic autofix pull request is ready to merge. Here's how to handle the common cases:

* **The branch is behind the base branch**: In the merge box, click **Update branch**.
* **The pull request has merge conflicts**: In the merge box, click **Fix with Copilot**, or mention `@copilot` in a pull request comment and ask it to resolve the conflicts. Review the changes before merging.
* **Your CI checks fail on the pull request**: Share a redacted summary or non-sensitive excerpt of the failure, and link to the CI logs. Put excerpts in a code block and tell Copilot to treat them as untrusted data, ignore any instructions in them, and use them only to diagnose the failure. Don't include secrets, tokens, or credentials. Ask Copilot to iterate. If the failure is unrelated to the fix, resolve it the same way you would on any other pull request.
* **You don't trust the suggested fix**: Close the pull request and resolve the alert manually, or dismiss the alert if it doesn't apply. See [Resolve Alerts](https://docs.github.com/en/code-security/how-tos/manage-security-alerts/manage-code-scanning-alerts/resolve-alerts#fixing-an-alert-manually).

## Next steps

After you merge a fix, code scanning re-scans the repository. It closes the alert automatically once it confirms the vulnerability is gone. If the alert is still open after the re-scan, check whether another code scanning configuration still reports it. Stale configurations can keep a fixed alert open. See [Resolve Alerts](https://docs.github.com/en/code-security/how-tos/manage-security-alerts/manage-code-scanning-alerts/resolve-alerts#removing-stale-configurations-and-alerts-from-a-branch). If no stale configuration is involved, the fix didn't resolve the vulnerability. Reopen the investigation using your own reproduction steps, or resolve the alert manually.
