# Audience & Roles

leasekeepr supports three distinct user roles, each with a tailored experience and permission set.

---

## Roles Overview

| Role | Who They Are | Primary Use Cases |
|---|---|---|
| **Landlord** | Property owner; typically the account creator | Full access to all properties, leases, rent, expenses, and settings |
| **Property Manager** | Hired agent or employee managing properties on behalf of a landlord | Manage day-to-day operations; access may be scoped to assigned properties |
| **Tenant** | Person renting a unit under an active lease | Pay rent, view lease, submit maintenance requests |

---

## Permissions Matrix

| Feature | Landlord | Property Manager | Tenant |
|---|---|---|---|
| Add / edit properties | ✅ | ✅ (assigned only) | ❌ |
| View property details | ✅ | ✅ (assigned only) | ✅ (own unit) |
| Add / edit units | ✅ | ✅ (assigned only) | ❌ |
| Create / edit leases | ✅ | ✅ | ❌ |
| Sign lease | ✅ | ✅ | ✅ |
| View own lease | ✅ | ✅ | ✅ |
| Collect / record rent | ✅ | ✅ | ❌ |
| Pay rent | ❌ | ❌ | ✅ |
| View rent history | ✅ | ✅ | ✅ (own) |
| Create maintenance request | ✅ | ✅ | ✅ |
| Assign / resolve maintenance | ✅ | ✅ | ❌ |
| View maintenance requests | ✅ | ✅ | ✅ (own) |
| Add / edit expenses | ✅ | ✅ | ❌ |
| View expense reports | ✅ | ✅ | ❌ |
| Manage users & invites | ✅ | ❌ | ❌ |
| Billing & subscription | ✅ | ❌ | ❌ |
| API access / settings | ✅ | ✅ (if granted) | ❌ |

> **Note:** Property Manager permissions may be further restricted by the Landlord on a per-property basis. TODO: Confirm whether per-property scoping is supported.

---

## Role Details

### Landlord

The Landlord is the **account owner**. They:
- Create and own the leasekeepr workspace.
- Have full access to all properties, financial data, settings, and users.
- Can invite Property Managers and define their access scope.
- Are responsible for billing and subscription management.

**Typical journey:** Create account → Add properties → Invite manager or add tenants → Manage portfolio.

---

### Property Manager

The Property Manager handles **day-to-day operations** on behalf of the landlord. They:
- Are invited by the Landlord via email.
- Can be assigned to one or all properties.
- Handle tenant communications, lease execution, rent follow-up, and maintenance coordination.
- Cannot manage billing, account settings, or user permissions.

**Typical journey:** Accept invite → View assigned properties → Manage leases, rent, and maintenance.

---

### Tenant

The Tenant is the **renter**. They:
- Are invited by the Landlord or Property Manager when a lease is created.
- Have a limited, focused view of only their own unit and lease.
- Can pay rent online, view their payment history, and submit maintenance requests.
- Receive notifications for lease events, rent due dates, and maintenance updates.

**Typical journey:** Accept invite → Complete profile → Sign lease → Pay rent monthly → Submit maintenance as needed.
