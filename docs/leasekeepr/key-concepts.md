# Key Concepts & Domain Model

Understanding leasekeepr's core entities and how they relate to each other.

---

## Domain Model

```
Landlord / Property Manager (Account Owner)
 └── Portfolio
      └── Property (e.g., "123 Main St")
           ├── Unit (e.g., "Unit 2B") ← optional for single-family
           │    ├── Lease
           │    │    └── Tenant(s)
           │    ├── Rent Payments
           │    └── Maintenance Requests
           └── Expenses
```

---

## Core Entities

### Property
A physical rental property owned or managed through leasekeepr.
- Can be a **single-family home**, **multi-unit building**, or **commercial space** (TODO: confirm commercial support).
- May contain one or more **Units**.
- Has an associated address, property type, and media (photos, documents).

### Unit
An individual rentable space within a property.
- A single-family home is treated as a single unit.
- Each unit can have one **active lease** at a time.
- Tracks occupancy status: `Vacant`, `Occupied`, `Notice Given`.

### Tenant
A person renting a unit under an active or past lease.
- Has a profile with contact info, identification, and lease history.
- Can log into leasekeepr to pay rent and submit maintenance requests.
- Multiple tenants can be linked to a single lease (co-tenants).

### Lease
A formal rental agreement between a landlord and one or more tenants.
- Has a start date, end date (or month-to-month designation), rent amount, and deposit terms.
- Goes through states: `Draft` → `Pending Signature` → `Active` → `Expired` / `Terminated`.
- Stores the signed document and any addenda.

### Rent Payment
A payment made by a tenant for a billing period.
- Linked to a lease and a unit.
- States: `Due` → `Paid` / `Partial` / `Late` / `Overdue`.
- Supports late fees, partial payments, and receipts.

### Maintenance Request
A service request submitted by a tenant or created by a landlord/manager.
- Has a category (plumbing, electrical, HVAC, etc.), priority, description, and optional photos.
- States: `Open` → `In Progress` → `Resolved` / `Closed`.
- Can be assigned to a vendor or internal contact.

### Expense
A cost incurred in relation to a property.
- Categories include: repairs, insurance, taxes, utilities, management fees, capital improvements, etc.
- Used for financial reporting and tax preparation.
- Can be linked to a maintenance request (repair cost) or a property (recurring cost).

---

## Key Relationships

| Relationship | Description |
|---|---|
| Property → Units | One property has one or many units |
| Unit → Lease | One unit has one active lease at a time |
| Lease → Tenant(s) | One lease has one or more tenants |
| Lease → Rent Payments | One lease generates many rent payment records |
| Property / Unit → Maintenance Request | Requests are tied to a property or specific unit |
| Property → Expenses | Expenses are tracked per property |

---

## Statuses & Lifecycle

### Lease Lifecycle
```
Draft → Pending Signature → Active → Expired
                                    └──── Terminated (early)
                                    └──── Renewed (creates new lease)
```

### Maintenance Request Lifecycle
```
Open → In Progress → Resolved → Closed
     └──── On Hold
```

### Rent Payment Lifecycle
```
Scheduled → Due → Paid
              └──── Partial → Paid
              └──── Late (past due date)
              └──── Overdue (significantly past due)
```
