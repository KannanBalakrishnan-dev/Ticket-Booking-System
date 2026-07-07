# 🚀 Premium Ticket Booking System

> **Enterprise IT Support & Asset Management Platform**

VDesk is a modern IT Service Management (ITSM) platform built with the
**MERN Stack** to streamline internal IT operations. It enables
organizations to manage support tickets, monitor SLAs, administer users,
generate analytics, and improve collaboration through a secure,
scalable, and real-time system.

------------------------------------------------------------------------

## ✨ Key Features

### 🔐 Authentication

-   Passwordless Email OTP login
-   JWT-based authentication
-   Single-use OTP with 5-minute expiry
-   Admin-controlled user onboarding
-   Role-based access control (Admin, Support Agent, Employee)

### 🎫 Ticket Management

-   Create, update, and track tickets
-   Live ticket journey
-   File attachments
-   Duplicate ticket detection
-   Smart priority scoring
-   SLA monitoring and escalation

### 👥 User Management

-   Single & bulk CSV user import
-   Bulk delete with safeguards
-   Password generation
-   Server-side pagination
-   Department & role management

### 📊 Analytics & Reports

-   Dashboard KPIs
-   Status and priority breakdown
-   SLA compliance
-   Resolution metrics
-   Agent performance

### ⚡ Real-Time Features

-   Socket.IO notifications
-   Live ticket updates
-   Internal ticket chat
-   Auto ticket assignment

------------------------------------------------------------------------

## 🏗️ Technology Stack

  Layer            Technology
  ---------------- -------------------
  Frontend         React
  Backend          Node.js + Express
  Database         MongoDB
  Authentication   JWT + OTP
  Realtime         Socket.IO
  Email            Nodemailer
  Uploads          Multer

------------------------------------------------------------------------

## 📂 Project Structure

``` text
frontend/
backend/
docs/
```

------------------------------------------------------------------------

## 🚀 Quick Start

``` bash
git clone <repository-url>

cd backend
npm install

cd ../frontend
npm install

npm run dev
```

------------------------------------------------------------------------

## 🔧 Environment Variables

``` env
PORT=
MONGO_URI=
JWT_SECRET=
SMTP_USER=
SMTP_PASS=
FRONTEND_URL=
```

------------------------------------------------------------------------

## 👤 User Roles

### Employee

-   Login via OTP
-   Create tickets
-   Track requests
-   Confirm resolution

### Support Agent

-   Manage assigned tickets
-   Update ticket status
-   Add notes
-   On-site verification

### Administrator

-   Manage users
-   Configure system
-   Analytics & reports
-   Bulk CSV import

------------------------------------------------------------------------

## 🔐 Authentication Flow

1.  Enter company email.
2.  Receive 6-digit OTP.
3.  Verify OTP.
4.  Receive JWT.
5.  Access portal.

------------------------------------------------------------------------

## 📡 Core API

``` http
POST /api/auth/send-otp
POST /api/auth/verify-otp

POST /api/tickets/create
GET  /api/tickets

GET  /api/dashboard/analytics
GET  /api/dashboard/reports
```

------------------------------------------------------------------------

## 📈 Roadmap

-   AI resolution suggestions
-   Mobile application
-   QR asset tracking
-   Microsoft Teams integration
-   Advanced knowledge base

------------------------------------------------------------------------

## 🤝 Contributing

1.  Fork the repository.
2.  Create a feature branch.
3.  Commit changes.
4.  Open a Pull Request.

------------------------------------------------------------------------

## 📚 Documentation

Additional documentation can be placed under:

``` text
docs/
├── API.md
├── AUTHENTICATION.md
├── DEPLOYMENT.md
├── SECURITY.md
├── CHANGELOG.md
└── ARCHITECTURE.md
```

------------------------------------------------------------------------

## 📄 License

This project is intended for internal organizational use unless
otherwise specified.
