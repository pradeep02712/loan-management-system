# Loan Management System

A full-stack loan origination and collection system: borrowers apply for a loan through a guided portal, and operations staff move it through sanction, disbursement and repayment on a role-restricted dashboard.

![Next.js](https://img.shields.io/badge/Next.js-14-000000?logo=nextdotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-7-47A248?logo=mongodb&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white)

[Walkthrough video](https://drive.google.com/file/d/1Wqnj3VRALAA_Y-2mOFFHvoMrrOkaV3q-/view?usp=drivesdk) · [API contract](loan-management-system/docs/API_CONTRACT.md) · [Design notes](loan-management-system/docs/WORKFLOW_AND_DESIGN.md)

The application lives in [`loan-management-system/`](loan-management-system/). It was built as a MERN/Next.js assignment and is meant to be run locally.

## Features

**Borrower portal**
- Registration and login
- Eligibility check by a server-side business rule engine (BRE)
- Salary slip upload (PDF, JPG or PNG, up to 5 MB)
- Loan amount and tenure selection with a live repayment calculation
- Loan status, outstanding balance and payment history

**Operations dashboard**
- Sales: registered borrowers who have not yet applied for a loan
- Sanction: approve, or reject with a reason
- Disbursement: mark sanctioned loans as disbursed
- Collection: record payments by unique UTR number; a loan closes automatically once repaid in full

**Security**
- bcrypt password hashing and JWT authentication
- Role checks enforced on the API, mirrored by protected routes in the UI
- Request validation with Zod, security headers with Helmet

## Architecture

```mermaid
flowchart LR
    UI["Next.js client<br/>borrower portal and dashboard"] -->|"REST + Bearer token"| API["Express API"]
    API --> MW["Authentication, role check,<br/>Zod validation, Multer upload"]
    MW --> CTL["Controllers"]
    CTL --> BRE["Business rule engine"]
    CTL --> DB[("MongoDB<br/>users, applications,<br/>loans, payments")]
    MW --> FS[["Local uploads directory"]]
```

### Loan lifecycle

```mermaid
stateDiagram-v2
    [*] --> APPLIED: borrower applies
    APPLIED --> SANCTIONED: sanction team approves
    APPLIED --> REJECTED: sanction team rejects
    SANCTIONED --> DISBURSED: disbursement team releases
    DISBURSED --> CLOSED: repaid in full
    REJECTED --> [*]
    CLOSED --> [*]
```

## Business rules

| Rule | Value |
|---|---|
| Applicant age | 23 to 50 years |
| Minimum monthly salary | ₹25,000 |
| PAN format | `ABCDE1234F` |
| Employment | Salaried or self-employed |
| Loan amount | ₹50,000 to ₹5,00,000 |
| Tenure | 30 to 365 days |
| Interest | 12% per annum, simple: `amount × 12 × days / 36500` |

A borrower can hold only one active loan at a time.

## Getting started

Requires Node.js, npm, and MongoDB (or Docker to run the bundled MongoDB service).

```bash
git clone https://github.com/pradeep02712/loan-management-system.git
cd loan-management-system/loan-management-system

# install root, server and client dependencies
npm install
npm install --prefix server
npm install --prefix client

# configure
cp server/.env.example server/.env
cp client/.env.example client/.env.local

# start MongoDB, create demo accounts, run both apps
docker compose up -d
npm run seed
npm run dev
```

The client runs on `http://localhost:3000` and the API on `http://localhost:4000/api` (health check: `/api/health`). Set a long random `JWT_SECRET` in `server/.env` before using the app anywhere other than your own machine.

### Demo accounts

Created by `npm run seed` for local use. All use the password `Password@123`.

| Email | Role | Access |
|---|---|---|
| `admin@lms.dev` | Admin | All dashboard modules |
| `sales@lms.dev` | Sales | Leads |
| `sanction@lms.dev` | Sanction | Applied loans |
| `disbursement@lms.dev` | Disbursement | Sanctioned loans |
| `collection@lms.dev` | Collection | Disbursed loans and payments |
| `borrower@lms.dev` | Borrower | Borrower portal |

## Usage walkthrough

1. Sign in as the borrower and enter a date of birth, PAN and salary that satisfy the rules above.
2. Upload a salary slip, choose ₹1,00,000 for 180 days (total repayment ₹1,05,917.81) and apply.
3. Sign in as `sanction@lms.dev`, approve the loan, then disburse it as `disbursement@lms.dev`.
4. Record a payment as `collection@lms.dev`; paying the full outstanding amount closes the loan.

## Project layout

```text
loan-management-system/
├── client/          Next.js App Router frontend
│   ├── app/         Pages: login, register, borrower, dashboard
│   ├── components/  Header and route protection
│   └── lib/         API client, auth context, formatting
├── server/          Express API
│   └── src/         config, controllers, middleware, models, routes, services, validation
├── docs/            API contract and workflow design
└── docker-compose.yml
```

## Known limitations

- Uploaded salary slips are served from `/uploads` without authentication; add an authorised download route before handling real documents.
- Files are stored on local disk, which does not persist on most hosting platforms.
- There is no automated test suite.
