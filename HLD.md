# High Level Design (HLD) Document
## LTMA – Leave & Timesheet Management Application

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [System Architecture Overview](#2-system-architecture-overview)
3. [Database Architecture (8 Databases)](#3-database-architecture-8-databases)
4. [API Gateway Design (Ocelot)](#4-api-gateway-design-ocelot)
5. [Microservices Breakdown](#5-microservices-breakdown)
6. [ASP.NET Core Project Structure (Per Solution)](#6-aspnet-core-project-structure-per-solution)
7. [Authentication & Authorization](#7-authentication--authorization)
8. [Employee Management](#8-employee-management)
9. [Leave Management Workflow](#9-leave-management-workflow)
10. [Holiday Calendar Management](#10-holiday-calendar-management)
11. [Timesheet Management](#11-timesheet-management)
12. [Attendance & QR System](#12-attendance--qr-system)
13. [Notification System](#13-notification-system)
14. [User Onboarding](#14-user-onboarding)
15. [Manager Assignment & Reassignment](#15-manager-assignment--reassignment)
16. [RabbitMQ Event Bus](#16-rabbitmq-event-bus)
17. [Audit Logging](#17-audit-logging)
18. [Security Architecture](#18-security-architecture)
19. [Non-Functional Requirements](#19-non-functional-requirements)
20. [Deployment Architecture](#20-deployment-architecture)

---

## 1. Executive Summary

The **Leave & Timesheet Management Application (LTMA)** is a cloud-native, microservices-based enterprise solution designed to automate and streamline employee leave management, timesheet tracking, attendance monitoring, and HR administrative workflows.

### Key Objectives

| Objective | Description |
|-----------|-------------|
| Automation | Eliminate manual leave approval and timesheet submission processes |
| Scalability | Independent scaling of each microservice based on load |
| Security | JWT-based authentication with Role-Based Access Control (RBAC) |
| Real-time | Live notifications via SignalR and asynchronous events via RabbitMQ |
| Auditability | Centralized immutable audit logging for compliance |
| Extensibility | Plug-and-play microservices architecture |

### Technology Stack

| Layer | Technology |
|-------|------------|
| Backend Framework | ASP.NET Core 8.0 Web API |
| API Gateway | Ocelot |
| Authentication | JWT (RS256), ASP.NET Core Identity |
| ORM | Entity Framework Core 8.0 |
| Databases | SQL Server 2022 (one per service) |
| Message Broker | RabbitMQ 3.x with MassTransit |
| Real-time | SignalR |
| QR Code | QRCoder NuGet Package |
| Email | MailKit / SendGrid |
| Containerization | Docker + Docker Compose |
| Orchestration | Kubernetes (AKS) |
| CI/CD | Azure DevOps / GitHub Actions |
| Logging | Serilog + ELK Stack |
| Monitoring | Prometheus + Grafana |

---

## 2. System Architecture Overview

### 2.1 Solutions Structure (8 Separate Solutions)

```
LTMA/
├── LTMA.Gateway.sln
│   └── LTMA.Gateway/                         ← ASP.NET Core Web API (Ocelot)
│       ├── ocelot.json
│       ├── Program.cs
│       └── appsettings.json
│
├── LTMA.Identity.Service.sln
│   └── LTMA.Identity.Service/                ← ASP.NET Core Web API
│       ├── Controllers/
│       ├── Services/
│       ├── Repositories/
│       ├── Models/
│       ├── DTOs/
│       ├── Data/
│       │   └── AuthDbContext.cs
│       └── Program.cs
│
├── LTMA.Employee.Service.sln
│   └── LTMA.Employee.Service/                ← ASP.NET Core Web API
│       ├── Controllers/
│       ├── Services/
│       ├── Repositories/
│       ├── Models/
│       ├── DTOs/
│       ├── Data/
│       │   └── EmployeeDbContext.cs
│       └── Program.cs
│
├── LTMA.Leave.Service.sln
│   └── LTMA.Leave.Service/                   ← ASP.NET Core Web API
│       ├── Controllers/
│       ├── Services/
│       ├── Repositories/
│       ├── Models/
│       ├── DTOs/
│       ├── Data/
│       │   └── LeaveDbContext.cs
│       └── Program.cs
│
├── LTMA.Holiday.Service.sln
│   └── LTMA.Holiday.Service/                 ← ASP.NET Core Web API
│       ├── Controllers/
│       ├── Services/
│       ├── Repositories/
│       ├── Models/
│       ├── DTOs/
│       ├── Data/
│       │   └── HolidayDbContext.cs
│       └── Program.cs
│
├── LTMA.Timesheet.Service.sln
│   └── LTMA.Timesheet.Service/               ← ASP.NET Core Web API
│       ├── Controllers/
│       ├── Services/
│       ├── Repositories/
│       ├── Models/
│       ├── DTOs/
│       ├── Data/
│       │   └── TimesheetDbContext.cs
│       └── Program.cs
│
├── LTMA.Attendance.Service.sln
│   └── LTMA.Attendance.Service/              ← ASP.NET Core Web API
│       ├── Controllers/
│       ├── Services/
│       ├── Repositories/
│       ├── Models/
│       ├── DTOs/
│       ├── Data/
│       │   └── AttendanceDbContext.cs
│       └── Program.cs
│
└── LTMA.Notification.Service.sln
    └── LTMA.Notification.Service/            ← ASP.NET Core Web API
        ├── Controllers/
        ├── Services/
        ├── Repositories/
        ├── Models/
        ├── DTOs/
        ├── Hubs/
        │   └── NotificationHub.cs
        ├── Data/
        │   └── NotificationDbContext.cs
        └── Program.cs
```

### 2.2 High-Level Architecture Diagram

```
                         ┌──────────────────────────────────────────────────┐
                         │              CLIENT APPLICATIONS                 │
                         │    Web App (React/Angular) | Mobile (Flutter)    │
                         └────────────────────┬─────────────────────────────┘
                                              │ HTTPS
                         ┌────────────────────▼─────────────────────────────┐
                         │           LTMA.Gateway (Ocelot)                  │
                         │   JWT Validation | Rate Limiting | Routing        │
                         │          Port: 5000                               │
                         └──┬───┬───┬───┬───┬───┬───┬──────────────────────┘
                            │   │   │   │   │   │   │
          ┌─────────────────┘   │   │   │   │   │   └──────────────────────┐
          │           ┌─────────┘   │   │   │   └──────────────┐           │
          │           │         ┌───┘   │   └───────────┐       │           │
          │           │         │       │               │       │           │
    ┌─────▼──┐  ┌─────▼──┐ ┌───▼───┐ ┌─▼─────┐ ┌─────▼──┐ ┌──▼────┐ ┌───▼────┐
    │Identity│  │Employee│ │ Leave │ │Holiday│ │Timesheet│ │Attend.│ │Notif. │
    │Service │  │Service │ │Service│ │Service│ │ Service │ │Service│ │Service│
    │  5001  │  │  5002  │ │ 5003  │ │ 5004  │ │  5005   │ │ 5006  │ │ 5007  │
    └────┬───┘  └────┬───┘ └───┬───┘ └───┬───┘ └────┬────┘ └───┬───┘ └───┬───┘
         │           │         │          │           │          │         │
    ┌────▼──┐  ┌─────▼──┐ ┌───▼───┐ ┌───▼───┐ ┌─────▼────┐ ┌──▼────┐    │
    │AuthDB │  │EmpDB   │ │LeaveDB│ │Holiday│ │Timesheet │ │Attend.│    │
    │       │  │        │ │       │ │  DB   │ │   DB     │ │  DB   │    │
    └───────┘  └────────┘ └───────┘ └───────┘ └──────────┘ └───────┘    │
                                                                     ┌────▼────┐
                         ┌───────────────────────────────────────────┤Notif.DB │
                         │                                            └────┬────┘
                    ┌────▼────────────────────────────────────────────────┐│
                    │              RabbitMQ Event Bus                     ││
                    │   leave.approved | timesheet.submitted | user.created│
                    └────┬────────────────────────────────────────────────┘│
                         │                                                  │
                    ┌────▼───┐                                    ┌────────▼─┐
                    │AuditDB │◄───All Services publish audit events│          │
                    │(Central│                                    │SignalR   │
                    │Audit)  │                                    │Hub       │
                    └────────┘                                    └──────────┘
```

---

## 3. Database Architecture (8 Databases)

### 3.1 Database Distribution

| # | Database | Service Owner | Purpose |
|---|----------|---------------|---------|
| 1 | **AuthDB** | Identity Service | Users, Roles, Permissions, Sessions, Password Reset Tokens |
| 2 | **EmployeeDB** | Employee Service | Employee Profiles, Departments, Designations, Manager Assignments |
| 3 | **LeaveDB** | Leave Service | Leave Types, Leave Requests, Leave Balances, Approval Workflows |
| 4 | **HolidayDB** | Holiday Service | Holiday Calendars, Global & Department-specific Holidays |
| 5 | **TimesheetDB** | Timesheet Service | Projects, Timesheet Entries, Approval Records |
| 6 | **AttendanceDB** | Attendance Service | QR Codes, Clock-in/out Records, Attendance Summaries |
| 7 | **NotificationDB** | Notification Service | Notification Templates, In-App Notifications, Email Logs |
| 8 | **AuditDB** | Shared (Central) | Immutable Audit Logs from all services |

### 3.2 Database Isolation Principle

Each microservice owns its database exclusively:

```
Identity Service  ──► AuthDB          (No other service reads this DB directly)
Employee Service  ──► EmployeeDB      (No other service reads this DB directly)
Leave Service     ──► LeaveDB         (No other service reads this DB directly)
Holiday Service   ──► HolidayDB       (No other service reads this DB directly)
Timesheet Service ──► TimesheetDB     (No other service reads this DB directly)
Attendance Service──► AttendanceDB    (No other service reads this DB directly)
Notification Svc  ──► NotificationDB  (No other service reads this DB directly)
All Services      ──► AuditDB         (Write-only via event bus / API)
```

> **Rule**: Cross-service data access is done via REST API calls or RabbitMQ events — never via direct database joins.

---

## 4. API Gateway Design (Ocelot)

### 4.1 Solution: LTMA.Gateway.sln

```
LTMA.Gateway.sln
└── LTMA.Gateway/
    ├── Program.cs
    ├── appsettings.json
    ├── appsettings.Development.json
    └── ocelot.json
```

### 4.2 Gateway Responsibilities

| Feature | Description |
|---------|-------------|
| **Routing** | Routes all client requests to correct downstream microservices |
| **JWT Validation** | Validates Bearer tokens before forwarding requests |
| **Rate Limiting** | Prevents abuse (configurable per route) |
| **Load Balancing** | Round-robin load balancing across service instances |
| **Request Aggregation** | Combines multiple service responses (future) |
| **Logging** | Logs all incoming requests |

### 4.3 Route Configuration (ocelot.json)

```json
{
  "Routes": [
    {
      "DownstreamPathTemplate": "/api/auth/{everything}",
      "DownstreamScheme": "https",
      "DownstreamHostAndPorts": [{ "Host": "identity-service", "Port": 5001 }],
      "UpstreamPathTemplate": "/api/auth/{everything}",
      "UpstreamHttpMethod": ["GET", "POST", "PUT", "DELETE"],
      "AuthenticationOptions": { "AuthenticationProviderKey": "Bearer" },
      "RateLimitOptions": { "EnableRateLimiting": true, "Period": "1m", "Limit": 60 }
    },
    {
      "DownstreamPathTemplate": "/api/employees/{everything}",
      "DownstreamScheme": "https",
      "DownstreamHostAndPorts": [{ "Host": "employee-service", "Port": 5002 }],
      "UpstreamPathTemplate": "/api/employees/{everything}",
      "UpstreamHttpMethod": ["GET", "POST", "PUT", "DELETE"],
      "AuthenticationOptions": { "AuthenticationProviderKey": "Bearer" }
    },
    {
      "DownstreamPathTemplate": "/api/leaves/{everything}",
      "DownstreamScheme": "https",
      "DownstreamHostAndPorts": [{ "Host": "leave-service", "Port": 5003 }],
      "UpstreamPathTemplate": "/api/leaves/{everything}",
      "UpstreamHttpMethod": ["GET", "POST", "PUT", "DELETE"],
      "AuthenticationOptions": { "AuthenticationProviderKey": "Bearer" }
    },
    {
      "DownstreamPathTemplate": "/api/holidays/{everything}",
      "DownstreamScheme": "https",
      "DownstreamHostAndPorts": [{ "Host": "holiday-service", "Port": 5004 }],
      "UpstreamPathTemplate": "/api/holidays/{everything}",
      "UpstreamHttpMethod": ["GET", "POST", "PUT", "DELETE"],
      "AuthenticationOptions": { "AuthenticationProviderKey": "Bearer" }
    },
    {
      "DownstreamPathTemplate": "/api/timesheets/{everything}",
      "DownstreamScheme": "https",
      "DownstreamHostAndPorts": [{ "Host": "timesheet-service", "Port": 5005 }],
      "UpstreamPathTemplate": "/api/timesheets/{everything}",
      "UpstreamHttpMethod": ["GET", "POST", "PUT", "DELETE"],
      "AuthenticationOptions": { "AuthenticationProviderKey": "Bearer" }
    },
    {
      "DownstreamPathTemplate": "/api/attendance/{everything}",
      "DownstreamScheme": "https",
      "DownstreamHostAndPorts": [{ "Host": "attendance-service", "Port": 5006 }],
      "UpstreamPathTemplate": "/api/attendance/{everything}",
      "UpstreamHttpMethod": ["GET", "POST", "PUT", "DELETE"],
      "AuthenticationOptions": { "AuthenticationProviderKey": "Bearer" }
    },
    {
      "DownstreamPathTemplate": "/api/notifications/{everything}",
      "DownstreamScheme": "https",
      "DownstreamHostAndPorts": [{ "Host": "notification-service", "Port": 5007 }],
      "UpstreamPathTemplate": "/api/notifications/{everything}",
      "UpstreamHttpMethod": ["GET", "POST", "PUT", "DELETE"],
      "AuthenticationOptions": { "AuthenticationProviderKey": "Bearer" }
    }
  ],
  "GlobalConfiguration": {
    "BaseUrl": "https://api.ltma.com"
  }
}
```

### 4.4 Port Allocation

| Service | Port |
|---------|------|
| API Gateway | 5000 |
| Identity Service | 5001 |
| Employee Service | 5002 |
| Leave Service | 5003 |
| Holiday Service | 5004 |
| Timesheet Service | 5005 |
| Attendance Service | 5006 |
| Notification Service | 5007 |

---

## 5. Microservices Breakdown

### 5.1 Service Responsibilities

| Service | Solution File | Database | Key Responsibilities |
|---------|--------------|----------|---------------------|
| **Identity Service** | LTMA.Identity.Service.sln | AuthDB | Registration, Login, JWT issuance, Role management, Password reset |
| **Employee Service** | LTMA.Employee.Service.sln | EmployeeDB | Employee CRUD, Department management, Manager assignment |
| **Leave Service** | LTMA.Leave.Service.sln | LeaveDB | Leave application, approval workflow, balance tracking |
| **Holiday Service** | LTMA.Holiday.Service.sln | HolidayDB | Holiday calendar, department-specific holidays |
| **Timesheet Service** | LTMA.Timesheet.Service.sln | TimesheetDB | Timesheet entry, project tracking, manager approval |
| **Attendance Service** | LTMA.Attendance.Service.sln | AttendanceDB | QR-based attendance, clock-in/out, attendance reports |
| **Notification Service** | LTMA.Notification.Service.sln | NotificationDB | Email/in-app notifications, SignalR real-time alerts |

### 5.2 Service Communication

```
Synchronous (REST via API Gateway):
  Client ──► Gateway ──► Service

Asynchronous (RabbitMQ Events):
  Service A ──[event]──► RabbitMQ ──► Service B (consumer)

Audit (Fire-and-Forget):
  Any Service ──[audit.event]──► RabbitMQ ──► AuditDB Writer
```

---

## 6. ASP.NET Core Project Structure (Per Solution)

Each service follows the same folder layout inside its single Web API project:

```
LTMA.<ServiceName>.Service/
├── Controllers/
│   └── <Entity>Controller.cs          ← API endpoints
├── Services/
│   ├── Interfaces/
│   │   └── I<Entity>Service.cs
│   └── <Entity>Service.cs             ← Business logic
├── Repositories/
│   ├── Interfaces/
│   │   └── I<Entity>Repository.cs
│   └── <Entity>Repository.cs          ← EF Core data access
├── Models/
│   └── <Entity>.cs                    ← Domain/entity models
├── DTOs/
│   ├── <Entity>RequestDto.cs
│   └── <Entity>ResponseDto.cs
├── Data/
│   └── <Service>DbContext.cs          ← EF Core DbContext
├── Migrations/
│   └── (Auto-generated EF migrations)
├── Events/
│   ├── Publishers/
│   │   └── <Event>Publisher.cs        ← RabbitMQ publishers
│   └── Consumers/
│       └── <Event>Consumer.cs         ← RabbitMQ consumers
├── Middleware/
│   └── ExceptionHandlingMiddleware.cs
├── Extensions/
│   └── ServiceCollectionExtensions.cs
├── Program.cs
├── appsettings.json
└── appsettings.Development.json
```

### 6.1 Identity Service Structure

```
LTMA.Identity.Service.sln
└── LTMA.Identity.Service/
    ├── Controllers/
    │   ├── AuthController.cs
    │   └── RoleController.cs
    ├── Services/
    │   ├── Interfaces/IAuthService.cs
    │   ├── Interfaces/IRoleService.cs
    │   ├── AuthService.cs
    │   └── RoleService.cs
    ├── Repositories/
    │   ├── Interfaces/IUserRepository.cs
    │   ├── Interfaces/IRoleRepository.cs
    │   ├── UserRepository.cs
    │   └── RoleRepository.cs
    ├── Models/
    │   ├── ApplicationUser.cs
    │   ├── ApplicationRole.cs
    │   └── RefreshToken.cs
    ├── DTOs/
    │   ├── LoginRequestDto.cs
    │   ├── LoginResponseDto.cs
    │   ├── RegisterRequestDto.cs
    │   └── TokenResponseDto.cs
    ├── Data/
    │   └── AuthDbContext.cs
    └── Program.cs
```

### 6.2 Employee Service Structure

```
LTMA.Employee.Service.sln
└── LTMA.Employee.Service/
    ├── Controllers/
    │   ├── EmployeeController.cs
    │   ├── DepartmentController.cs
    │   ├── DesignationController.cs
    │   └── ManagerController.cs
    ├── Services/
    │   ├── Interfaces/IEmployeeService.cs
    │   ├── Interfaces/IDepartmentService.cs
    │   ├── Interfaces/IManagerService.cs
    │   ├── EmployeeService.cs
    │   ├── DepartmentService.cs
    │   └── ManagerService.cs
    ├── Repositories/
    │   ├── Interfaces/IEmployeeRepository.cs
    │   ├── EmployeeRepository.cs
    │   └── DepartmentRepository.cs
    ├── Models/
    │   ├── Employee.cs
    │   ├── Department.cs
    │   ├── Designation.cs
    │   └── ManagerAssignment.cs
    ├── DTOs/
    │   ├── EmployeeRequestDto.cs
    │   ├── EmployeeResponseDto.cs
    │   └── ManagerAssignmentDto.cs
    ├── Data/
    │   └── EmployeeDbContext.cs
    └── Program.cs
```

---

## 7. Authentication & Authorization

### 7.1 Authentication Flow

```
1. User submits credentials (email + password)
         │
         ▼
2. Identity Service validates against AuthDB
         │
         ▼
3. BCrypt verifies password hash
         │
         ▼
4. JWT Access Token (RS256, 15 min) + Refresh Token (7 days) issued
         │
         ▼
5. Client stores tokens (HttpOnly cookie / localStorage)
         │
         ▼
6. Client sends JWT in Authorization: Bearer <token> header
         │
         ▼
7. Ocelot Gateway validates JWT signature & expiry
         │
         ▼
8. Request forwarded to downstream service with user claims
```

### 7.2 JWT Token Structure

```json
{
  "header": {
    "alg": "RS256",
    "typ": "JWT"
  },
  "payload": {
    "sub": "user-guid",
    "email": "john.doe@company.com",
    "role": "Employee",
    "department_id": "dept-guid",
    "employee_id": "emp-guid",
    "iat": 1700000000,
    "exp": 1700000900
  }
}
```

### 7.3 Roles & Permissions (RBAC)

| Role | Access Level | Permissions |
|------|-------------|-------------|
| **SuperAdmin** | Full system access | All operations across all services |
| **Admin** | HR administrative access | Manage employees, leave types, holidays, reports |
| **Manager** | Team management access | Approve leave/timesheets, scan QR, manage team |
| **Employee** | Self-service access | Apply leave, submit timesheets, view personal data |

### 7.4 Forced Password Reset (First Login)

```
Admin creates user account
        │
        ▼
System generates temporary password
        │
        ▼
Welcome email sent with temp password
        │
        ▼
User logs in with temp password
        │
        ▼
IsPasswordChangeRequired = true → Force redirect to Change Password page
        │
        ▼
User sets new password → IsPasswordChangeRequired = false
        │
        ▼
Normal application access granted
```

---

## 8. Employee Management

### 8.1 Employee Data Model (EmployeeDB)

| Entity | Key Attributes |
|--------|---------------|
| **Employee** | EmployeeId, UserId (from AuthDB), FirstName, LastName, Email, Phone, DOB, DOJ, DepartmentId, DesignationId, ManagerId, IsActive |
| **Department** | DepartmentId, Name, Description, HeadEmployeeId, IsActive |
| **Designation** | DesignationId, Title, Level, DepartmentId |
| **ManagerAssignment** | AssignmentId, EmployeeId, ManagerId, AssignedDate, UnassignedDate, IsActive |

### 8.2 Employee Onboarding Flow

```
Admin creates Employee record in Employee Service
          │
          ▼
Employee Service publishes: employee.created event
          │
          ▼
Identity Service consumes event → Creates user account in AuthDB
          │
          ▼
Notification Service consumes event → Sends welcome email with credentials
          │
          ▼
Employee logs in → Forced password reset
          │
          ▼
Employee completes profile
```

---

## 9. Leave Management Workflow

### 9.1 Leave Types

| Leave Type | Default Days | Carry Forward | Description |
|------------|-------------|---------------|-------------|
| Annual Leave | 18 | Yes (max 10) | Planned vacation |
| Sick Leave | 12 | No | Medical reasons |
| Casual Leave | 6 | No | Short personal work |
| Maternity Leave | 180 | No | New mother |
| Paternity Leave | 15 | No | New father |
| Compensatory Leave | As earned | Yes (max 5) | Working on holidays |

### 9.2 Leave Application Workflow

```
Employee applies for leave
          │
          ▼
System checks leave balance (LeaveDB)
          │
    ┌─────▼─────┐
    │ Sufficient │──No──► Error: Insufficient balance
    └─────┬─────┘
          │ Yes
          ▼
Leave request created with status: Pending
          │
          ▼
Manager receives notification (RabbitMQ → Notification Service)
          │
          ▼
Manager reviews request
          │
    ┌─────┴──────┐
    │            │
  Approve      Reject
    │            │
    ▼            ▼
Status:       Status:
Approved      Rejected
    │            │
    ▼            ▼
Leave balance updated    Notification to Employee
    │
    ▼
Notification to Employee
    │
    ▼
leave.approved event published → RabbitMQ
    │
    ▼
Attendance Service marks days as leave
```

### 9.3 Leave Balance Tracking

```
Annual allotment at year start
        │
        ▼
Deduct when leave approved
        │
        ▼
Credit when leave cancelled
        │
        ▼
Year-end carry forward calculation (per policy)
```

---

## 10. Holiday Calendar Management

### 10.1 Holiday Types

| Type | Scope | Description |
|------|-------|-------------|
| **National Holiday** | All employees | Republic Day, Independence Day, Diwali, etc. |
| **Regional Holiday** | Location-based | State-specific public holidays |
| **Department Holiday** | Department-specific | Custom non-working days for a team |
| **Optional Holiday** | Employee choice | Employee can choose from a list |

### 10.2 Holiday Calendar Structure (HolidayDB)

| Entity | Key Attributes |
|--------|---------------|
| **Holiday** | HolidayId, Name, Date, Type, Description, IsRecurring |
| **HolidayCalendar** | CalendarId, Year, DepartmentId (null = global), Holidays |
| **OptionalHoliday** | OptHolidayId, HolidayId, EmployeeId, TakenOn |

---

## 11. Timesheet Management

### 11.1 Timesheet Workflow

```
Employee fills daily timesheet entries
          │
          ▼
Entries linked to Projects/Tasks
          │
          ▼
Weekly timesheet submitted (status: Submitted)
          │
          ▼
Manager notified for review
          │
          ▼
Manager approves or rejects
          │
    ┌─────┴──────┐
    │            │
  Approve      Reject
    │            │
    ▼            ▼
Status:       Status: Rejected
Approved      + Comments
    │            │
    ▼            ▼
timesheet.approved   Employee re-submits
event published
```

### 11.2 Timesheet Structure (TimesheetDB)

| Entity | Key Attributes |
|--------|---------------|
| **Project** | ProjectId, Name, Code, ClientName, StartDate, EndDate, IsActive |
| **TimesheetEntry** | EntryId, EmployeeId, ProjectId, Date, HoursWorked, TaskDescription, Status |
| **TimesheetWeek** | WeekId, EmployeeId, WeekStartDate, WeekEndDate, TotalHours, Status, ManagerId |
| **TimesheetApproval** | ApprovalId, WeekId, ManagerId, Action, Comments, ActionDate |

---

## 12. Attendance & QR System

### 12.1 QR Code Attendance Flow

```
SYSTEM SETUP (Once per day or session):
    Admin/Manager generates QR Code for location
              │
              ▼
    QR Code contains: { LocationId, Date, ExpiryTime, DigitalSignature }
              │
              ▼
    QR stored in AttendanceDB with expiry

EMPLOYEE CLOCK-IN:
    Employee scans QR Code with mobile app
              │
              ▼
    App sends: { QRData, EmployeeId, Timestamp, GPSCoordinates }
              │
              ▼
    Attendance Service validates:
    ├── QR not expired
    ├── Digital signature valid
    ├── Employee not already clocked in
    └── GPS within allowed radius
              │
              ▼
    AttendanceRecord created (Status: ClockedIn)
              │
              ▼
    Notification: "Clock-in recorded at HH:MM"

EMPLOYEE CLOCK-OUT:
    Employee scans QR Code again OR manual clock-out
              │
              ▼
    AttendanceRecord updated with ClockOutTime
              │
              ▼
    Total hours calculated
              │
              ▼
    attendance.completed event published
```

### 12.2 Attendance Data Model (AttendanceDB)

| Entity | Key Attributes |
|--------|---------------|
| **QRCode** | QRCodeId, LocationId, GeneratedDate, ExpiryTime, DigitalSignature, GeneratedByManagerId, IsActive |
| **AttendanceRecord** | RecordId, EmployeeId, ManagerId, QRCodeId, ClockInTime, ClockOutTime, TotalHours, Status, GPSLat, GPSLong |
| **Location** | LocationId, Name, Address, GPSLat, GPSLong, AllowedRadius |
| **AttendanceSummary** | SummaryId, EmployeeId, Month, Year, PresentDays, AbsentDays, LeaveDays, OvertimeHours |

---

## 13. Notification System

### 13.1 Notification Channels

| Channel | Technology | Use Case |
|---------|-----------|----------|
| **In-App** | SignalR Hub | Real-time alerts in the application |
| **Email** | MailKit / SendGrid | Leave approvals, welcome emails, reminders |
| **Push** | Firebase (future) | Mobile push notifications |

### 13.2 Notification Triggers

| Event | Notification | Recipients |
|-------|-------------|-----------|
| Leave Applied | "Employee X applied for leave" | Manager |
| Leave Approved | "Your leave has been approved" | Employee |
| Leave Rejected | "Your leave has been rejected" | Employee |
| Timesheet Submitted | "Timesheet pending approval" | Manager |
| Timesheet Approved | "Timesheet approved" | Employee |
| New Employee Created | Welcome email with credentials | New Employee |
| QR Attendance Recorded | Clock-in/out confirmation | Employee |
| Password Reset | Reset link email | User |

### 13.3 Notification Architecture

```
Any Service publishes event to RabbitMQ
          │
          ▼
Notification Service consumes event
          │
          ▼
Lookup notification template from NotificationDB
          │
          ▼
┌─────────┴──────────┐
│                    │
▼                    ▼
SignalR Hub       Email Service
(In-App)          (MailKit)
│                    │
▼                    ▼
Log to            Log to
NotificationDB    NotificationDB
```

---

## 14. User Onboarding

### 14.1 Admin-Initiated Onboarding

```
Step 1: Admin creates employee in Employee Service
            ├── Personal details
            ├── Department assignment
            ├── Designation assignment
            └── Initial manager assignment

Step 2: employee.created event → RabbitMQ

Step 3: Identity Service creates user account
            ├── Generates system password
            ├── Sets IsPasswordChangeRequired = true
            └── Stores in AuthDB

Step 4: Notification Service sends welcome email
            ├── Employee name
            ├── Company email
            ├── Temporary password
            └── Login URL

Step 5: Employee first login
            ├── Authenticates with temp password
            ├── System detects IsPasswordChangeRequired = true
            └── Forced redirect to Password Change screen

Step 6: Employee sets new password
            └── IsPasswordChangeRequired = false

Step 7: Employee completes profile
            ├── Uploads profile picture
            ├── Adds personal details
            └── Emergency contacts
```

---

## 15. Manager Assignment & Reassignment

### 15.1 Manager Assignment Workflow

```
Admin assigns Manager to Employee
          │
          ▼
ManagerAssignment record created (IsActive = true)
          │
          ▼
manager.assigned event published → RabbitMQ
          │
          ▼
Notification Service notifies both parties

REASSIGNMENT:
Admin selects new manager
          │
          ▼
Current assignment: IsActive = false, UnassignedDate = today
          │
          ▼
New ManagerAssignment record created
          │
          ▼
manager.reassigned event published
          │
          ▼
Pending leave/timesheet requests transferred to new manager
          │
          ▼
Both old and new managers notified
```

### 15.2 Assignment Rules

| Rule | Description |
|------|-------------|
| One Manager at a time | Employee can have only one active manager |
| Manager can manage many | A manager can be assigned to multiple employees |
| Self-assignment prohibited | An employee cannot be their own manager |
| Circular assignment prohibited | A→B→A manager chain is not allowed |
| History preserved | All past assignments stored with dates |

---

## 16. RabbitMQ Event Bus

### 16.1 Events Catalog

| Exchange | Routing Key | Publisher | Consumers |
|----------|------------|-----------|-----------|
| employee | employee.created | Employee Service | Identity, Notification |
| employee | employee.updated | Employee Service | Notification |
| employee | manager.assigned | Employee Service | Notification, Leave, Timesheet |
| employee | manager.reassigned | Employee Service | Notification, Leave, Timesheet |
| auth | user.password.reset | Identity Service | Notification |
| leave | leave.applied | Leave Service | Notification |
| leave | leave.approved | Leave Service | Notification, Attendance |
| leave | leave.rejected | Leave Service | Notification |
| leave | leave.cancelled | Leave Service | Notification, Leave (balance) |
| timesheet | timesheet.submitted | Timesheet Service | Notification |
| timesheet | timesheet.approved | Timesheet Service | Notification |
| timesheet | timesheet.rejected | Timesheet Service | Notification |
| attendance | attendance.recorded | Attendance Service | Notification |
| audit | audit.log | All Services | Audit Service |

### 16.2 Event Message Structure

```json
{
  "eventId": "uuid",
  "eventType": "leave.approved",
  "timestamp": "2024-01-15T10:30:00Z",
  "correlationId": "request-uuid",
  "source": "LeaveService",
  "version": "1.0",
  "payload": {
    "leaveRequestId": "lr-uuid",
    "employeeId": "emp-uuid",
    "managerId": "mgr-uuid",
    "leaveType": "Annual",
    "startDate": "2024-01-20",
    "endDate": "2024-01-22",
    "approvedAt": "2024-01-15T10:29:00Z"
  }
}
```

---

## 17. Audit Logging

### 17.1 AuditDB Structure

Every service publishes an `audit.log` event to RabbitMQ. A dedicated Audit Writer service (or the Notification Service) persists these to AuditDB.

| Field | Description |
|-------|-------------|
| AuditId | Unique GUID |
| Service | Source microservice name |
| Action | CREATE / UPDATE / DELETE / LOGIN / LOGOUT |
| EntityType | Table/entity affected |
| EntityId | ID of the affected record |
| UserId | User who performed the action |
| OldValues | JSON snapshot of old state |
| NewValues | JSON snapshot of new state |
| IPAddress | Client IP address |
| UserAgent | Browser/client info |
| Timestamp | UTC timestamp |

### 17.2 Audit Principles

- **Immutable**: No UPDATE or DELETE on AuditDB
- **Centralized**: All 7 services write to the same AuditDB
- **Async**: Written via RabbitMQ event (does not block business operations)
- **Searchable**: Indexed by UserId, EntityType, and Timestamp

---

## 18. Security Architecture

### 18.1 Security Layers

| Layer | Measure |
|-------|---------|
| Transport | HTTPS/TLS 1.3 everywhere |
| Authentication | JWT RS256 tokens |
| Authorization | Role-based (RBAC) + Policy-based |
| Password Storage | BCrypt with salt (cost factor 12) |
| API Gateway | JWT validation before forwarding |
| Input Validation | FluentValidation on all DTOs |
| SQL Injection | EF Core parameterized queries |
| CORS | Whitelist allowed origins only |
| Rate Limiting | Per-route limits in Ocelot |
| Secrets | Azure Key Vault / Environment variables |

### 18.2 JWT Security

| Property | Value |
|----------|-------|
| Algorithm | RS256 (asymmetric) |
| Access Token Expiry | 15 minutes |
| Refresh Token Expiry | 7 days |
| Token Rotation | Refresh token rotated on every use |
| Revocation | Refresh token blacklist in AuthDB |

---

## 19. Non-Functional Requirements

### 19.1 Performance

| Metric | Target |
|--------|--------|
| API Response Time (P95) | < 200 ms |
| API Response Time (P99) | < 500 ms |
| Throughput | 1,000 requests/second |
| Database Query Time | < 50 ms for indexed queries |
| QR Code Generation | < 100 ms |
| Notification Delivery | < 5 seconds end-to-end |

### 19.2 Availability

| Requirement | Target |
|-------------|--------|
| System Uptime | 99.9% (8.7 hours downtime/year) |
| RTO (Recovery Time Objective) | < 1 hour |
| RPO (Recovery Point Objective) | < 15 minutes |
| Database Backups | Daily full + hourly incremental |

### 19.3 Scalability

| Component | Scaling Strategy |
|-----------|-----------------|
| Microservices | Horizontal pod autoscaling (HPA) |
| Database | Read replicas for reporting queries |
| RabbitMQ | Clustered deployment with mirrored queues |
| API Gateway | Multiple gateway instances behind load balancer |

### 19.4 Maintainability

- Clean code principles (SOLID)
- Unit test coverage ≥ 80%
- Integration tests for all API endpoints
- Comprehensive Swagger/OpenAPI documentation
- Serilog structured logging with correlation IDs

---

## 20. Deployment Architecture

### 20.1 Container Deployment (Docker Compose)

```yaml
version: '3.8'
services:
  gateway:
    image: ltma/gateway:latest
    ports: ["5000:5000"]
    depends_on: [identity-service, employee-service]

  identity-service:
    image: ltma/identity-service:latest
    ports: ["5001:5001"]
    environment:
      - ConnectionStrings__AuthDB=Server=sql-auth;Database=AuthDB;...

  employee-service:
    image: ltma/employee-service:latest
    ports: ["5002:5002"]
    environment:
      - ConnectionStrings__EmployeeDB=Server=sql-emp;Database=EmployeeDB;...

  # ... other services

  sql-auth:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment:
      - ACCEPT_EULA=Y
      - SA_PASSWORD=<password>

  rabbitmq:
    image: rabbitmq:3-management
    ports: ["5672:5672", "15672:15672"]
```

### 20.2 Kubernetes Architecture (Production)

```
Azure Kubernetes Service (AKS)
├── Namespace: ltma-prod
│   ├── Deployment: gateway (2 replicas)
│   ├── Deployment: identity-service (2 replicas)
│   ├── Deployment: employee-service (2 replicas)
│   ├── Deployment: leave-service (2 replicas)
│   ├── Deployment: holiday-service (1 replica)
│   ├── Deployment: timesheet-service (2 replicas)
│   ├── Deployment: attendance-service (2 replicas)
│   └── Deployment: notification-service (2 replicas)
│
├── Azure SQL Database (Managed)
│   ├── AuthDB
│   ├── EmployeeDB
│   ├── LeaveDB
│   ├── HolidayDB
│   ├── TimesheetDB
│   ├── AttendanceDB
│   ├── NotificationDB
│   └── AuditDB
│
├── Azure Service Bus (or RabbitMQ on AKS)
├── Azure Key Vault (secrets)
├── Azure Container Registry (images)
└── Azure Application Insights (monitoring)
```

### 20.3 CI/CD Pipeline

```
Developer pushes code
        │
        ▼
GitHub Actions / Azure DevOps
├── Run unit tests
├── Run integration tests
├── Build Docker image
├── Push to Azure Container Registry
├── Deploy to Staging (AKS)
├── Run smoke tests
└── Deploy to Production (AKS) [manual approval]
```

---

*Document Version: 2.0*
*Last Updated: March 2024*
*Prepared by: LTMA Architecture Team*
