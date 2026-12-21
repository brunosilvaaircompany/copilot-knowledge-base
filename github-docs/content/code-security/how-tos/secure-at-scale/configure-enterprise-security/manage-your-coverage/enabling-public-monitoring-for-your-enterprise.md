# Enabling public monitoring for your enterprise

## Prerequisites

Before enabling public monitoring, ensure your enterprise has one of the following:

* An active GitHub Secret Protection trial
* A paid license for GitHub Advanced Security or GitHub Secret Protection

If your enterprise pays for secret scanning through metered billing, it must have at least one license for either product in use. Enable Secret Protection on at least one private or internal repository with a committer who was active in the past 90 days. Public repositories don't count toward metered license usage. Activity in archived repositories doesn't count toward the active committer requirement.

Enterprises with volume/subscription licenses don't need to have a license in use to enable public monitoring. See [GitHub Advanced Security](https://docs.github.com/en/billing/concepts/product-billing/github-advanced-security).


If your enterprise uses GitHub Enterprise Cloud with data residency, we strongly recommend configuring at least one verified domain. Verified domain matching is the only way public monitoring can attribute secrets to your enterprise. See [Verifying Or Approving A Domain For Your Enterprise](https://docs.github.com/en/admin/configuring-settings/configuring-user-applications-for-your-enterprise/verifying-or-approving-a-domain-for-your-enterprise).

> [!NOTE]
> A verified domain isn't required to enable public monitoring. For enterprises not using GitHub Enterprise Cloud with data residency, configuring one is optional, but it provides full attribution coverage. See [Public Monitoring](https://docs.github.com/en/code-security/concepts/secret-security/public-monitoring#attribution-methods).

## Enabling public monitoring


1. In the top-right corner of GitHub Enterprise Server, click your profile picture, then click **Enterprise settings**.


1. At the top of the page, click {% octicon "gear" aria-hidden="true" aria-label="gear" %} **Settings**.

1. In the left sidebar, click **{% octicon "codescan" aria-hidden="true" aria-label="codescan" %} Advanced Security**.

1. Under "Additional Settings," toggle **Public monitoring**.
