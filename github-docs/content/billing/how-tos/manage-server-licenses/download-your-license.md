# Downloading your license for GitHub Enterprise

> [!NOTE] If you currently pay for your GitHub Enterprise licenses through a volume, subscription, or prepaid agreement, you will continue to be billed in this way until your agreement expires or you are invited to transition. At renewal, you have the option to switch to the metered billing model.




## About license files for GitHub Enterprise

After you purchase or upgrade a license for GitHub Enterprise from [GitHub's Sales team](https://github.com/enterprise/contact), you must download your new license file. For more information about licenses for GitHub Enterprise, see [Ghes License Files](https://docs.github.com/en/billing/concepts/enterprise-billing/ghes-license-files).

If you'd like to renew or add user licenses to GitHub Enterprise, or if you have questions about your license, contact [GitHub's Sales team](https://github.com/enterprise/contact). Your new license file will be available for download immediately after you complete your order.


## Downloading your license file

There are three possible ways to download a license file for GitHub Enterprise Server.

1. If you are using a trial of GitHub Enterprise Server, if you do not have an enterprise account on GitHub Enterprise Cloud, if you have GHE.com with volume license billing, or if you are not sure, you may be able to download your license file from the GitHub Enterprise website.

1. If you are an existing GitHub Enterprise customer with an enterprise account on GitHub Enterprise Cloud, or if you have GHE.com with metered license billing, you can download your license file from GitHub.com or GHE.com.

1. If your enterprise uses metered license billing, you can use the REST API on GitHub.com or GHE.com to download your newest existing license file.

If you have any questions about downloading your license, contact [GitHub's Sales team](https://github.com/enterprise/contact). For more information about enterprise accounts, see [Enterprise Accounts](https://docs.github.com/en/enterprise-cloud@latest/admin/concepts/enterprise-fundamentals/enterprise-accounts) in the GitHub Enterprise Cloud documentation.{% elsif ghec %}.

## Downloading your license file from the GitHub Enterprise website

Go to the [GitHub Enterprise website](https://enterprise.github.com/download) to download your license file.

## Downloading your license file from GitHub.com or GHE.com

You must be an enterprise owner to download a license file from GitHub.com or GHE.com.

1. Navigate to GitHub Enterprise Cloud.
1. In the top-right corner of GitHub, click your profile picture.
1. Depending on your environment, click **Enterprise**, or click **Enterprises** then click the enterprise you want to view.

1. At the top of the page, click **{% octicon "credit-card" aria-hidden="true" aria-label="credit-card" %} Billing and licensing**.
1. Click **Licensing** to show detailed information on license use.

1. Optionally, if a yellow banner appears, click **Generate new license** to generate a new license key. A yellow banner appears in either of the following situations:
   * Your license usage for GitHub Enterprise Cloud has changed. For metered billing enterprises, this means the consumed Cloud license count has increased, and you can generate a new license with updated seat capacity.
   * Your current server license key expires within 30 days.

   > [!NOTE]
   > If your enterprise uses metered (usage-based) billing, the seat count in your generated Server license is based on the number of **consumed Cloud licenses** at the time of generation. The license is valid for one year. For more information about how Cloud and Server license usage work together, see [Combined Enterprise Use](https://docs.github.com/en/billing/concepts/enterprise-billing/combined-enterprise-use).

1. Scroll down to "Enterprise Server licenses". Next to the license you want to download, click **{% octicon "download" aria-hidden="true" aria-label="download" %} Download**.

## Downloading your license file using the REST API

Use `GET /enterprises/{enterprise}/server-licenses/download` to download your enterprise's newest existing license file from GitHub.com or GHE.com. The endpoint is not available on a GitHub Enterprise Server appliance and does not generate or renew licenses.

### Prerequisites

These instructions use a personal access token (classic). Before you start, check these requirements:

* **Enterprise eligibility:** Your enterprise must be eligible for metered GitHub Enterprise Server licensing and must not be a trial or suspended enterprise. Volume licenses are not supported by this endpoint.
* **Your access:** You must be an enterprise owner, billing manager, or have an enterprise custom role with billing-read (`read_enterprise_billing`) or billing-write permission. Being an organization administrator alone is not sufficient. These API permissions do not change the owner-only website permissions.
* **Token scopes:** Your token must have the `manage_billing:enterprise` or `admin:enterprise` scope. The `read:enterprise` scope alone is not sufficient. Fine-grained personal access tokens and OAuth app tokens are not supported. See [Managing Your Personal Access Tokens](https://docs.github.com/en/enterprise-cloud@latest/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) in the GitHub Enterprise Cloud documentation.
* **Token platform:** Your token must be created on the platform you are downloading from. A token from GitHub.com does not authorize a request to GHE.com.

Geographic restrictions apply to your enterprise's billing country and the billing and trade controls country information recorded for your account. If a restriction applies to either your enterprise or your account, the API returns `451`.

### Which license is downloaded

Each request selects the newest-created license record for your enterprise. You cannot supply a license reference, select a historical record, or fall back to an older file.

Expired or canceled records are still selectable, so the newest record does not necessarily have an available file or a license that is unexpired or suitable for your appliance.

### Downloading the file

The endpoint supports API versions `2022-11-28` and `2026-03-10`. The `X-GitHub-Api-Version` header is optional. If you omit it, the default version, currently `2022-11-28`, applies.

1. Run the command for your platform. Replace `ENTERPRISE` with your enterprise slug and `YOUR-TOKEN` with your personal access token (classic). For GHE.com, also replace `SUBDOMAIN` with your enterprise's dedicated subdomain. Each command makes one request and saves the binary response to `license.ghl`. The `--fail` option prevents an HTTP error's JSON response from being saved as a license file.

   For GitHub.com:

   ```shell
   curl --fail --show-error \
     --output license.ghl \
     --header "Accept: application/octet-stream" \
     --header "Authorization: Bearer YOUR-TOKEN" \
     --header "X-GitHub-Api-Version: 2026-03-10" \
     "https://api.github.com/enterprises/ENTERPRISE/server-licenses/download"
   ```

   For GHE.com:

   ```shell
   curl --fail --show-error \
     --output license.ghl \
     --header "Accept: application/octet-stream" \
     --header "Authorization: Bearer YOUR-TOKEN" \
     --header "X-GitHub-Api-Version: 2026-03-10" \
     "https://api.SUBDOMAIN.ghe.com/enterprises/ENTERPRISE/server-licenses/download"
   ```

1. Check that curl exits successfully before using `license.ghl`. If the request fails, do not use the output file.

### Troubleshooting download errors

The API returns errors as JSON, not as license files. A `404` response can indicate an unavailable or ineligible enterprise, or a missing license record or file. It does not indicate license-generation progress or failure.

For supported authentication methods, status codes, and response details, see [Licensing](https://docs.github.com/en/enterprise-cloud@latest/rest/enterprise-admin/licensing) in the GitHub Enterprise Cloud documentation.

## Uploading your license file

After you download your license file, you can upload the file to GitHub Enterprise Server to validate your application. Uploading uses your separate appliance host, appliance credentials, and network access to the appliance, not the cloud API host or token used for downloading. For more information, see [Upload New License](https://docs.github.com/en/enterprise-server@latest/billing/how-tos/manage-server-licenses/upload-new-license) in the GitHub Enterprise Server documentation.{% elsif ghes %}[Upload New License](https://docs.github.com/en/enterprise-server@latest/billing/how-tos/manage-server-licenses/upload-new-license).
