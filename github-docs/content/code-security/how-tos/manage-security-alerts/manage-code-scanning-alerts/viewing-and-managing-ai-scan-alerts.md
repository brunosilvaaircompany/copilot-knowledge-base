# Viewing and managing AI Scan alerts on your repository's default branch

> [!NOTE]
> AI Scan for repositories is in public preview and subject to change.


## Prerequisites

AI Scan for repositories must be enabled for your repository. See [Ai Scan For Repositories](https://docs.github.com/en/code-security/concepts/code-scanning/ai-scan-for-repositories#enabling-ai-scan-for-repositories).

## Scheduling weekly scans

Repository administrators and security managers can turn on weekly scans for a repository. This keeps the security backlog current without requiring you to start each scan manually. Weekly scans are off by default. Each run scans the repository's default branch and uses AI credits and GitHub Actions minutes.

To spread scans across the week, the first weekly scan runs at a random time within seven days of turning on the schedule. After that, the repository is scanned at the same day and time each week. Scheduled scans do not start between 00:00 and 03:00 UTC. If you turn weekly scans off and on again, a new first scan time is chosen.

To get results sooner, [start a scan on demand](#running-a-scan). Organization owners and security managers can also start scans for up to 20 repositories at once at the organization level.

1. On GitHub, navigate to the main page of the repository.

1. Under your repository name, click **{% octicon "gear" aria-hidden="true" aria-label="gear" %} Settings**. If you cannot see the "Settings" tab, select the **{% octicon "kebab-horizontal" aria-label="More" %}** dropdown menu, then click **Settings**.

   ![Screenshot of a repository header showing the tabs. The "Settings" tab is highlighted by a dark orange outline.](/assets/images/help/repository/repo-actions-settings.png)

1. In the "Security and quality" section of the sidebar, click **{% octicon "codescan" aria-hidden="true" aria-label="codescan" %} Advanced Security**.

1. Turn on **Weekly scan** in the "Code Security" section, under "AI Scan for repositories".

To stop weekly scans, turn off **Weekly scan**.

## Running a scan

You can start an on-demand scan of your repository's default branch even when weekly scans are on. You can't start another scan while one is in progress.

1. On GitHub, navigate to the main page of the repository.

1. Under the repository name, click the **{% octicon "shield" aria-hidden="true" aria-label="shield" %} Security and quality** tab. If you cannot see the "{% octicon "shield" aria-hidden="true" aria-label="shield" %} Security and quality" tab, select the **{% octicon "kebab-horizontal" aria-hidden="true" aria-label="kebab-horizontal" %}** dropdown menu, and then click **{% octicon "shield" aria-hidden="true" aria-label="shield" %} Security and quality**.

1. In the left sidebar, click **{% octicon "codescan" aria-hidden="true" aria-label="codescan" %} Code scanning**.

1. Open the **AI Scan** dropdown in the top-right corner.
1. Select **Start scan**.
1. Wait for the scan to complete.

## Checking scan status

On the repository's code scanning page, open the **AI Scan** dropdown. Under "Standard scan," the panel shows the last scan's status and completion time, if available. It also indicates whether the scan was scheduled or started on demand, when that information is available. If weekly scans are on, the panel shows when the next scan is scheduled.

If a scheduled run is skipped, the next run stays on the weekly schedule. A run can be skipped if another scan is already running, no AI credits are available, no billing owner is selected, or GitHub Actions is disabled for the repository.

## Viewing AI Scan alerts

When the scan finishes, its findings appear in the code scanning alert list. Filter the list by the **AI Scan** tool to review them.

Use the existing alert assessment and remediation workflows:

* To review and prioritize findings, see [Assess Alerts](https://docs.github.com/en/code-security/how-tos/manage-security-alerts/manage-code-scanning-alerts/assess-alerts).
* To fix alerts manually or with Copilot, see [Resolve Alerts](https://docs.github.com/en/code-security/how-tos/manage-security-alerts/manage-code-scanning-alerts/resolve-alerts).

## Checking fixes and closing alerts

Merging a potential fix into the default branch does not trigger a scan. To check whether the fix resolves the alert, wait for the next weekly scan if one is scheduled, or [start a scan on demand](#running-a-scan).

During public preview, an alert only closes automatically after a new scan if the fix changes the exact line of code that triggered the alert. Otherwise, you must manually close the alert.
