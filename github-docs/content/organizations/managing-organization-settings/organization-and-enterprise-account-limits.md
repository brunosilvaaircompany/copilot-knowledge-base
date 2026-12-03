# Organization and enterprise account limits

To help keep GitHub reliable and available, safeguard limits apply to the number of users and teams an organization can contain. They also apply to the number of users and organizations an enterprise account can contain.

## About safeguard limits

Each resource (users, teams, and organizations on GitHub) has a soft limit and a hard limit.

* **Soft limit**: When an account reaches this limit, GitHub displays an in-product warning, sends an email notification, and records an event in the audit log. No changes are blocked.
* **Hard limit**: When an account reaches this limit, changes that would exceed the limit are blocked. GitHub also displays an in-product warning, sends an email notification, and records an event in the audit log.

Reaching a hard limit does not remove or disable existing resources.

The hard limit also blocks bulk operations. For example, you cannot transfer an organization into an enterprise account if the transfer would exceed a hard limit.

## Current limits

The following safeguard limits apply.

| Resource being counted | Account containing the resource | Soft limit | Hard limit |
| --- | --- | --- | --- |
| Users | Organization | 25,000 | 50,000 |
| Teams | Organization | 25,000 | 50,000 |
| Organizations | Enterprise account (GitHub Enterprise Cloud only) | 500 | 1,000 |
| Users | Enterprise account (GitHub Enterprise Cloud only) | 50,000 | 100,000 |

The teams limit includes organization teams and enterprise teams assigned to the organization.
