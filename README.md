# 🗓️ Leave Management System (LMS)

A full-stack **Leave Management System** built with an **ASP.NET Core 10** REST API backend and a **Next.js 16** frontend. The system supports role-based leave requests, manager approvals, leave balance tracking, and an admin dashboard.

---

## 📁 Project Structure

```
.NET Project/
├── LeaveManagementServer/     # ASP.NET Core 10 Web API (Backend)
│   ├── Controllers/           # API endpoints
│   ├── Models/                # EF Core entity models
│   ├── DTOs/                  # Data Transfer Objects
│   ├── Services/              # JWT token service
│   ├── Validators/            # FluentValidation validators
│   ├── Data/                  # DbContext & seed data
│   ├── Common/                # Shared response wrappers & pagination
│   └── Migrations/            # EF Core database migrations
│
├── frontend/                  # Next.js 16 App Router (Frontend)
│   └── src/
│       ├── app/               # App Router pages
│       │   ├── login/         # Login page
│       │   ├── dashboard/     # Dashboard page
│       │   ├── requests/      # Leave requests
│       │   ├── employees/     # Employee management
│       │   ├── managers/      # Manager list
│       │   ├── balances/      # Leave balances
│       │   ├── leave-types/   # Leave type management
│       │   ├── calendar-years/# Calendar year management
│       │   ├── statuses/      # Status management
│       │   ├── roles/         # Role management
│       │   └── profile/       # User profile
│       ├── components/        # Shared UI components
│       └── context/           # React Context (LeaveContext)
│
├── seed_db.sql                # SQL seed script for demo data
└── README.md
```

---

## 🚀 Tech Stack

| Layer        | Technology                                      |
|--------------|-------------------------------------------------|
| Backend      | ASP.NET Core 10, Entity Framework Core 10       |
| Database     | Microsoft SQL Server                            |
| Auth         | JWT Bearer Authentication                      |
| Validation   | FluentValidation 12                             |
| API Docs     | OpenAPI + Scalar                                |
| Frontend     | Next.js 16, React 19 (App Router)               |
| Styling      | Tailwind CSS 4                                  |
| Icons        | Lucide React                                    |

---

## 👥 Roles & Permissions

| Role                 | Capabilities                                                              |
|----------------------|---------------------------------------------------------------------------|
| **Employee**         | Submit leave requests, view own balances and request history              |
| **Manager**          | Approve/reject leave requests of their team, view team balances           |
| **System Administrator** | Full access — manage users, roles, leave types, statuses, calendar years |

> Account activation flow: **Sys Admin** approves Manager accounts → **Managers** approve Employee accounts.

---

## ⚙️ Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- [Node.js](https://nodejs.org/) (v18+) with npm/pnpm
- [Microsoft SQL Server](https://www.microsoft.com/en-us/sql-server/) (Express or Developer edition)
- [SQL Server Management Studio](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms) *(optional, for DB management)*

---

## 🛠️ Setup & Running

### 1. Database Setup

Create a database in SQL Server and update the connection string in `LeaveManagementServer/appsettings.json`:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=YOUR_SERVER;Database=LeaveManagementDB;Trusted_Connection=True;TrustServerCertificate=True;"
  },
  "Jwt": {
    "Key": "YOUR_SECRET_KEY_MIN_32_CHARS",
    "Issuer": "LeaveManagementServer",
    "Audience": "LeaveManagementClient",
    "ExpireInMinutes": "480"
  }
}
```

Apply EF Core migrations to create the schema:

```bash
cd LeaveManagementServer
dotnet ef database update
```

Then seed the database with demo data by running `seed_db.sql` in SSMS or sqlcmd against your database.

---

### 2. Backend (ASP.NET Core API)

```bash
cd LeaveManagementServer
dotnet run
```

The API will start at:
- **HTTP:** `http://localhost:5148`
- **HTTPS:** `https://localhost:7291`
- **API Docs (Scalar):** `http://localhost:5148/scalar`

---

### 3. Frontend (Next.js)

```bash
cd frontend
npm install
npm run dev
```

The frontend will start at: **`http://localhost:3000`**

---

## 🏗️ Key Features

- **JWT Authentication** — Stateless Bearer token auth with role claims
- **Role-Based Authorization** — Policies for `Employee`, `Manager`, `System Administrator`
- **Leave Workflow** — Submit → Pending → Approved/Rejected with balance deduction
- **Pagination** — Server-side paged endpoints for users and leave requests
- **FluentValidation** — Request DTO validation on all write endpoints
- **React Context API** — Centralized state management for all LMS data
- **Profile Management** — Upload profile pictures, update personal details
- **Seed Data** — 25+ demo Indian employees across TCS, Infosys, Wipro, HCLTech, Tech Mahindra

---

## 📦 Backend NuGet Packages

| Package                                             | Version   |
|-----------------------------------------------------|-----------|
| FluentValidation                                    | 12.1.1    |
| Microsoft.AspNetCore.Authentication.JwtBearer       | 10.0.11   |
| Microsoft.AspNetCore.OpenApi                        | 10.0.10   |
| Microsoft.EntityFrameworkCore.SqlServer             | 10.0.10   |
| Scalar.AspNetCore                                   | 2.16.13   |

---

## 📦 Frontend npm Packages

| Package        | Version   |
|----------------|-----------|
| next           | 16.2.12   |
| react          | 19.2.4    |
| lucide-react   | ^1.28.0   |
| tailwindcss    | ^4        |
