# Data Model: OpenStack Billing Application

This document defines the key data entities for the centralized billing application. The model is designed to be stored in a PostgreSQL database and accessed via ActiveRecord in the Ruby on Rails application.

## Entity Relationship Diagram (ERD) - Conceptual

```
+-------------+      +-------------+      +----------------+
|    Users    |      |   Tenants   |      | BillingReports |
|-------------|      |-------------|      |----------------|
| PK: id      |      | PK: id      |      | PK: id         |
|- email      |----<| FK: managed_by|      | FK: tenant_id  |
| - name      |      |- name       |----->| - period_start |
| - role      |      |- openstack_id|      |- period_end   |
+-------------+      +-------------+      |- total_cost   |
                                          |- status         |
                                          +----------------+
                                                 |
                                                 |
         +----------------+                        |
         |  UsageMetrics  |<>----------------------+
         |----------------|
         | PK: id         |
         | FK: report_id  |
         | - metric_name  |
         | - value        |
         | - timestamp    |
         +----------------+
```

## Entity Definitions

### 1. User

Represents an administrative user of the billing application itself (e.g., a billing administrator). This is distinct from an OpenStack user.

- **`id`** (Primary Key, UUID): Unique identifier for the user.
- **`email`** (String, Unique, Not Null): The user's login email address.
- **`encrypted_password`** (String, Not Null): Stored password hash (managed by Devise).
- **`name`** (String): The user's full name.
- **`role`** (String, Not Null, Default: 'viewer'): Role within the billing app. Examples: 'admin', 'viewer'. This will be used by Pundit/OPA for authorization.

**Relationships**:
- A `User` might be associated with managing certain `Tenants` in a future version, but for now, roles are global.

### 2. Tenant

Represents a customer, corresponding to an OpenStack tenant/project that is being billed.

- **`id`** (Primary Key, UUID): Unique identifier for the tenant in our system.
- **`name`** (String, Not Null): A human-readable name for the tenant/customer.
- **`openstack_id`** (String, Unique, Not Null): The UUID of the tenant from OpenStack Keystone. This is the source of truth for identification.
- **`enabled`** (Boolean, Not Null, Default: `true`): A flag to enable or disable billing for this tenant.

**Relationships**:
- Has many `BillingReports`.

### 3. BillingReport

Represents a bill for a single tenant over a specific billing period.

- **`id`** (Primary Key, UUID): Unique identifier for the report.
- **`tenant_id`** (Foreign Key, UUID, Not Null): The tenant this report belongs to.
- **`period_start`** (DateTime, Not Null): The beginning of the billing period.
- **`period_end`** (DateTime, Not Null): The end of the billing period.
- **`total_cost`** (Decimal, Precision: 10, Scale: 4, Not Null): The final calculated cost for the period.
- **`status`** (String, Not Null, Default: 'draft'): The status of the report. Examples: 'draft', 'finalized', 'paid'.
- **`raw_metrics`** (JSONB): A field to store the unprocessed, raw metrics payload from OpenStack for auditing and recalculation purposes.

**Relationships**:
- Belongs to one `Tenant`.
- Has many `UsageMetrics`.

### 4. UsageMetric

A specific, line-item-like piece of usage data that contributes to a billing report. This represents a processed metric, not the raw data.

- **`id`** (Primary Key, UUID): Unique identifier for the usage metric line item.
- **`billing_report_id`** (Foreign Key, UUID, Not Null): The report this metric belongs to.
- **`metric_name`** (String, Not Null): The name of the billable metric (e.g., `vCPU_hours`, `RAM_MB_hours`, `storage_GB_hours`, `floating_ip_hours`).
- **`quantity_used`** (Decimal, Precision: 12, Scale: 4, Not Null): The amount of the resource consumed.
- **`cost_per_unit`** (Decimal, Precision: 10, Scale: 6, Not Null): The price for one unit of this metric at the time of calculation.
- **`total_cost`** (Decimal, Precision: 12, Scale: 4, Not Null): The calculated cost for this specific metric (`quantity_used` * `cost_per_unit`).

**Relationships**:
- Belongs to one `BillingReport`.

## State Transitions

### BillingReport Status

The `status` field on a `BillingReport` will follow a simple state machine:

1.  **`draft`**: The initial state. The report has been generated, but is not yet finalized. Usage metrics can still be added or adjusted.
2.  **`finalized`**: The report is complete and has been approved. It is now read-only and cannot be modified. It is ready to be sent to the customer.
3.  **`paid`**: The customer has paid the amount specified in the report.
4.  **`void`**: The report has been voided and is no longer valid.
