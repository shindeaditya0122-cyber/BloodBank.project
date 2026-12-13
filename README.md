# HemoSync — Blood Bank Management System (MERN Stack)

A modern, responsive, clinical-grade **Blood Bank Management System** built on the **MERN Stack** (MongoDB, Express.js, React.js, Node.js) with Vite, Tailwind CSS, Lucide Icons, Recharts, and JWT Role-Based Access Control.

Designed specifically for transfusion services, blood repositories, hospital surgical units, and voluntary blood donors.

---

## Table of Contents

1. [Features & Architecture Overview](#1-features--architecture-overview)
2. [Technology Stack](#2-technology-stack)
3. [User Roles & Access Portals](#3-user-roles--access-portals)
4. [Project Folder Structure](#4-project-folder-structure)
5. [Prerequisites & Installation Guide](#5-prerequisites--installation-guide)
6. [Environment Variables Configuration](#6-environment-variables-configuration)
7. [Database Seeding & Test Credentials](#7-database-seeding--test-credentials)
8. [Running the Application on Windows](#8-running-the-application-on-windows)
9. [Automated Test Suite](#9-automated-test-suite)
10. [REST API Documentation](#10-rest-api-documentation)
11. [Clinical Protocols & Safety Disclaimers](#11-clinical-protocols--safety-disclaimers)
12. [Troubleshooting Guide](#12-troubleshooting-guide)

---

## 1. Features & Architecture Overview

- **Crimson & Glassmorphism Design System**: Tailored red, white, and slate medical aesthetic with frosted-glass backdrops, smooth transitions, mobile-responsive collapsible navigation, and real-time Dark Mode / Light Mode toggle.
- **Batch-Level Cold-Chain Inventory**: Every blood unit belongs to an audited batch with collection date, FEFO (First-Expired, First-Out) shelf-life calculation, vault storage locations, and quarantine test status.
- **Transfusion Compatibility Matching**: Interactive Red Blood Cell (RBC) and Fresh Frozen Plasma (FFP) compatibility algorithm assisting clinical staff with crossmatch selection.
- **Negative Stock & Expiry Prevention**: Atomic inventory mutations prevent issuing expired units, depleted batches, or exceeding available stocks.
- **Donor Privacy Safeguards**: Public availability searches strictly mask donor telephone numbers, residential street addresses, and medical screening records.
- **Multi-Role Workflows**: Complete specialized views for Administrators, Voluntary Donors, and Hospital Requesters.
- **Immutable Audit Trail**: All inventory accessions, disposals, count adjustments, and surgical fulfillments log the operator, IP address, and clinical justification.
- **CSV Data Export**: Export complete blood inventory reports directly to CSV for administrative reviews.

---

## 2. Technology Stack

### Frontend
- **React.js 18** with **Vite 5**
- **React Router DOM v6** (Nested routes & role-based route guards)
- **Tailwind CSS 3** (Custom glassmorphism utilities & dark mode)
- **Axios** (With Bearer JWT interceptors and auto-logout on 401)
- **Lucide React** (Medical and healthcare iconography)
- **Recharts** (Interactive responsive bar charts and distribution pie charts)
- **React Hot Toast** (Polished notification toasts)

### Backend
- **Node.js** & **Express.js**
- **MongoDB** with **Mongoose ODM**
- **JWT (JSON Web Tokens)** for stateless, secure session authorization
- **bcryptjs** (10-round salted password hashing)
- **Express Validator** (Strict schema validation for all endpoints)
- **Helmet & CORS** (Security headers and cross-origin controls)
- **Express Rate Limit** (DDoS and brute-force mitigation on auth routes)
- **Morgan** (HTTP request logging)

---

## 3. User Roles & Access Portals

| Role | Target Users | Key Capabilities |
| :--- | :--- | :--- |
| **Admin** | Blood Bank Directors, Transfusion Technologists | Full dashboard analytics, inventory batch accessioning, manual stock audit adjustments, donor deactivation/management, hospital request review & fulfillment, CSV exports, audit trails. |
| **Donor** | Voluntary Citizens | Digital donor card, 56-day donation readiness countdown, appointment scheduling, donation milestones and recorded vitals history (Hb, BP), eligibility self-checker. |
| **Hospital** | Emergency Rooms, Surgical Units, Trauma Centers | Urgent and scheduled blood component requests (Whole Blood, RBC, Platelets, Plasma), real-time status tracking, and view assigned cold-chain batch IDs. |

---

## 4. Project Folder Structure

```
BloodBank/
├── backend/
│   ├── config/
│   │   ├── constants.js          # Blood groups, components, matrices, shelf lives
│   │   └── db.js                 # Mongoose connection & reconnection handling
│   ├── controllers/
│   │   ├── appointmentController.js
│   │   ├── authController.js
│   │   ├── dashboardController.js
│   │   ├── donationController.js
│   │   ├── donorController.js
│   │   ├── inventoryController.js
│   │   ├── notificationController.js
│   │   └── requestController.js
│   ├── middleware/
│   │   ├── auditLogger.js        # Automatic audit trail recording
│   │   ├── auth.js               # JWT protect & role authorize middleware
│   │   └── errorHandler.js       # Centralized error handler
│   ├── models/
│   │   ├── Appointment.js
│   │   ├── AuditLog.js
│   │   ├── BloodInventoryBatch.js
│   │   ├── BloodRequest.js
│   │   ├── Donation.js
│   │   ├── DonorProfile.js
│   │   ├── Hospital.js
│   │   ├── InventoryTransaction.js
│   │   ├── Notification.js
│   │   └── User.js
│   ├── routes/
│   │   ├── appointmentRoutes.js
│   │   ├── authRoutes.js
│   │   ├── dashboardRoutes.js
│   │   ├── donationRoutes.js
│   │   ├── donorRoutes.js
│   │   ├── inventoryRoutes.js
│   │   ├── notificationRoutes.js
│   │   └── requestRoutes.js
│   ├── seeds/
│   │   └── seedData.js           # Comprehensive fictional seed database
│   ├── services/
│   │   ├── compatibilityService.js # Transfusion matrix rules
│   │   └── inventoryService.js     # Atomic batch calculations & FEFO matching
│   ├── tests/
│   │   └── runTests.js           # Automated integration test runner
│   ├── validators/
│   │   └── index.js              # Express-validator input schemas
│   ├── .env.example
│   ├── package.json
│   └── server.js
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   │   └── common/
│   │   │       ├── BloodGroupBadge.jsx
│   │   │       ├── CompatibilityMatrixModal.jsx
│   │   │       ├── EmptyState.jsx
│   │   │       ├── LoadingSpinner.jsx
│   │   │       ├── MetricCard.jsx
│   │   │       ├── Modal.jsx
│   │   │       ├── SearchFilterBar.jsx
│   │   │       └── StatusBadge.jsx
│   │   ├── context/
│   │   │   ├── AuthContext.jsx
│   │   │   ├── NotificationContext.jsx
│   │   │   └── ThemeContext.jsx
│   │   ├── layouts/
│   │   │   ├── DashboardLayout.jsx
│   │   │   ├── Navbar.jsx
│   │   │   ├── PublicLayout.jsx
│   │   │   └── Sidebar.jsx
│   │   ├── pages/
│   │   │   ├── admin/
│   │   │   │   ├── AdminDashboard.jsx
│   │   │   │   ├── AuditLogs.jsx
│   │   │   │   ├── DonationRecords.jsx
│   │   │   │   ├── DonorsManagement.jsx
│   │   │   │   ├── InventoryManagement.jsx
│   │   │   │   └── RequestsManagement.jsx
│   │   │   ├── donor/
│   │   │   │   ├── BookAppointment.jsx
│   │   │   │   ├── DonationHistory.jsx
│   │   │   │   └── DonorDashboard.jsx
│   │   │   ├── hospital/
│   │   │   │   ├── CreateBloodRequest.jsx
│   │   │   │   ├── HospitalDashboard.jsx
│   │   │   │   └── HospitalRequests.jsx
│   │   │   ├── public/
│   │   │   │   ├── DonationCenters.jsx
│   │   │   │   ├── Eligibility.jsx
│   │   │   │   ├── FindBlood.jsx
│   │   │   │   ├── ForgotPassword.jsx
│   │   │   │   ├── Home.jsx
│   │   │   │   ├── Login.jsx
│   │   │   │   ├── Register.jsx
│   │   │   │   └── ResetPassword.jsx
│   │   │   └── shared/
│   │   │       └── Profile.jsx
│   │   ├── services/
│   │   │   └── api.js            # Axios client with interceptors
│   │   ├── utils/
│   │   │   └── constants.js
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── main.jsx
│   ├── index.html
│   ├── package.json
│   ├── tailwind.config.js
│   └── vite.config.js
├── .gitignore
├── package.json
└── README.md
```

---

## 5. Prerequisites & Installation Guide

Ensure you have installed:
- **Node.js** (v18.0.0 or higher)
- **npm** (v9.0.0 or higher)
- **MongoDB** (Local Community Server running on `mongodb://127.0.0.1:27017` OR free cloud cluster on [MongoDB Atlas](https://www.mongodb.com/atlas))

### Step 1: Clone or Navigate to the Workspace
```powershell
cd "c:\Users\ADMIN V\OneDrive\Desktop\BloodBank"
```

### Step 2: Install Dependencies
Install dependencies in both `backend` and `frontend`:
```powershell
# Install backend packages
cd backend
npm install
cd ..

# Install frontend packages
cd frontend
npm install
cd ..
```

---

## 6. Environment Variables Configuration

The backend reads configuration from `backend/.env`. A template is provided in `backend/.env.example`:

```env
# Server Configuration
PORT=5000
NODE_ENV=development

# Database Connection (Local or Atlas)
MONGODB_URI=mongodb://127.0.0.1:27017/blood_bank_db

# Security & Authentication
JWT_SECRET=supersecret_blood_bank_jwt_key_2026_modern_secure
JWT_EXPIRE=7d

# Frontend URL for CORS
CLIENT_URL=http://localhost:5173

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX=100
```

> **Note for MongoDB Atlas Users**: If using MongoDB Atlas, replace `MONGODB_URI` with your connection string:
> `MONGODB_URI=mongodb+srv://<username>:<password>@cluster0.mongodb.net/blood_bank_db?retryWrites=true&w=majority`

---

## 7. Database Seeding & Test Credentials

The system includes a fictional seed script populating all 8 blood groups (`A+`, `A-`, `B+`, `B-`, `AB+`, `AB-`, `O+`, `O-`), multiple components, sample hospitals, donors, requests, and appointments.

Run the seed script from the `backend/` directory:
```powershell
cd backend
npm run seed
```

### Seeded Development Test Accounts:

| Role | Email Address | Password | Permissions & Notes |
| :--- | :--- | :--- | :--- |
| **Administrator** | `admin@bloodbank.org` | `Admin@12345` | Dr. Aditya Deshmukh: Full administrative control: inventory, donor approvals, request review, fulfillments, CSV reports, and audit logs (Pune, Maharashtra). |
| **Voluntary Donor** | `donor@bloodbank.org` | `Donor@12345` | Aditya: Voluntary Donor profile (O+ blood group, Pune, Maharashtra, donation records, appointment booking, countdown timer). |
| **Hospital Requester** | `hospital@bloodbank.org` | `Hospital@12345` | Sassoon General Hospital & Blood Bank (Pune, Maharashtra, verified license `HOSP-PUNE-9981`, blood requests submission & tracking). |

> **Convenience**: The Login screen features 1-click **Quick Demo Login** buttons for instant testing.

---

## 8. Running the Application on Windows

For development, run the Express backend and the Vite frontend in **two separate terminal windows** in VS Code:

### Terminal 1: Backend API Server
```powershell
cd "c:\Users\ADMIN V\OneDrive\Desktop\BloodBank\backend"
npm run dev
```
- The backend API server starts at `http://localhost:5000`.
- Health check endpoint: `http://localhost:5000/api/health`.

### Terminal 2: Frontend Vite Client
```powershell
cd "c:\Users\ADMIN V\OneDrive\Desktop\BloodBank\frontend"
npm run dev
```
- The Vite development server starts at `http://localhost:5173`.
- Open your browser to `http://localhost:5173`.

---

## 9. Automated Test Suite

A comprehensive test suite verifies core clinical logic, authorization guards, inventory integrity, and transfusion compatibility.

Run the tests:
```powershell
cd backend
npm test
```

### Verified Test Assertions:
1. **Transfusion Compatibility Matrix**: Validates universal RBC donor (O-) across all 8 recipient groups, universal RBC recipient (AB+), plasma compatibility rules, and rejection of incompatible combinations.
2. **Negative Inventory Prevention**: Verifies that requests exceeding available stock are atomically rejected with descriptive error messages.
3. **Expired Stock Rejection**: Verifies that expired blood batches cannot be issued for clinical release.
4. **Untested Stock Quarantine**: Verifies that un-cleared/quarantined batches are rejected.
5. **Role-Based Authorization Rules**: Verifies admin, donor, and hospital permissions.
6. **Password Hash Privacy**: Confirms `User.password` has `select: false` to prevent accidental credential leakage through APIs.

---

## 10. REST API Documentation

### Authentication (`/api/auth`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Public | Register a new user (Donor or Hospital). |
| `POST` | `/api/auth/login` | Public | Log in with email & password, returns JWT token. |
| `GET` | `/api/auth/me` | Private | Retrieve authenticated user and role-specific profile. |
| `POST` | `/api/auth/logout` | Private | Clear user session. |
| `PUT` | `/api/auth/profile` | Private | Update contact details and profile coordinates. |
| `PUT` | `/api/auth/change-password` | Private | Change password with current password verification. |
| `POST` | `/api/auth/forgot-password` | Public | Generate secure password reset token. |
| `PUT` | `/api/auth/reset-password/:token` | Public | Reset password using verified token. |

### Blood Inventory (`/api/inventory`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/inventory/summary` | Public | Aggregate counts by blood group, critical alerts, expiring count. |
| `GET` | `/api/inventory/batches` | Private | Search and filter cold-chain batches (FEFO sorted). |
| `POST` | `/api/inventory/batches` | Admin | Accession a new blood batch into inventory. |
| `GET` | `/api/inventory/batches/:id` | Private | Get single batch details and inspection flags. |
| `PATCH` | `/api/inventory/batches/:id` | Admin | Update batch status or adjust stock count with mandatory audit reason. |
| `GET` | `/api/inventory/transactions` | Admin | Query batch movement and audit transaction logs. |
| `GET` | `/api/inventory/export-csv` | Admin | Download inventory report in CSV format. |

### Blood Requests (`/api/requests`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/requests` | Hospital/Admin | Create an urgent or scheduled blood component request. |
| `GET` | `/api/requests` | Private | List blood requests (filtered by status, priority, or own hospital). |
| `GET` | `/api/requests/:id` | Private | View request details and assigned cold-chain batches. |
| `PATCH` | `/api/requests/:id/status` | Private | Update workflow status (Review, Approve, Reject, Cancel). |
| `GET` | `/api/requests/:id/compatible-inventory` | Admin | Run compatibility algorithm to find matching available batches (FEFO). |
| `POST` | `/api/requests/:id/fulfill` | Admin | Atomically allocate and issue units from batches with crossmatch notes. |

### Donors (`/api/donors`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/donors` | Public/Admin | Search donors (public view masks private phone & address). |
| `GET` | `/api/donors/:id` | Private | View full donor medical and screening profile. |
| `POST` | `/api/donors` | Admin | Register new voluntary donor record. |
| `PUT` | `/api/donors/:id` | Private | Update donor information. |
| `PATCH` | `/api/donors/:id/status` | Admin | Toggle availability or activate/deactivate account. |
| `GET` | `/api/donors/nearby-centers` | Public | List verified permanent blood banks and mobile blood drives. |

### Donations (`/api/donations`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/donations` | Admin | Record incoming donation, log vitals (Hb, BP), auto-accession batch. |
| `GET` | `/api/donations` | Private | Get donation records (filtered by donor or admin overview). |
| `GET` | `/api/donations/:id` | Private | View single donation record. |

### Appointments (`/api/appointments`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/appointments` | Private | Schedule a donation appointment at an authorized center. |
| `GET` | `/api/appointments` | Private | List upcoming appointments. |
| `PATCH` | `/api/appointments/:id` | Private | Confirm, complete, or cancel appointment. |

### Dashboard & Auditing (`/api/dashboard`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/dashboard/stats` | Private | Role-specific metrics, Recharts distributions, and stock alerts. |
| `GET` | `/api/dashboard/recent-activity` | Admin | Recent requests, donations, and donor registrations. |
| `GET` | `/api/dashboard/audit-logs` | Admin | Paginated immutable audit trail with IP address tracking. |

---

## 11. Clinical Protocols & Safety Disclaimers

### Laboratory Crossmatch Mandate
> **Clinical Safety Disclaimer**: Transfusion medicine guidelines dictate that automated software compatibility matching is an initial reference only. Blood compatibility, antibody screening, and final release must be crossmatched and certified by qualified laboratory personnel prior to unit transfusion.

### Donor Eligibility Protocol
> **Screening Disclaimer**: In accordance with international blood safety standards, no donor is automatically declared eligible based solely on an online self-assessment questionnaire. Baseline vitals, hemoglobin count (minimum 12.5 g/dL for females, 13.0 g/dL for males), and physical examination must be verified on-site by certified health staff.

---

## 12. Troubleshooting Guide

### 1. `Cannot connect to MongoDB at 127.0.0.1:27017`
- If MongoDB is not installed locally, create a free database at [MongoDB Atlas](https://www.mongodb.com/atlas).
- Copy your connection string into `backend/.env`:
  `MONGODB_URI=mongodb+srv://<username>:<password>@cluster0.mongodb.net/blood_bank_db`
- Save the file and restart the backend.

### 2. PowerShell Script Execution Policy (`npm.ps1 cannot be loaded`)
- If you encounter a PowerShell script policy restriction on Windows, use `npm.cmd` instead of `npm`, e.g.:
  `npm.cmd run dev` or `npm.cmd run seed`
- Alternatively, launch your terminal with: `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`.

### 3. Port Conflict (`EADDRINUSE: port 5000`)
- If port 5000 is occupied by another process, change `PORT=5001` in `backend/.env`.
- Update `frontend/vite.config.js` proxy target to match the new port: `target: 'http://localhost:5001'`.

### 4. CORS Errors on API Calls
- Ensure the frontend runs on `http://localhost:5173` or set `CLIENT_URL` in `backend/.env` to your frontend's actual URL.

---

## License
MIT License. Built for healthcare providers, transfusion centers, and community blood services.
