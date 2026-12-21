# Preventing unauthorized access

GitHub requires a password to perform sensitive actions, such as adding new SSH keys, authorizing applications, or modifying team members.

After changing your password, you should perform these actions to make sure that your account is secure:

* Enable two-factor authentication on your account so that access requires more than just a password. For more information, see [About Two Factor Authentication](https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/about-two-factor-authentication).
* Add a passkey to your account to enable a secure, passwordless login. Passkeys are phishing-resistant, and they don't require memorization or active management. See [About Passkeys](https://docs.github.com/en/authentication/authenticating-with-a-passkey/about-passkeys).
* Review your SSH keys, deploy keys, and authorized OAuth apps and GitHub Apps and revoke unauthorized or unfamiliar access in your SSH and Applications settings. For more information, see [Reviewing Your SSH Keys](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/reviewing-your-ssh-keys), [Reviewing Your Deploy Keys](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/reviewing-your-deploy-keys), [Reviewing Your Authorized OAUTH Apps](https://docs.github.com/en/apps/oauth-apps/using-oauth-apps/reviewing-your-authorized-oauth-apps), and [Reviewing And Revoking Authorization Of GitHub Apps](https://docs.github.com/en/apps/using-github-apps/reviewing-and-revoking-authorization-of-github-apps).
* If you believe your account may be compromised, you can revoke all your authorizations or delete all your credentials at once. See [Revoking Your Credentials](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/revoking-your-credentials).

* Verify all your email addresses. If an attacker added their email address to your account, it could allow them to force an unintended password reset. For more information, see [Verifying Your Email Address](https://docs.github.com/en/account-and-profile/how-tos/email-preferences/verifying-your-email-address).

* Review your account's security log. This provides an overview on various configurations made to your repositories. For example, you can ensure that no private repositories were turned public, or that no repositories were transferred. For more information, see [Reviewing Your Security Log](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/reviewing-your-security-log).
* Review the webhooks on your repositories. Webhooks could allow an attacker to intercept pushes made to your repository. For more information, see [About Webhooks](https://docs.github.com/en/webhooks/about-webhooks).
* Make sure that no new deploy keys were created. This could enable outside servers access to your projects. For more information, see [Managing Deploy Keys](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/managing-deploy-keys#deploy-keys).
* Review recent commits made to your repositories.
* Review the list of collaborators for each repository.


## Troubleshooting

### Account is restricted after suspected compromise

If GitHub detects suspicious activity, your personal account may be temporarily restricted while you can still sign in. During this time, your profile URL, contribution graph, search visibility, or sensitive account actions may be unavailable. Alternatively, we may suspend the account for security reasons. If you’re unable to access your account at all, please contact GitHub Support.

If you see restrictions on your account, complete the following steps to secure your account:

1. Change your GitHub password. For more information, see [Updating Your GitHub Access Credentials](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/updating-your-github-access-credentials#changing-an-existing-password).
1. Review your security settings and remove unfamiliar apps, keys, and other credentials.
1. Secure the email account associated with GitHub and make sure you can access it.
1. Check your inbox (and spam folder) for security emails from GitHub and follow any instructions.

If restrictions remain after you secure your account, contact GitHub Support.

#### If an attacker changed your sign-in settings

If you own a personal account and can't sign in because an attacker changed your password, email address, or two-factor authentication settings, complete the following steps. If you lost access to your own two-factor authentication credentials, see [Recovering Your Account If You Lose Your 2Fa Credentials](https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/recovering-your-account-if-you-lose-your-2fa-credentials).

1. Secure the email account associated with GitHub and make sure you can access it.
1. Contact GitHub Support.

During its review, GitHub Support may temporarily suspend your account. GitHub Support may remove authentication settings changed by the attacker and send you a password-reset link that expires after 24 hours. After you regain access, complete the steps at the beginning of this article to secure your account.

### Recovering repository contents after a compromise

After you regain access and secure your personal account, you can recover the contents of an affected repository's default branch from a trusted commit. Changing the default branch does not remove untrusted commits or restore other branches.

1. On GitHub.com, navigate to the affected repository. Use **Activity** or **Commits** to review changes and identify the last trusted commit before the compromise.
1. View the repository at the trusted commit. In the commit history, next to the commit, click **Browse repository at this point**. Alternatively, open `https://{% ifversion fpt or ghec %}github.com/OWNER/REPO/tree/COMMIT-SHA`, replacing `OWNER`, `REPO`, and `COMMIT-SHA` with the repository owner, repository name, and trusted commit SHA.
1. Check that the files are the expected version, then use the branch dropdown to create a recovery branch from that commit. See [Managing Branches Within Your Repository](https://docs.github.com/en/pull-requests/how-tos/commit-changes/managing-branches-within-your-repository#creating-a-branch-using-the-branch-dropdown).
1. In the repository's **Settings**, change the default branch to the recovery branch. See [Changing The Default Branch](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-branches-in-your-repository/changing-the-default-branch).
{% endif %}
