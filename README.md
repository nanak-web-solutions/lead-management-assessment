# Lead Management Assessment (JavaScript)

This repo is a **final-round fresher assessment**. The candidate must implement a small but realistic Lead Management module (backend APIs + Admin UI integration) and then fix 2 live troubleshooting issues.

---

## Versioning

- **App Version:** `1.0.0`
- **API Version:** `v1`
- **API Base Path:** `/api/v1`
- **Default Base URL (local):** `http://localhost:3000`

> All endpoints must be served under `/api/v1/...`.

---

## Goal (what you must deliver)

### Deliverables
1. Working **backend APIs** (v1) with validations + workflow rules
2. Working **Admin UI** showing:
   - Create Lead
   - List Leads + filters
   - Lead Detail + Status Update action
   - Config page: add Project Type dynamically
3. Basic **tests** (at least 3)
4. Ability to **debug/fix** 2 issues during the interview (bug cards below)

---

## Functional Scope (v1)

### Module 1 — Lead Capture (Create Lead)
Implement lead create with the following fields and rules:

| Field | Required | Notes |
|---|---:|---|
| companyName | No |  |
| personName | Yes |  |
| designation | No |  |
| contactNumbers | Yes | Array of strings, **min 1** (supports multiple) |
| email | No |  |
| city | Yes |  |
| state | Yes |  |
| projectType | Yes | Must come from **config** (admin can add new types) |
| product | Yes | String (keep simple for v1) |
| mw | Yes | Number > 0 |
| customerType | Yes | From config |
| reference | Yes | From config |
| subReference | No |  |
| leadType | Yes | From config (Cold/Warm/Hot) |
| callBackDate | Yes | Must be **future date** |

Auto-capture on create:
- `leadId` (unique, sequential-like)
- `status` = `LEAD_RAISED`
- `createdBy` (mock user or header-based user)
- `createdAt` (timestamp)

---

### Module 2 — Lead ID generation + default status
On create:
- Generate `leadId` like: `LEAD-2026-00001`
- Must **never duplicate**, even if two requests happen quickly.

---

### Module 3 — Status Update Workflow (only 3 statuses in v1)
Implement `PATCH /api/v1/leads/:id/status` supporting:

1) `REACHED_FIRST_TIME`  
2) `IN_FOLLOW_UP`  
3) `CUSTOMER_AGREED_TO_SHARE_PROJECT_DETAIL`

Rules:
- For `REACHED_FIRST_TIME` and `IN_FOLLOW_UP`:
  - `nextFollowUpDate` **required**
  - `remarks` **required**

- For `CUSTOMER_AGREED_TO_SHARE_PROJECT_DETAIL`:
  - `customerEmails` required, **max 3**
  - `nextFollowUpDate` required
  - `remarks` required
  - Create a mock **email event** record (no SMTP needed)

Recommended: create a status history table/collection.

---

### Module 4 — Admin UI + API Integration
Admin UI must demonstrate:
- Create Lead form
- Lead list with filters (at least: city/state/status)
- Lead detail page with status update
- Config screen to add a new `projectType` (e.g. “Hydrogen”), then show it in the create-lead dropdown without restarting the app.

---

## API Requirements (v1)

### 1) Health
**GET** `/api/v1/health`

Response:
```json
{ "status": "ok", "appVersion": "1.0.0", "apiVersion": "v1" }
```

---

### 2) Config (Admin)
**GET** `/api/v1/config`

Response example:
```json
{
  "apiVersion": "v1",
  "data": {
    "projectTypes": ["Wind", "Solar", "Biomass", "Hydro"],
    "customerTypes": ["Customer", "Channel Partner", "EPC"],
    "references": ["Own Reference", "Existing Customer", "EPC/Channel Partner", "Cold Call", "Directors", "Others"],
    "leadTypes": ["Cold", "Warm", "Hot"],
    "statuses": ["LEAD_RAISED", "REACHED_FIRST_TIME", "IN_FOLLOW_UP", "CUSTOMER_AGREED_TO_SHARE_PROJECT_DETAIL"]
  }
}
```

**POST** `/api/v1/config/project-types`

Body:
```json
{ "name": "Hydrogen" }
```

Expected:
- Prevent duplicates (return `409` if already exists)

---

### 3) Leads
**POST** `/api/v1/leads` (Create)

Body example:
```json
{
  "companyName": "ABC Pvt Ltd",
  "personName": "Rahul Sharma",
  "designation": "Owner",
  "contactNumbers": ["+971501234567", "+971501234568"],
  "email": "rahul@example.com",
  "city": "Dubai",
  "state": "Dubai",
  "projectType": "Solar",
  "product": "IREC",
  "mw": 10,
  "customerType": "Customer",
  "reference": "Own Reference",
  "subReference": "Walk-in",
  "leadType": "Warm",
  "callBackDate": "2026-02-05"
}
```

Success:
```json
{
  "apiVersion": "v1",
  "data": {
    "id": 1,
    "leadId": "LEAD-2026-00001",
    "status": "LEAD_RAISED"
  }
}
```

---

**GET** `/api/v1/leads?status=&state=&city=&q=`
- `q` should search: `personName`, `companyName`, `contactNumbers`

**GET** `/api/v1/leads/:id`

---

### 4) Status Update
**PATCH** `/api/v1/leads/:id/status`

#### A) REACHED_FIRST_TIME
```json
{
  "status": "REACHED_FIRST_TIME",
  "nextFollowUpDate": "2026-02-06",
  "remarks": "First discussion completed."
}
```

#### B) IN_FOLLOW_UP
```json
{
  "status": "IN_FOLLOW_UP",
  "nextFollowUpDate": "2026-02-08",
  "remarks": "Awaiting project details."
}
```

#### C) CUSTOMER_AGREED_TO_SHARE_PROJECT_DETAIL
```json
{
  "status": "CUSTOMER_AGREED_TO_SHARE_PROJECT_DETAIL",
  "customerEmails": ["a@company.com", "b@company.com"],
  "nextFollowUpDate": "2026-02-10",
  "remarks": "Customer agreed to share documentation."
}
```

Side-effect:
- Create an **email event** record (mock)

---

### 5) Email Events (mock)
**GET** `/api/v1/email-events`

---

## Error Handling (must be consistent)

Use a consistent error response:
```json
{
  "apiVersion": "v1",
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "remarks is required for this status",
    "fields": { "remarks": "required" }
  }
}
```

Suggested codes:
- `422` validation error
- `404` not found
- `409` conflict (duplicate leadId / duplicate config)
- `500` unexpected

---

## Suggested Architecture (you choose)

### Backend
- Node.js + Express (or Fastify)
- DB: SQLite (easy) or Postgres (bonus)
- OpenAPI/Swagger at `/docs` (bonus)

### Admin UI
- React Admin (recommended for speed) or plain React

---

## Minimum Tests Required
Write at least **3 tests**:
1. Lead create validates mandatory fields and returns 422 on missing data
2. Status update enforces required fields for a status
3. Lead ID is unique across multiple create calls (simulate concurrency if possible)

---

## Acceptance Checklist
- [ ] `POST /api/v1/leads` works with all rules
- [ ] leadId never duplicates
- [ ] `PATCH /api/v1/leads/:id/status` enforces rules
- [ ] customer agreed status creates an email event
- [ ] Admin UI consumes APIs end-to-end
- [ ] Config add project type reflects in lead dropdown
- [ ] 3+ tests passing
