cat << 'EOF' > TASK.md
# TASK.md — Car Repair Station Management System

## 1. Application Overview
A web-based management system for a car repair station to handle customers, vehicles, service catalog, work orders, parts inventory, billing, and appointment scheduling.

## 2. User Roles & Main User Flows
- **Admin:** Manage users/roles, configure hourly labor rates, manage the parts inventory catalog (stock levels, prices), and view operational/financial reports.
- **Service Advisor (Receptionist):** Register new customers and their vehicles, create appointments, open work orders upon vehicle arrival, assign mechanics, generate invoices, and register customer payments.
- **Mechanic:** View assigned work orders, update diagnostic notes, add required labor tasks and spare parts to a work order, and transition work order statuses during repair.
- **Customer:** View repair status of their vehicle, approve/reject repair estimates, and view invoices/receipts.

### Core End-to-End Flow
1. Customer books an appointment or arrives at the station.
2. Service Advisor registers/finds the Customer and Vehicle, and creates a `WorkOrder` in `Draft` or `Pending` status.
3. Assigned Mechanic inspects the vehicle, adds labor items and parts, and moves the order to `In Progress` (or `Waiting for Parts` / `Waiting for Approval`).
4. Once repairs finish, Mechanic marks the order as `Completed`.
5. Service Advisor generates the final invoice, records payment, and transitions the order to `Paid` and `Closed` upon vehicle delivery.

## 3. Business Rules & State Machine
- **Work Order Lifecycle (Allowed Transitions):**
  - `Draft` -> `Pending` -> `In Progress` -> `Completed` -> `Paid` -> `Closed`
  - `In Progress` can transition to `Waiting for Parts` or `Waiting for Approval`, and back to `In Progress`.
  - `Draft` or `Pending` can transition to `Cancelled`.
- **Strict Rules:**
  - A `WorkOrder` cannot move to `In Progress` without an assigned Mechanic and at least one Vehicle linked.
  - Adding a part to a `WorkOrder` must validate available stock in inventory and deduct stock upon confirmation.
  - A `WorkOrder` **cannot** transition to `Paid` or `Closed` if the remaining balance (`total_amount - paid_amount`) is greater than `0`.
  - Once a `WorkOrder` is `Closed` or `Cancelled`, its line items (parts/labor) become read-only.
  - Each vehicle is uniquely identified by its license plate (`plate_number`).

## 4. Technology Constraints
- **Backend:** Python (FastAPI) exposing a clean RESTful API with OpenAPI/Swagger documentation.
- **Database:** SQLite (for local development/testing) using SQLAlchemy ORM and Pydantic schemas for validation.
- **Frontend:** Lightweight web interface (HTML/CSS/JS or Jinja2 templates served by FastAPI) for core workflows.
- **Architecture:** Layered architecture (API routers -> Service/Business logic layer -> Repository/Data access layer) following the project rules in `.claude/rules/`.
- **Testing:** Automated unit and integration tests using `pytest` covering business rules and state transitions.

## 5. Acceptance Criteria
- [ ] CRUD endpoints and UI views work for Customers, Vehicles, Parts Inventory, and Work Orders.
- [ ] Work order state transitions strictly enforce the state machine and return clear validation errors (HTTP 400/422) on invalid transitions.
- [ ] Stock is automatically decremented when parts are added to an active work order and restored if removed before completion.
- [ ] Invoice calculation accurately sums `labor_hours * hourly_rate + sum(part_price * quantity)` plus applicable tax.
- [ ] Attempting to mark a work order as `Paid` with an unpaid balance is blocked.
- [ ] All core business rules are covered by passing `pytest` tests.

## 6. Out-of-Scope Features
- Integration with external payment gateways (Stripe/MercadoPago); payments are recorded manually.
- SMS/WhatsApp automated notifications to customers.
- Multi-branch / multi-tenant support (single repair station only).
- Accounting/tax authority electronic invoicing integration (e.g., AFIP).
EOF
