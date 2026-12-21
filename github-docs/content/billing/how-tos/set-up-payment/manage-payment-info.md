# Managing your payment and billing information

The payment methods available depend on your account type. Enterprise and organization accounts have more payment options than personal accounts. Invoiced enterprise accounts make their payments using other methods. For more information, see [Supported Payment Methods](https://docs.github.com/en/billing/reference/supported-payment-methods).

## Managing payment information

1. In the upper-right corner of any page on GitHub, click your profile picture.

1. Select the account you want to view and then access the "Billing & Licensing" pages:

   * **Personal accounts**: Click **Settings**, then in the **Access** section of the sidebar, click **{% octicon "credit-card" aria-hidden="true" aria-label="credit-card" %} Billing & Licensing**.
   * **Organizations**: Click **Your organizations**, then next to the organization, click **Settings**. In the organization sidebar, click **{% octicon "credit-card" aria-hidden="true" aria-label="credit-card" %} Billing & Licensing**.
   * For **enterprises**, click **Your enterprises**, then click the enterprise name. Click the **{% octicon "credit-card" aria-hidden="true" aria-label="credit-card" %} Billing & Licensing** tab at the top of the page.

1. From the list of "Billing & licensing" pages, click **Payment information** to display full details of your payment method.

1. To edit or remove your payment method:

   * **Bank card or PayPal**: In "Payment method", click **Edit** to update your payment information or click **Remove** to remove your payment information.
   * **Azure subscription**: Under "Azure subscription", click {% octicon "pencil" aria-label="Edit Azure Subscription" %} to edit your subscription or {% octicon "trash" aria-label="Delete Azure Subscription" %} to remove your subscription. See [Connect Azure Sub](https://docs.github.com/en/billing/how-tos/set-up-payment/connect-azure-sub).

>[!NOTE]
> * You may see an authorization hold on your provided payment method once it's updated or after accruing significant usage of metered services. GitHub initiates the release immediately, but your bank or card issuer may take a few days to make the funds available again. See [Authorization Holds](https://docs.github.com/en/billing/how-tos/troubleshooting/authorization-holds).
> * If you have a paid subscription and remove your payment method, your subscription will automatically cancel on your next renewal date.
> * If you are currently on an active paid trial, you will not be able to remove your payment method.
> * To remove a payment method, you must have a balance of zero, and no billable metered usage in the current month, or the previous month if has yet to be paid.


### Troubleshooting payment method issues

If you encounter issues when adding or updating a payment method, you can try the following:

1. Retry adding your payment method.
1. Try adding a new payment method.
1. Contact GitHub Support or your customer representative for additional assistance.

## Adding information to your receipts

You can add contact or tax information to your personal account's or organization's receipts, such as your full business name, VAT/GST identification number, or address of record. This information is included on every receipt, regardless of the paid product purchased.

For security reasons, do not include confidential financial information, such as credit card numbers.

### Personal account receipts

1. In the upper-right corner of any page on GitHub, click your profile picture, then click **{% octicon "gear" aria-hidden="true" aria-label="gear" %} Settings**.

1. In the "Access" section of the sidebar, click **{% octicon "credit-card" aria-hidden="true" aria-label="credit-card" %} Billing & Licensing**.
1. From the list of "Billing & licensing" pages, click **Payment information**.
1. To the right of "Additional information", click **Add information** and add your contact or tax information.

### Organization receipts

1. In the upper-right corner of any page on GitHub, click your profile picture.
1. Click **Your organizations**, then next to the organization, click **Settings**.
1. In the organization sidebar, click **{% octicon "credit-card" aria-hidden="true" aria-label="credit-card" %} Billing & Licensing**.
1. From the list of "Billing & licensing" pages, click **Payment information**.
1. To the right of "Additional information", click **Add information** and add your contact or tax information.

## Viewing payment history

You can view your payment history, including the date, amount, and payment method. You can also download past payments.

1. Display the **{% octicon "credit-card" aria-hidden="true" aria-label="credit-card" %} Billing & Licensing** pages.
1. Click **Payment history** to show details of payments.
1. To view the receipt for a payment, click {% octicon "eye" aria-label="View receipt" %}.
1. To download a receipt or invoice, click {% octicon "download" aria-label="Download" %} under "Receipt" or "Invoice".

If an issued receipt or invoice has an incorrect or missing recipient name, company name, or address, contact [GitHub Support](https://support.github.com) for review and possible correction. This applies even when your saved billing information is correct.

Follow Support's instructions to obtain any corrected copy. If a regenerated receipt or invoice is available in **Payment history**, download it using the steps above.

## Managing billing contacts

Organizations and enterprises can add contacts to receive emails with billing notifications for payments, budget threshold alerts, and included usage alerts. One contact is the primary billing contact.

For enterprise accounts, invoice emails are sent to enterprise owners, billing managers, and all billing contacts, including both primary and additional contacts. Designating a primary billing contact does not make that contact the sole recipient of invoice emails.

Organization owners and billing managers can manage their organization's billing contacts. Enterprise owners and billing managers can manage their enterprise's billing contacts. Billing for enterprise-owned organizations is managed at the enterprise level.

Verify your billing contacts to confirm that you control their email addresses. You can use a shared mailbox, such as your finance team's email address. The person completing verification must have access to the mailbox. They must also be signed in to GitHub as a member or billing manager of the organization or enterprise.

New or changed addresses keep the capitalization you type. Surrounding whitespace is removed, and addresses are compared without regard to capitalization. Dots and `+` tags are significant, so type the exact address you want to use.

### Organization billing contacts

1. Display the **{% octicon "credit-card" aria-hidden="true" aria-label="credit-card" %} Billing & Licensing** page for the organization.
1. Click **Additional billing details**.
1. In the "Email recipients" table, click **Add**.
1. Type an email address, then click **Add**.
1. If the address is not automatically verified, complete [billing contact verification](#verifying-a-billing-contact).

### Enterprise billing contacts

1. Display the **{% octicon "credit-card" aria-hidden="true" aria-label="credit-card" %} Billing and Licensing** page for the enterprise.
1. Click **Billing contacts**.
1. In the "Email contacts" section, click **Add**.
1. Type an email address, then click **Add**.
1. If the address is not automatically verified, complete verification using the instructions below.

### Verifying a billing contact

When you add a billing contact, the address is automatically verified if it matches a verified email on an organization owner's account or, for enterprise billing contacts, an enterprise owner's account. No verification email is sent in this case.

Otherwise, GitHub sends a verification email to the address. The contact is labeled "Unverified" until verification is complete. Follow the steps below to verify it.

1. Open the verification email in the billing contact's mailbox.
1. Follow the link in the email. Sign in as a member or billing manager of the organization or enterprise.
1. Check that the confirmation page shows the expected organization or enterprise and email address.
1. Click **Verify billing email**. Opening the link alone does not verify the address.

Verification applies to the address for that organization or enterprise only. Verifying an address for one account does not verify it for other organizations or enterprises. A verified contact does not lose verification solely because an email bounces.

If any primary or additional billing contact is unverified, the billing page displays a reminder. This reminder does not prevent you from using the billing page.

### Changing the primary billing contact

You must verify an address before making it the primary billing contact. You cannot edit the primary address directly. To replace it, add and verify the new address first.

1. Open the billing contacts page for your organization or enterprise.
1. If the new address is not listed, add it as a billing contact. If the address is not verified, complete verification.
1. Next to the verified contact, select {% octicon "kebab-horizontal" aria-label="Show options" %}, then click **Mark as primary**.

For organizations, use billing contacts rather than the organization's profile settings or REST API to change the primary billing email address.

### Removing a billing contact

You cannot remove the current primary billing contact. First mark another verified contact as primary. You can remove additional contacts whether or not they are verified.

1. Open the billing contacts page for your organization or enterprise.
1. Next to the contact, select {% octicon "kebab-horizontal" aria-label="Show options" %}, then click **Remove**.
1. Confirm that you want to remove the contact.

### Billing email delivery while verification is pending

Verification status does not block delivery to billing contacts. Primary and additional billing contacts continue to receive billing emails even if they are labeled "Unverified".

However, you must verify an address before selecting it as a new primary billing contact.

### Troubleshooting billing email verification

If a contact is still labeled "Unverified", check the mailbox's spam or junk folder.

To request another email, open the contact's options menu and click **Resend verification**. This option is also available for an unverified primary contact. Wait at least five minutes between requests for the same address.

Verification links expire after 24 hours. If a link is invalid or expired, request another email and follow the new link. Resending a verification email invalidates earlier links for that contact.

If you cannot verify the address, check that you are signed in as a member or billing manager of the correct organization or enterprise. Access to the mailbox alone is not enough.

If an additional contact's address is incorrect, remove the contact and add the correct address instead. To correct a primary address, add and verify the new address. Then mark it as primary before removing the old contact.

If you did not expect a verification email, ignore it. Do not click **Verify billing email**.
