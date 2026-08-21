# EduNest — School ERP (MERN)

Multi-tenant school management system: **ERP + LMS + parent communication + SaaS**. Built with MongoDB, Express, React, and Node.js.

## What is included (MVP + operations)

| Area | Features |
| --- | --- |
| SaaS | Super admin dashboard, schools, plans, activate/suspend, login-as-admin |
| School setup | Profile, branches, academic sessions |
| Academic | Classes, sections, subjects, teacher mapping |
| People | Students, parents, teachers (with portal logins) |
| Admissions | Enquiry CRM with follow-up statuses |
| Attendance | Daily register + below-75% report |
| Timetable | Period grid by class |
| Exams | Marks, grade, rank, printable report card |
| Fees | Structure, invoices, collection, receipts, pending/overdue |
| Homework, notices, events | Communication |
| Library & transport | Catalogue / buses & routes |
| Leave & complaints | Staff leave + ticket workflow |
| Roles | Super admin, school admin, teacher, parent, student |

Tenant isolation: every school-owned document stores `tenantId`. JWT access + refresh tokens + RBAC.

## Run locally

**1. MongoDB** (Docker or local):

```bash
docker compose up -d
```

**2. Install and seed:**

```bash
npm install
npm run install:all
npm run seed
```

**3. Start API + web:**

```bash
npm run dev
```

- App: http://localhost:5173
- API: http://localhost:5100/api/health

## Demo logins

| Role | Email | Password |
| --- | --- | --- |
| Super Admin | superadmin@edunest.io | Admin@123 |
| School Admin | admin@greenwood.school | Admin@123 |
| Teacher | priya.verma@greenwood.school | Teacher@123 |
| Parent | parent@greenwood.school | Parent@123 |
| Student | student@greenwood.school | Student@123 |

Demo tenant: **Greenwood Public School, Bhilwara** (Class 10-A, fees, half-yearly results, bus route).

## Stack

- **Frontend:** React 18, Vite, Tailwind, React Router
- **Backend:** Node.js, Express, Mongoose
- **Auth:** JWT access (15m) + httpOnly refresh cookie
- **Multi-tenant:** `tenantId` on school data + plan module flags

## Next phases (scaffolded, not fully built)

Payroll, hostel, inventory, accounting ledgers, WhatsApp/SMS queues, Razorpay/Stripe, React Native app, S3 uploads, biometric devices.

Folder layout:

```
backend/src/{models,controllers,routes,middleware,seed}
frontend/src/{pages,layouts,context,components}
```
