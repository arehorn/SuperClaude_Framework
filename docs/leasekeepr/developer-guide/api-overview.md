# Developer & Integration Docs

## Overview

leasekeepr provides a **REST API** that allows developers to integrate leasekeepr data with third-party tools, build custom workflows, and automate property management tasks.

---

## Authentication

### API Keys

All API requests must include a valid API key in the request header.

**Generate an API Key:**
1. Log in as a Landlord.
2. Go to **Settings → Integrations → API Keys**.
3. Click **Generate New Key**, give it a name, and copy it immediately.

**Usage:**
```http
GET /api/v1/properties
Authorization: Bearer YOUR_API_KEY
```

> API keys are tied to the account that generated them and inherit the Landlord's permissions.

### Rate Limiting

| Plan | Requests per minute |
|---|---|
| TODO: Starter | TODO |
| TODO: Pro | TODO |

When the limit is exceeded, the API returns `429 Too Many Requests`. Implement exponential backoff when handling this response.

---

## Base URL & Versioning

```
https://api.leasekeepr.com/v1
```

- The current API version is **v1**.
- Breaking changes will be introduced under a new version prefix (e.g., `/v2`).
- Deprecated endpoints will be announced with at least 60 days notice (TODO: confirm deprecation policy).

---

## Response Format

All responses are returned as **JSON**.

### Success Response
```json
{
  "data": { ... },
  "meta": {
    "page": 1,
    "per_page": 20,
    "total": 45
  }
}
```

### Error Response
```json
{
  "error": {
    "code": "NOT_FOUND",
    "message": "Property not found.",
    "status": 404
  }
}
```

### HTTP Status Codes

| Code | Meaning |
|---|---|
| `200` | Success |
| `201` | Created |
| `204` | No content (successful delete) |
| `400` | Bad request — invalid input |
| `401` | Unauthorized — missing or invalid API key |
| `403` | Forbidden — insufficient permissions |
| `404` | Not found |
| `422` | Unprocessable entity — validation error |
| `429` | Rate limit exceeded |
| `500` | Internal server error |

---

## Endpoint Reference

### Properties

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/properties` | List all properties |
| `POST` | `/properties` | Create a property |
| `GET` | `/properties/:id` | Get a property |
| `PATCH` | `/properties/:id` | Update a property |
| `DELETE` | `/properties/:id` | Archive a property |
| `GET` | `/properties/:id/units` | List units for a property |

**Example — List Properties:**
```http
GET /api/v1/properties?page=1&per_page=10
Authorization: Bearer YOUR_API_KEY
```

```json
{
  "data": [
    {
      "id": "prop_abc123",
      "address": "123 Main St, Springfield, IL 62701",
      "type": "multi_unit",
      "unit_count": 4,
      "created_at": "2024-01-15T10:00:00Z"
    }
  ],
  "meta": { "page": 1, "per_page": 10, "total": 3 }
}
```

---

### Units

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/units/:id` | Get a unit |
| `POST` | `/properties/:id/units` | Create a unit |
| `PATCH` | `/units/:id` | Update a unit |
| `GET` | `/units/:id/leases` | List leases for a unit |

---

### Tenants

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/tenants` | List all tenants |
| `POST` | `/tenants` | Create / invite a tenant |
| `GET` | `/tenants/:id` | Get a tenant |
| `PATCH` | `/tenants/:id` | Update a tenant |

---

### Leases

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/leases` | List all leases |
| `POST` | `/leases` | Create a lease |
| `GET` | `/leases/:id` | Get a lease |
| `PATCH` | `/leases/:id` | Update a lease |
| `POST` | `/leases/:id/terminate` | Terminate a lease |
| `POST` | `/leases/:id/renew` | Renew a lease |

---

### Rent Payments

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/payments` | List all payments |
| `POST` | `/payments` | Record a payment |
| `GET` | `/payments/:id` | Get a payment |
| `GET` | `/leases/:id/payments` | List payments for a lease |

---

### Maintenance Requests

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/maintenance` | List all requests |
| `POST` | `/maintenance` | Create a request |
| `GET` | `/maintenance/:id` | Get a request |
| `PATCH` | `/maintenance/:id` | Update a request (status, notes) |

