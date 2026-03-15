# Landlord Guide

This guide covers all core workflows available to Landlords in leasekeepr.

---

## Managing Properties

### Add a Property
1. Click **Properties** in the left navigation.
2. Click **+ Add Property**.
3. Fill in: address, property type, year built, number of units, and description.
4. Upload photos and documents (e.g., floor plans, inspection reports).
5. Click **Save**.

### Edit a Property
1. Open the property from the **Properties** list.
2. Click **Edit** in the top-right corner.
3. Update any fields and click **Save Changes**.

### Archive / Remove a Property
1. Open the property.
2. Click **Settings → Archive Property**.
3. Archived properties are hidden from the active portfolio but retained for records.
> ⚠️ Properties with active leases cannot be archived.

### Manage Units
1. Open a property and go to the **Units** tab.
2. Click **+ Add Unit** to create a new rentable unit.
3. Enter unit number/name, bedrooms, bathrooms, square footage, and monthly rent.
4. Each unit shows its current occupancy status.

---

## Managing Tenants

### Invite a Tenant
1. Open a unit and click **Add Tenant** or start from **Leases → New Lease**.
2. Enter the tenant's name and email address.
3. The tenant receives an invitation email to create their account.

### View Tenant Profile
1. Go to **Tenants** in the navigation.
2. Select the tenant to view their profile, contact info, linked lease, and payment history.

### Remove a Tenant
- Tenants are automatically deactivated when their lease ends or is terminated.
- To remove access early, go to **Tenants → [Tenant Name] → Settings → Deactivate**.

---

## Managing Leases

### Create a Lease
1. Go to **Leases → + New Lease**.
2. Select the property and unit.
3. Add tenant(s) — existing profiles or new invitations.
4. Set: start date, end date (or month-to-month), monthly rent, security deposit, late fee policy.
5. Attach a lease document or use a template (TODO: confirm template availability).
6. Click **Save as Draft** or **Send for Signature**.

### Send a Lease for E-Signature
1. Open a draft lease.
2. Click **Send for Signature**.
3. All parties (landlord + tenant(s)) receive an email with a signing link.
4. Track signing status in the lease detail view.

### Renew a Lease
1. Open an active lease approaching expiration.
2. Click **Renew Lease**.
3. Set new end date and updated rent amount (if applicable).
4. Send the renewal for signature.

### Terminate a Lease Early
1. Open the active lease.
2. Click **Terminate Lease**.
3. Enter the termination date and reason.
4. Confirm — the lease moves to `Terminated` status and the unit becomes vacant.

### View Lease History
- All past leases for a unit are accessible under **Unit → Lease History**.

---

## Managing Rent

### View Rent Dashboard
- Go to **Rent** to see all upcoming, due, and overdue payments across your portfolio.

### Record a Manual Payment
1. Open the relevant lease or go to **Rent → [Tenant Name]**.
2. Click **Record Payment**.
3. Enter amount, payment date, payment method, and any notes.
4. A receipt is automatically generated.

### Set Up Automated Reminders
1. Go to **Settings → Rent Settings**.
2. Enable reminders and configure: days before due date, and reminder frequency for overdue payments.

### Apply a Late Fee
1. Navigate to an overdue payment.
2. Click **Apply Late Fee**.
3. Enter the fee amount (pre-populated from lease terms if configured).
4. Confirm.

### View Payment History
- Per-tenant: **Tenants → [Tenant] → Payment History**
- Per property: **Properties → [Property] → Rent History**
- Full portfolio: **Rent → Payment History**

---

## Managing Maintenance

### Create a Maintenance Request
1. Go to **Maintenance → + New Request**.
2. Select the property and unit.
3. Enter category, priority (Low / Medium / High / Emergency), description, and attach photos.
4. Assign to a contact or leave unassigned.
5. Click **Submit**.

### View and Update Requests
1. Open **Maintenance** to see all requests filtered by status, property, or priority.
2. Click a request to view details, add notes, update status, or upload photos.
3. Change status: **Open → In Progress → Resolved → Closed**.

### Assign to a Vendor
1. Open a maintenance request.
2. Click **Assign Vendor**.
3. Select from saved contacts or enter new vendor details.
4. Optionally add estimated cost and scheduled date.

---

## Managing Expenses

### Add an Expense
1. Go to **Expenses → + Add Expense**.
2. Select the property and category (repairs, insurance, taxes, utilities, etc.).
3. Enter: amount, date, description, and vendor.
4. Attach a receipt (optional).
5. Click **Save**.

### Link Expense to a Maintenance Request
1. Open a maintenance request.
2. Click **Add Expense** in the request detail view.
3. Fill in the cost details — the expense is automatically linked.

### View Expense Reports
- **Expenses → Reports** to filter by property, date range, or category.
- Export as CSV for use in accounting software.

---

## Portfolio Dashboard

The **Dashboard** gives you a real-time overview:
- **Occupancy rate** — occupied vs. total units
- **Rent collected this month** — paid vs. expected
- **Overdue payments** — count and total amount
- **Open maintenance requests** — by priority
- **Upcoming lease expirations** — next 30/60/90 days
- **Recent activity** — latest events across all properties
