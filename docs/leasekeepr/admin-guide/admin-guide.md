# Admin Guide

This guide covers workspace configuration, user management, billing, and data management for Landlords (account owners) in leasekeepr.

---

## Workspace Setup

### Account Settings
1. Go to **Settings → Account**.
2. Configure:
   - Business/display name
   - Logo (shown in tenant-facing emails and portals)
   - Primary contact email
   - Time zone (used for due date calculations and notifications)
   - Default currency

### Notification Settings
1. Go to **Settings → Notifications**.
2. Configure system-wide defaults for:
   - Rent due reminders (days before due)
   - Overdue payment escalation schedule
   - Lease expiration alerts (days before expiry)
   - Maintenance request updates

---

## User Management

### Invite a Team Member
1. Go to **Settings → Team → Invite Member**.
2. Enter the invitee's email address and select their role:
   - **Property Manager**
3. Optionally restrict access to specific properties.
4. Click **Send Invite**.
5. The invitee receives an email with a link valid for 7 days (TODO: confirm expiry).

### Manage Team Members
- **Settings → Team** lists all active members with their roles and assigned properties.
- Click any member to:
  - Edit their property assignments
  - Resend their invitation
  - Deactivate their account

### Deactivate a User
1. Go to **Settings → Team → [Member Name]**.
2. Click **Deactivate Account**.
3. The user loses access immediately. Their data and activity history are retained.

> A deactivated user can be reactivated by the Landlord at any time.

### Roles and Permissions
See the [Roles documentation](../roles.md) for the full permissions matrix.

---

## Authentication

### Password Requirements
- Minimum 8 characters
- Must include at least one uppercase letter, one number, and one special character

### Two-Factor Authentication (2FA)
1. Go to **Settings → Security → Two-Factor Authentication**.
2. Enable 2FA for your account.
3. Scan the QR code with an authenticator app (e.g., Google Authenticator, Authy).
4. Enter the verification code to confirm.

> TODO: Confirm whether 2FA can be enforced for all team members at the workspace level.

### Single Sign-On (SSO)
> TODO: Confirm SSO / SAML support availability.

---

## Billing & Subscription

### View Your Plan
1. Go to **Settings → Billing**.
2. View your current plan, included features, and usage limits (TODO: confirm plan tiers and limits).

### Upgrade or Downgrade
1. Go to **Settings → Billing → Change Plan**.
2. Review available plans and select the desired tier.
3. Confirm the change — upgrades take effect immediately; downgrades take effect at the next billing cycle.

### Payment Method
1. Go to **Settings → Billing → Payment Method**.
2. Add or update a credit/debit card or bank account.

### Invoices
- Past invoices are available at **Settings → Billing → Invoice History**.
- Click any invoice to download a PDF receipt.

### Cancel Subscription
1. Go to **Settings → Billing → Cancel Subscription**.
2. Follow the cancellation prompts.
3. Your account and data remain accessible until the end of the current billing period.

> After cancellation, data export is strongly recommended. See [Data Export](#data-export) below.

---

## Data Management

### Data Export
Export your data at any time for backup or migration purposes.

1. Go to **Settings → Data → Export**.
2. Select the data types to export:
   - Properties and units
   - Tenants and lease documents
   - Rent payment history
   - Expenses
   - Maintenance requests
3. Choose format: **CSV** (tabular data) or **ZIP** (includes attachments and documents).
4. Click **Request Export** — you will receive a download link by email when ready.

### Data Retention
- Active account data is retained indefinitely.
- Upon account deletion, data is retained for 30 days before permanent deletion (TODO: confirm retention policy).
- Exported copies are the account owner's responsibility.

### Delete Account
1. Go to **Settings → Account → Delete Account**.
2. Review the deletion warning — this action is irreversible after the retention period.
3. Type your email address to confirm.
4. Click **Delete Account**.

> ⚠️ Export all data before deleting your account.

---

## Audit & Activity Logs

### View Activity Log
1. Go to **Settings → Activity Log**.
2. Filter by: user, action type, date range, or property.
3. Logged events include: logins, lease changes, payment records, user invites, and settings changes.

### Export Audit Log
- Click **Export** from the Activity Log view to download a CSV.

---

## Integrations

> See the [Developer & Integration Docs](../developer-guide/api-overview.md) for full details on API access and third-party integrations.

### Manage Connected Apps
1. Go to **Settings → Integrations**.
2. View and manage all connected third-party applications.
3. Revoke access to any integration by clicking **Disconnect**.

### API Keys
1. Go to **Settings → Integrations → API Keys**.
2. Click **Generate New Key** — give it a descriptive name (e.g., "Zapier Integration").
3. Copy the key immediately — it will not be shown again.
4. Revoke compromised or unused keys promptly.
