# EMS Backend (Go-EMP)

A production-ready **Employee Management System (EMS) backend** designed to power HR, admin, and manager workflows. The Go-EMP backend is built with **Node.js**, **Express**, **Sequelize ORM**, and **PostgreSQL**, focusing on modular architecture, clear APIs, and secure data handling.

## Why this backend?

Organizations need a single, reliable source of truth for employees, roles, departments, attendance, and payroll metadata. This backend provides:

- **Centralized employee records** (profile, employment history, org hierarchy).
- **Role-based access control (RBAC)** for HR/admin/manager permissions.
- **Extensible API design** so the frontend can evolve without rewriting core logic.
- **Audit-ready data** with timestamps and structured change tracking.

## Tech Stack

- **Runtime:** Node.js
- **Web Framework:** Express.js
- **ORM:** Sequelize
- **Database:** PostgreSQL
- **Authentication:** JWT (access + refresh tokens)
- **Validation:** Joi / Zod (schema-based validation)
- **Testing:** Jest + Supertest
- **Documentation:** Swagger/OpenAPI

## Key Features

### 1) Employee Management
- Create, update, deactivate, and restore employee profiles.
- Maintain contact details, emergency info, and job history.
- Track reporting manager and department assignments.

### 2) Department & Role Management
- Manage departments with hierarchical structure.
- Define roles, permissions, and access levels.
- Attach roles to users for secure endpoints.

### 3) Attendance & Leave (Extensible)
- Track daily check-ins and check-outs.
- Maintain leave balances and leave requests.
- Configurable working hours and policy rules.

### 4) Payroll-ready Data
- Store salary components and allowances.
- Generate payroll summaries via APIs.
- Export data for payroll processing tools.

### 5) Secure & Auditable
- JWT-based authentication.
- Password hashing with bcrypt.
- Audit logs for critical operations.

## System Architecture

```
ems-backend/
├── src/
│   ├── config/         # DB, env, JWT configs
│   ├── controllers/    # Request handlers
│   ├── middleware/     # Auth, validation, error handling
│   ├── models/         # Sequelize models
│   ├── routes/         # API routes
│   ├── services/       # Business logic
│   ├── utils/          # Helper functions
│   └── app.js          # Express app entry
├── migrations/         # Sequelize migrations
├── seeders/            # Seed data
└── tests/              # Jest + Supertest tests
```

## Database Design (PostgreSQL + Sequelize)

### Example Core Tables

- **employees**
  - id (UUID)
  - first_name, last_name, email
  - phone, address, date_of_joining
  - department_id, role_id, manager_id
  - status (active/inactive)

- **departments**
  - id (UUID)
  - name, parent_department_id

- **roles**
  - id (UUID)
  - name, description

- **users**
  - id (UUID)
  - email, password_hash
  - employee_id

### Sequelize Associations
- Department hasMany Employees
- Role hasMany Employees
- Employee belongsTo Department
- Employee belongsTo Role
- Employee belongsTo Employee (manager relationship)

## API Highlights

### Auth
- `POST /api/auth/login` → login + access token
- `POST /api/auth/refresh` → refresh token
- `POST /api/auth/logout` → revoke session

### Employees
- `GET /api/employees` → list employees (filters + pagination)
- `POST /api/employees` → create employee
- `GET /api/employees/:id` → employee details
- `PUT /api/employees/:id` → update employee
- `DELETE /api/employees/:id` → deactivate employee

### Departments
- `GET /api/departments` → list departments
- `POST /api/departments` → create department

### Roles
- `GET /api/roles` → list roles
- `POST /api/roles` → create role

## Environment Variables

Create a `.env` file at the root with:

```
NODE_ENV=development
PORT=5000
DATABASE_URL=postgres://user:password@localhost:5432/ems_db
JWT_SECRET=your-secret-key
JWT_REFRESH_SECRET=your-refresh-key
```

## Local Development Setup

1) **Install dependencies**

```bash
npm install
```

2) **Run migrations**

```bash
npx sequelize-cli db:migrate
```

3) **Seed initial data (optional)**

```bash
npx sequelize-cli db:seed:all
```

4) **Start server**

```bash
npm run dev
```

## Deployment Notes

- Use managed PostgreSQL (RDS, Supabase, Neon, Railway, etc.).
- Configure `DATABASE_URL` and secrets in your deployment platform.
- Run migrations during CI/CD pipeline.

## Roadmap

- [ ] Attendance + Leave module
- [ ] Payroll integration
- [ ] Notification service (email/SMS)
- [ ] Multi-tenant support

---

**Go-EMP Backend** is intended to serve as the stable foundation for the full Employee Management System, supporting scalable growth as the organization expands.
