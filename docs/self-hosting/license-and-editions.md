---
sidebar_position: 16
slug: /editions
---

# License & Editions
Docmost is available in four editions for self-hosted and on-premises deployments: **Open Source**, **Starter**, **Business**, and **Enterprise**.

Starter, Business, and Enterprise are commercially licensed editions that build on the Open Source edition with additional capabilities. Starter is for small teams of up to 5 members.

## Editions

### Open Source

The Open Source edition is free and includes Docmost’s core documentation and collaboration features. It is licensed under AGPL-3.0.

### Starter

The Starter edition includes everything in Business, for teams of up to 5 members. See [pricing](https://docmost.com/pricing). You can buy a Starter license in the [customer portal](https://customers.docmost.com).

### Business

The Business edition includes everything in Open Source, plus additional features designed for businesses that need more advanced functionality and controls.

### Enterprise

The Enterprise edition includes everything in Business, along with advanced security, compliance, and governance features for larger organizations—such as audit logs, SIEM integration, and page verification.

A valid license key is required to activate Starter, Business or Enterprise features.

## Feature Comparison

For pricing and feature comparison, visit https://docmost.com/pricing#compare.

You can generate a free trial license key at [https://customers.docmost.com](https://customers.docmost.com).

## Activating a License

To activate a license or switch to another edition:

1. Go to **Settings** > **License & Edition**.
2. Click the **Add license** button.
3. Paste your license key into the **License key** field and click **Save**, or click **Upload license file** and select your license file (`.license` or `.txt`).

Once activated, the page displays your license details including the edition, licensee name, seat count, issue and expiry dates, license ID, and status.

:::tip
To obtain an enterprise license key, contact [sales@docmost.com](mailto:sales@docmost.com).
:::

## Managing Your License

After activating a license, the License & Edition page shows:

- **Workspace ID** — Your unique workspace identifier.
- **Member count** — The current number of members in your workspace.
- **Edition** — The active edition (Open Source / Starter / Business / Enterprise).
- **Licensed to** — The name associated with the license.
- **Seat count** — The total licensed seats and how many are currently used.
- **Issued at** — The date the license was issued.
- **Expires at** — The license expiry date.
- **License ID** — The unique license identifier.
- **Status** — The current license status (e.g., Valid).

You can **Update license** to replace the current key with a new one, or **Remove license** to revert to the open source edition.

## Starter Member Limit

A Starter license allows up to 5 active members. Pending invitations don't take a seat until the person joins, and deactivated members don't count.

When all 5 seats are taken:

- You can't send new invitations, re-send an expired invitation or copy its link, or reactivate a member.
- Nobody else can join, whether by invitation or through single sign-on.

If more people try to join than there are free seats, whoever joins first gets them.

To free a seat, deactivate a member. To add more people, buy a Business license.

If more members are active than your Starter license allows, paid features become read-only until you deactivate members or activate a Business license. Admins see a warning at the top of the app, and the **License & Edition** page marks the seat count as over the limit.

Starter license keys require Docmost v0.98.1 or later.

## License Keys and Renewal

License keys are validated offline and do not require an internet connection. When your license is up for renewal, you will receive a new license key. To apply it:

1. Go to **Settings** > **License & Edition**.
2. Click **Update license**.
3. Paste the new license key and click **Save**, or click **Upload license file** and select the new license file.

The new key replaces the previous one and the updated license details are displayed immediately.

## License Expiry

When a license expires, paid features keep working for a grace period. After that:

- Paid features become read-only.
- All user accounts and content remain intact.
- The workspace reverts to the open source edition.
- You can continue using Docmost with the open source feature set.

To restore paid features, renew your license and apply the new key via **Update license**.

### Expiry reminders

Workspace owners and admins see a reminder at the top of Docmost before the license expires. Members don't see it.

- Paid licenses: 45, 30 and 7 days before expiry.
- Trials: 14, 7 and 3 days before the trial ends.

You can dismiss the earlier reminders, but each one comes back at the next date. The last one can't be dismissed.

Paid features keep working for a grace period after expiry: 30 days for paid licenses, 10 days for trials. During this time the reminder shows the date paid features become read-only.

The reminder stays until you apply a new license key with **Update license**, or remove the expired key with **Remove license** to continue on the open source edition.