---

### Expenses

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/expenses` | List all expenses |
| `POST` | `/expenses` | Create an expense |
| `GET` | `/expenses/:id` | Get an expense |
| `PATCH` | `/expenses/:id` | Update an expense |
| `DELETE` | `/expenses/:id` | Delete an expense |

---

## Webhooks

Webhooks allow leasekeepr to push real-time event notifications to your application.

### Setting Up a Webhook
1. Go to **Settings → Integrations → Webhooks**.
2. Click **+ Add Webhook**.
3. Enter your endpoint URL (must be HTTPS).
4. Select the events you want to subscribe to.
5. Click **Save**.

### Webhook Payload
```json
{
  "event": "rent_payment.received",
  "timestamp": "2024-06-01T08:30:00Z",
  "data": {
    "payment_id": "pay_xyz789",
    "lease_id": "lease_abc456",
    "tenant_id": "ten_def123",
    "amount": 1500.00,
    "currency": "USD",
    "paid_at": "2024-06-01T08:30:00Z"
  }
}
```

### Webhook Events

| Event | Trigger |
|---|---|
| `lease.created` | A new lease is created |
| `lease.activated` | All parties have signed |
| `lease.expiring` | Lease within 30 days of expiry |
| `lease.expired` | Lease end date reached |
| `lease.terminated` | Lease terminated early |
| `rent_payment.due` | Payment due date reached |
| `rent_payment.received` | Payment successfully recorded |
| `rent_payment.overdue` | Payment not received after grace period |
| `maintenance.created` | New maintenance request submitted |
| `maintenance.updated` | Request status changed |
| `maintenance.resolved` | Request marked resolved |
| `tenant.invited` | Tenant invitation sent |
| `tenant.activated` | Tenant completed onboarding |

### Webhook Security
- All webhook payloads include an `X-Leasekeepr-Signature` header.
- Validate the signature using your webhook secret to confirm authenticity.

**Signature Validation (Python example):**
```python
import hmac
import hashlib

def verify_signature(payload_body: str, secret: str, signature_header: str) -> bool:
    expected = hmac.new(
        secret.encode(), payload_body.encode(), hashlib.sha256
    ).hexdigest()
    return hmac.compare_digest(f"sha256={expected}", signature_header)
```

### Retry Policy
- Failed webhooks (non-2xx responses or timeouts) are retried up to 5 times.
- Retry schedule: 1 min, 5 min, 30 min, 2 hours, 12 hours.
- After all retries fail, the event is logged in **Settings → Webhooks → Failed Deliveries**.

---

## Pagination

All list endpoints support cursor or offset pagination:

```
GET /api/v1/payments?page=2&per_page=25
```

| Parameter | Default | Max |
|---|---|---|
| `page` | 1 | — |
| `per_page` | 20 | 100 |

---

## Filtering & Sorting

```
GET /api/v1/payments?status=overdue&property_id=prop_abc123&sort=due_date&order=asc
```

Common filter parameters vary by resource — see individual endpoint docs (TODO: expand per-resource filter reference).

---

## Integration Guides

### Zapier
- leasekeepr offers a Zapier integration for no-code automation.
- Use triggers (e.g., new rent payment) and actions (e.g., create a Google Sheets row).
- TODO: Link to Zapier app listing.

### Accounting Software (QuickBooks, Xero)
- Export expenses as CSV from **Expenses → Reports → Export**.
- TODO: Confirm native accounting integrations.

### E-Signature (DocuSign / HelloSign)
- TODO: Confirm e-signature provider and integration details.

### Payment Processing
- TODO: Confirm supported payment processors (Stripe, Plaid, etc.) and integration details.

---

## SDKs

> TODO: Official SDKs are planned. Until available, use the REST API directly.

---

## Changelog & Versioning

See [Release Notes](../reference/release-notes.md) for API changes.
