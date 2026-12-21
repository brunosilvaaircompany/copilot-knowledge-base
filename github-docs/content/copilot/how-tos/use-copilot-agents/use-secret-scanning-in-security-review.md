# Scan for secrets in an on-demand security review

> [!IMPORTANT]
> Starting January 29, 2027, when it becomes generally available, secret scanning will be on by default when you run the `security-review` agent on demand in Copilot CLI, the Copilot app, Visual Studio Code Chat, and supported Copilot SDK integrations. Eligible reviews continue to consume Secret Protection AI credits. Until then, secret scanning in security reviews remains opt in.
 For more information, see [Billing notice for on-demand security reviews](#billing-notice-for-on-demand-security-reviews).

## About secret detection in security reviews



You can add secret scanning detectors to the `security-review` agent. This integration is in public preview and off by default until January 29, 2027. If secret detection is off, the agent still performs its existing LLM-based security review.

When secret detection is on, secret scanning adds these detectors to the agent's review:

* **Provider patterns**: Detect credentials with recognizable formats. See [Supported Secret Scanning Patterns](https://docs.github.com/en/code-security/reference/secret-security/supported-secret-scanning-patterns#supported-provider-patterns).
* **Fine-tuned model**: GitHub's model analyzes surrounding code to identify likely secrets without recognizable formats, including passwords and credentials in connection strings.



The scanner processes code collected by the agent during the review. It does not automatically scan every changed file or search repository history. Findings are returned in the agent's security review output.

## Billing

No additional plan is required specifically for on-demand secret scanning. You still need access to one of the supported Copilot surfaces.

Secret Protection scans consume
Secret Protection AI credits.

### Billing notice for on-demand security reviews

Review the following changes to plan for the new default. This notice applies to secret scanning in the on-demand `security-review` agent. It does not change Copilot code review.

#### What's changing

On January 29, 2027:

* **Default**: Eligible reviews will have secret scanning on by default, instead of opt in.
* **Surfaces**: The change applies when you run the `security-review` agent on demand in Copilot CLI, the Copilot app, Visual Studio Code Chat (in Copilot harness sessions), and supported Copilot SDK integrations. A review is eligible only if the surface meets the requirements in [Enabling secret detection and running a review](#enabling-secret-detection-and-running-a-review), such as GitHub authentication for the SDK.

#### What isn't changing

* **On-demand only**: Secret detection runs only when you run the `security-review` agent. It does not scan in the background and does not search repository history.
* **Plan requirements**: No additional plan is required.
* **Billing**: Eligible reviews already consume Secret Protection AI credits during public preview and will continue to do so after the default changes. These charges appear under the Secret Protection AI Credit SKU (`secret_protection_ai_unit`). For more information, see [Product And Sku Names](https://docs.github.com/en/billing/reference/product-and-sku-names).
* **Copilot code review**: The Copilot code review default does not change. Secret detection in Copilot code review is still opt in. Once enabled, it runs at all review effort levels (Lite, Balanced, and Max). For more information, see [Code Review](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review#secret-protection-ai-scan).

### Estimated consumption

The following table shows the estimated AI credits consumption of the secret scanning component of an on-demand `security-review` review.

| Review type | Typical range per scan |
| -------------------------- | ---------------------- |
| On-demand `security-review` agent | 2 to 10 AI credits ($0.02 USD to $0.10 USD) |


These figures are estimates only and cover the secret scanning component of a review. They are not a range for the total consumption of the review. The estimates assume one scan of 1 to 5 different files, each submitted once with up to 1 MiB of scanned content.

Secret scanning rounds the scanned content of each file up to a whole MiB. Each whole MiB uses 2 AI credits (1 AI credit = $0.01 USD). For example, a 1.5 MiB file counts as 2 MiB and uses 4 AI credits ($0.04 USD), and 10 files of up to 1 MiB each use 20 AI credits ($0.20 USD).

Consumption depends on the amount of content and the number of files scanned, not on the number of secrets found. Actual consumption can fall outside these ranges and can change.




## Enabling secret detection and running a review

Follow the steps for your Copilot surface. Until January 29, 2027, you must complete these steps to opt in.

### Copilot CLI

1. In an interactive session, run `/settings aiSecretDetection on`.
1. Then, run `/security-review`, or ask your coding agent to use the `security-review` agent.

### Copilot app

1. Open app settings, select **Experimental**, then turn on **AI secret detection**.
1. Run `/security-review`, or ask your coding agent to use the `security-review` agent.

### Visual Studio Code

Before you begin, make sure you're using Visual Studio Code version 1.149 or later. If your organization restricts preview features, an organization owner or enterprise owner must enable them.

1. Open the Settings editor and turn on the `chat.copilot.securityReview.secretDetection.enabled` setting.
1. In a Copilot harness session in Chat, run `/security-review`.

The setting applies to new and resumed sessions. For more information, see the [Visual Studio Code 1.149 release notes](https://code.visualstudio.com/updates/v1_149#_detect-secrets-with-security-review-preview).

### Copilot SDK

Before you begin, configure GitHub authentication on the SDK client, for example with a token obtained through GitHub CLI sign-in. A model-provider API key alone does not provide the GitHub credential required for secret scanning. Tokens issued by an OAuth app you created are not currently supported for secret scanning. Setting the session feature flag does not bypass these requirements. For more information about SDK authentication, see [Authenticate](https://docs.github.com/en/copilot/how-tos/copilot-sdk/auth/authenticate).

1. When creating a session, set the `SECURITY_REVIEW_FINE_TUNED_MODEL` feature flag to `true`.
1. Delegate to `security-review` from the session agent, or call `session.rpc.tasks.startAgent` with `agentType: "security-review"`.



## Addressing detected secrets

If the security review detects a secret, review the finding, revoke or rotate any exposed credentials, and remove the secrets from your code.

## Sharing feedback

To share feedback about the public preview, join the [secret scanning community discussion](https://gh.io/community-secret-scanning).
