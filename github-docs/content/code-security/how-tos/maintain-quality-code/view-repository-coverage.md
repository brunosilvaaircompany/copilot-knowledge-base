# Viewing code coverage for your repository

> [!NOTE]
> The repository coverage overview is in public preview and subject to change.


## Prerequisites

* Code Quality is enabled for your repository.
* Code coverage is configured for your repository. See [Set Up Code Coverage](https://docs.github.com/en/code-security/how-tos/maintain-quality-code/set-up-code-coverage).

## Viewing code coverage

The **Code coverage** overview shows a snapshot of your repository's coverage at a glance, highlighting the current line coverage and trends over time.

1. Navigate to the **{% octicon "shield" aria-hidden="true" aria-label="shield" %} Security and quality** tab of your repository.

1. Click to expand **{% octicon "code-review" aria-hidden="true" aria-label="code review" %} Code quality**, then click **Standard findings**.

1. In the top right corner of the "Code coverage" score card, click **View insights**.
1. To understand current coverage on your default branch, review the "Total line coverage" percentage:
   * The line coverage percentage represents the number of lines covered by tests divided by the total number of executable lines, expressed as a percentage. If you upload multiple reports, each line is counted once. See [How total line coverage is calculated](/code-security/reference/code-quality/code-coverage#how-total-line-coverage-is-calculated).
   * If a coverage goal is set, compare this percentage with the goal to see whether your coverage meets it.
1. To see whether coverage is improving or declining over time, review the "Line coverage over time" line graph. Use the time period dropdown to select the last 14, 30, or 90 days.
1. Optionally, to filter the results, use both the `language` and `label` filters to select the coverage you want to review. You must use both filters.
1. To set a coverage goal, to the right of "Total line coverage", click {% octicon "gear" aria-label="Change coverage goal" %} and enter the desired percentage.

## Next steps

To improve coverage in the files that need it most, use Copilot to write tests. See [Testing Code](https://docs.github.com/en/copilot/tutorials/copilot-cookbook/testing-code).
