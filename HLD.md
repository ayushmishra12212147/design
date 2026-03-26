# High Level Design (HLD) Document
# Leave & Timesheet Management Application (LTMA)

**Version:** 1.0  
**Date:** 2026-03-26  
**Status:** Draft  

---

## Table of Contents

1. [Executive Summary & Overview](#1-executive-summary--overview)
2. [System Architecture](#2-system-architecture)
3. [Microservices Architecture](#3-microservices-architecture)
4. [API Gateway Design](#4-api-gateway-design)
5. [Authentication & Authorization](#5-authentication--authorization)
6. [Notification System](#6-notification-system)
7. [QR Code System](#7-qr-code-system)
8. [User Onboarding](#8-user-onboarding)
9. [Leave Management Workflow](#9-leave-management-workflow)
10. [Timesheet Workflow](#10-timesheet-workflow)
11. [Manager Assignment & Reassignment](#11-manager-assignment--reassignment)
12. [Data Storage Strategy](#12-data-storage-strategy)
13. [Non-Functional Requirements](#13-non-functional-requirements)

---

## 1. Executive Summary & Overview

### 1.1 Project Overview

The **Leave & Timesheet Management Application (LTMA)** is an enterprise-grade, cloud-native web application designed to streamline and automate the management of employee leave requests, timesheet tracking, and attendance monitoring within an organization. LTMA replaces manual, error-prone processes with a robust digital platform that provides real-time visibility into workforce availability and productivity.

### 1.2 Scope

LTMA covers the following functional domains:

| Domain | Description |
|--------|-------------|
| Identity & Access Management | User accounts, roles, authentication, authorization |
| Leave Management | Leave requests, approvals, balances, holiday calendars |
| Timesheet Management | Time entry, weekly submissions, project-based tracking |
| Attendance Management | QR-based clock-in/out, attendance records |
| Notifications | Email alerts, in-app notifications, event-driven messaging |

### 1.3 Objectives

- **Automate** leave and timesheet approval workflows with configurable multi-level approval chains
- **Digitize** attendance tracking using QR code-based clock-in/clock-out
- **Provide** real-time notifications via email and in-app messaging
- **Enable** HR administrators to manage the full employee lifecycle
- **Ensure** data integrity through event-driven microservices architecture
- **Deliver** a scalable, maintainable solution using modern .NET microservices patterns

### 1.4 Technology Stack Summary

| Layer | Technology |
|-------|-----------|
| Backend Framework | ASP.NET Core 8.0 (Web API) |
| API Gateway | Ocelot / YARP |
| Service Communication | RabbitMQ (async), HTTP/gRPC (sync) |
| Database | Microsoft SQL Server (per service) |
| ORM | Entity Framework Core 8.0 |
| Authentication | JWT (RS256), ASP.NET Core Identity |
| Real-time Notifications | SignalR |
| Email | MailKit / SMTP |
| QR Code | QRCoder library with RSA signature |
| Containerization | Docker / Docker Compose |
| Orchestration | Kubernetes (optional production) |
| Front-end | React.js / Angular (SPA) |
| Monitoring | Serilog, Application Insights |

### 1.5 Key Features and Capabilities

- Role-based access control (Employee, Manager, HR Admin)
- Multi-level leave approval (Manager → HR for requests > 5 days)
- QR code-based attendance with RSA signature validation
- Event-driven notification system via RabbitMQ
- Real-time in-app notifications via SignalR
- Auto-approval for timesheets after 48 hours (configurable)
- Manager assignment and reassignment workflows
- Carry-forward leave balance logic
- Weekly timesheet aggregation and submission
- Forced password reset on first login
- Account lockout after 5 failed login attempts
- JWT token refresh mechanism (8h access / 7d refresh)

---

## 2. System Architecture

### 2.1 High-Level Architecture Diagram

```
+--------------------------------------------------------------------------------------------------+
|                                          CLIENT TIER                                             |
|                                                                                                  |
|   +-------------------+        +-------------------+        +-------------------+               |
|   |   Web Browser     |        |   Mobile Browser  |        |   Admin Portal    |               |
|   |  (React/Angular)  |        |  (Responsive SPA) |        |  (HR Dashboard)   |               |
|   +--------+----------+        +--------+----------+        +--------+----------+               |
|            |                            |                            |                           |
+------------|----------------------------|----------------------------|--------------------------+
             |                            |                            |
             +----------------------------+----------------------------+
                                          |
                                    HTTPS/TLS 1.2+
                                          |
+------------------------------------------v-------------------------------------------------------+
|                                     GATEWAY TIER                                                 |
|                                                                                                  |
|   +-------------------------------------------------------------------------------------------+  |
|   |                          API Gateway (Ocelot / YARP)                                     |  |
|   |                                                                                           |  |
|   |  +-----------------+  +------------------+  +----------------+  +--------------------+  |  |
|   |  | JWT Validation  |  | Rate Limiting    |  | Load Balancing |  | Request Aggregation|  |  |
|   |  | (RS256)         |  | (100 req/min)    |  | (Round Robin)  |  | (Aggregated Calls) |  |  |
|   |  +-----------------+  +------------------+  +----------------+  +--------------------+  |  |
|   +-------------------------------------------------------------------------------------------+  |
|                                                                                                  |
+------------------------------------------+-------------------------------------------------------+
                                           |
              +----------------------------+-----------------------------+
              |                            |                             |
+-------------|--+           +-------------|--+           +-------------|--+
|  SERVICE TIER  |           |  SERVICE TIER  |           |  SERVICE TIER  |
|                |           |                |           |                |
| +-----------+  |           | +-----------+  |           | +-----------+  |
| | Identity  |  |           | |  Leave    |  |           | | Timesheet |  |
| | Service   |  |           | | Service   |  |           | | Service   |  |
| +-----------+  |           | +-----------+  |           | +-----------+  |
|       |        |           |       |        |           |       |        |
| +-----------+  |           | +-----------+  |           | +-----------+  |
| | Identity  |  |           | |  Leave    |  |           | | Timesheet |  |
| |    DB     |  |           | |    DB     |  |           | |    DB     |  |
| +-----------+  |           | +-----------+  |           | +-----------+  |
+----------------+           +----------------+           +----------------+
              |                            |                             |
+-------------|--+           +-------------|--+           +-------------|--+
|  SERVICE TIER  |           |  SERVICE TIER  |           |  MESSAGING     |
|                |           |                |           |                |
| +-----------+  |           | +-----------+  |           | +-----------+  |
| |Attendance |  |           |Notification|  |           | | RabbitMQ  |  |
| | Service   |  |           | | Service   |  |           | | Event Bus |  |
| +-----------+  |           | +-----------+  |           | +-----------+  |
|       |        |           |       |        |           |                |
| +-----------+  |           | +-----------+  |           | +-----------+  |
| |Attendance |  |           |Notification|  |           | | SignalR   |  |
| |    DB     |  |           | |    DB     |  |           | |   Hub     |  |
| +-----------+  |           | +-----------+  |           | +-----------+  |
+----------------+           +----------------+           +----------------+
```

### 2.2 System Components and Interactions

| Component | Responsibility | Communicates With |
|-----------|---------------|-------------------|
| API Gateway | Routing, auth validation, rate limiting | All microservices |
| Identity Service | User management, authentication, JWT issuance | All services (token validation) |
| Leave Service | Leave requests, balances, approvals | Identity, Notification (via RabbitMQ) |
| Timesheet Service | Time entries, weekly submissions, approvals | Identity, Notification (via RabbitMQ) |
| Attendance Service | QR-based clock-in/out, attendance records | Identity, Notification (via RabbitMQ) |
| Notification Service | Email, in-app, template management | All services (event subscriber) |
| RabbitMQ | Async event bus | All services |
| SignalR Hub | Real-time WebSocket connections | Notification Service, Clients |
| SQL Server (x5) | Persistent data storage | Each service owns its DB |

### 2.3 Deployment Topology

```
+-------------------------------------------------------+
|                   Production Environment              |
|                                                       |
|  +------------------+    +------------------+        |
|  |  Load Balancer   |    |  SSL Termination  |        |
|  |  (Nginx/HAProxy) |    |  (Let's Encrypt)  |        |
|  +--------+---------+    +------------------+        |
|           |                                           |
|  +--------v------------------------------------+      |
|  |          Docker Swarm / Kubernetes           |      |
|  |                                              |      |
|  |  +----------+  +----------+  +----------+  |      |
|  |  | Identity |  |  Leave   |  |Timesheet |  |      |
|  |  | Service  |  | Service  |  | Service  |  |      |
|  |  | (2 pods) |  | (2 pods) |  | (2 pods) |  |      |
|  |  +----------+  +----------+  +----------+  |      |
|  |                                              |      |
|  |  +----------+  +----------+  +----------+  |      |
|  |  |Attendance|  |Notif.    |  |API       |  |      |
|  |  | Service  |  |Service   |  |Gateway   |  |      |
|  |  | (2 pods) |  | (2 pods) |  | (2 pods) |  |      |
|  |  +----------+  +----------+  +----------+  |      |
|  |                                              |      |
|  |  +----------+  +----------+  +----------+  |      |
|  |  | RabbitMQ |  | SQL Svr  |  | SignalR  |  |      |
|  |  | Cluster  |  | (5 DBs)  |  | Hub      |  |      |
|  |  +----------+  +----------+  +----------+  |      |
|  +----------------------------------------------+     |
+-------------------------------------------------------+
```

### 2.4 Component Relationships

```
Client SPA
    |
    v
API Gateway -----> JWT Validation -----> Identity Service
    |                                          |
    +-----------> Leave Service               |
    |                  |                       |
    +-----------> Timesheet Service           |
    |                  |                       |
    +-----------> Attendance Service          |
    |                  |                       |
    +-----------> Notification Service        |
                       |                       |
                  RabbitMQ <------ All Services publish events
                       |
              Notification Service subscribes
                       |
              +--------+--------+
              |                 |
          MailKit           SignalR Hub
          (SMTP)          (WebSocket)
```

---

## 3. Microservices Architecture

### 3.1 Service Boundaries

#### 3.1.1 Identity Service

**Purpose:** Central authority for authentication, user management, and access control.

**Responsibilities:**
- User account creation, modification, and deactivation
- Password hashing and management (BCrypt)
- JWT access token and refresh token issuance
- Role assignment and permission management
- Manager-to-employee assignment and reassignment
- First login forced password reset
- Account lockout management
- Audit logging for authentication events

**API Prefix:** `/api/v1/auth`, `/api/v1/users`, `/api/v1/roles`

**Database:** `ltma_identity_db`

---

#### 3.1.2 Leave Service

**Purpose:** Manages the complete leave lifecycle from request to approval.

**Responsibilities:**
- Leave type configuration (Annual, Sick, Maternity, etc.)
- Leave request creation, modification, and cancellation
- Multi-level approval routing (Manager → HR Admin for > 5 days)
- Leave balance management and accrual
- Holiday and weekend exclusion logic
- Half-day leave support
- Carry-forward calculations at year-end
- Leave balance queries and reporting

**API Prefix:** `/api/v1/leaves`, `/api/v1/leave-types`, `/api/v1/leave-balances`

**Database:** `ltma_leave_db`

---

#### 3.1.3 Timesheet Service

**Purpose:** Tracks project-based work hours and manages weekly submission workflows.

**Responsibilities:**
- Daily timesheet entry creation and modification
- Project and task categorization
- Weekly timesheet aggregation and submission
- Manager approval and rejection of weekly timesheets
- Auto-approval after configurable timeout (default 48 hours)
- Validation enforcement (minimum 8 hours/day, max 12 hours/day)
- Timesheet lock post-approval

**API Prefix:** `/api/v1/timesheets`, `/api/v1/projects`

**Database:** `ltma_timesheet_db`

---

#### 3.1.4 Attendance Service

**Purpose:** Tracks employee attendance via QR code-based clock-in and clock-out.

**Responsibilities:**
- Daily QR code generation for each employee
- RSA signature-based QR payload creation and validation
- Clock-in and clock-out QR scanning by managers
- Attendance record creation and tracking
- Total hours calculation per day
- QR scan log maintenance
- Attendance reporting and anomaly detection

**API Prefix:** `/api/v1/attendance`, `/api/v1/qr`

**Database:** `ltma_attendance_db`

---

#### 3.1.5 Notification Service

**Purpose:** Handles all outbound communication through email and in-app channels.

**Responsibilities:**
- Email delivery via MailKit/SMTP with retry logic
- In-app notification management and delivery via SignalR
- Notification template management with dynamic placeholders
- RabbitMQ event consumption and routing to notification channels
- Notification read/unread status tracking
- Email delivery logging and failure tracking

**API Prefix:** `/api/v1/notifications`, `/api/v1/notification-templates`

**Database:** `ltma_notification_db`

---

### 3.2 Service Communication Patterns

```
+---------------------------------------------+
|       Communication Pattern Summary          |
+---------------------------------------------+

SYNCHRONOUS (HTTP/gRPC):
  Client --> API Gateway --> Microservice
  Microservice --> Microservice (when response needed immediately)

ASYNCHRONOUS (RabbitMQ Events):
  Leave Service    --[leave.approved]--> Notification Service
  Leave Service    --[leave.rejected]--> Notification Service
  Leave Service    --[leave.cancelled]--> Notification Service
  Timesheet Service--[timesheet.submitted]--> Notification Service
  Timesheet Service--[timesheet.approved]--> Notification Service
  Timesheet Service--[timesheet.rejected]--> Notification Service
  Identity Service --[user.created]--> Notification Service
  Identity Service --[user.manager-reassigned]--> Notification Service
  Attendance Service--[attendance.clockin]--> Notification Service
  Attendance Service--[attendance.clockout]--> Notification Service
  Attendance Service--[attendance.qr-scanned]--> Notification Service
```

### 3.3 Database Per Service Strategy

Each microservice owns its dedicated SQL Server database, ensuring:
- **Loose coupling** between services
- **Independent schema evolution** without cross-service impact
- **Failure isolation** — one DB going down does not affect others
- **Scalability** — each DB can be scaled independently

```
+-------------------+    +-------------------+
| Identity Service  |    |   Leave Service   |
+-------------------+    +-------------------+
         |                        |
         v                        v
  ltma_identity_db          ltma_leave_db

+-------------------+    +-------------------+
| Timesheet Service |    |Attendance Service |
+-------------------+    +-------------------+
         |                        |
         v                        v
  ltma_timesheet_db        ltma_attendance_db

+-------------------+
|Notification Service|
+-------------------+
         |
         v
  ltma_notification_db
```

### 3.4 Service Responsibilities Matrix

| Responsibility | Identity | Leave | Timesheet | Attendance | Notification |
|---------------|----------|-------|-----------|------------|--------------|
| User Management | ✅ | ❌ | ❌ | ❌ | ❌ |
| Authentication | ✅ | ❌ | ❌ | ❌ | ❌ |
| Role Management | ✅ | ❌ | ❌ | ❌ | ❌ |
| Leave Requests | ❌ | ✅ | ❌ | ❌ | ❌ |
| Leave Balances | ❌ | ✅ | ❌ | ❌ | ❌ |
| Timesheet Entries | ❌ | ❌ | ✅ | ❌ | ❌ |
| Project Management | ❌ | ❌ | ✅ | ❌ | ❌ |
| QR Generation | ❌ | ❌ | ❌ | ✅ | ❌ |
| Attendance Tracking | ❌ | ❌ | ❌ | ✅ | ❌ |
| Email Sending | ❌ | ❌ | ❌ | ❌ | ✅ |
| In-App Notifications | ❌ | ❌ | ❌ | ❌ | ✅ |
| Event Publishing | ✅ | ✅ | ✅ | ✅ | ❌ |
| Event Consuming | ❌ | ❌ | ❌ | ❌ | ✅ |

---

## 4. API Gateway Design

### 4.1 Gateway Technology Choice

The system uses **Ocelot** (or **YARP** as an alternative) as the API Gateway. The gateway sits as the single entry point for all client requests and provides centralized cross-cutting concerns.

```
+-----------------------------------------------------------+
|                       API Gateway                         |
|                   (Ocelot / YARP)                         |
|                                                           |
|  Incoming Request                                         |
|       |                                                   |
|       v                                                   |
|  +-------------+     +--------------+                    |
|  | TLS/HTTPS   |---->| JWT Token    |                    |
|  | Termination |     | Validation   |                    |
|  +-------------+     +------+-------+                    |
|                             |                             |
|                      +------v-------+                    |
|                      | Rate Limiter |                    |
|                      | (100/min)    |                    |
|                      +------+-------+                    |
|                             |                             |
|                    +--------v---------+                  |
|                    | Route Matching   |                  |
|                    | & Transformation |                  |
|                    +--------+---------+                  |
|                             |                             |
|          +------------------+------------------+         |
|          |          |           |              |         |
|     Identity    Leave Svc  Timesheet       Attendance   |
|     Service      (8002)    Service (8003)   (8004)      |
|      (8001)                                  Notif.     |
|                                             (8005)      |
+-----------------------------------------------------------+
```

### 4.2 Rate Limiting Strategy

| Level | Limit | Action on Exceeded |
|-------|-------|--------------------|
| Per User (JWT sub) | 100 requests/minute | HTTP 429 Too Many Requests |
| Per IP Address | 200 requests/minute | HTTP 429 Too Many Requests |
| Authentication endpoints | 10 requests/minute | HTTP 429 with Retry-After header |
| Global (entire gateway) | 10,000 requests/minute | HTTP 503 Service Unavailable |

### 4.3 JWT Validation at Gateway

The gateway validates JWT tokens before forwarding to any downstream service:

```
Incoming Request with Bearer Token
           |
           v
   Extract Authorization Header
           |
           v
   Validate Token Signature (RS256)
   using Public Key from Identity Service
           |
      +----+----+
      |         |
   Invalid    Valid
      |         |
      v         v
  HTTP 401  Extract Claims
            (sub, role, email)
                 |
                 v
            Forward Request
            with Claims Headers
            to Downstream Service
```

### 4.4 Request Aggregation Capabilities

The gateway supports aggregating multiple downstream service calls into a single response:

| Aggregation | Services Called | Use Case |
|-------------|----------------|----------|
| Dashboard Summary | Identity + Leave + Timesheet + Attendance | Employee dashboard load |
| Manager Overview | Leave + Timesheet + Identity | Manager approval dashboard |

### 4.5 Route Mapping Table

| Client Route | Gateway Route | Downstream Service | Port |
|-------------|---------------|--------------------|------|
| `/api/v1/auth/**` | `/api/v1/auth/**` | Identity Service | 8001 |
| `/api/v1/users/**` | `/api/v1/users/**` | Identity Service | 8001 |
| `/api/v1/roles/**` | `/api/v1/roles/**` | Identity Service | 8001 |
| `/api/v1/leaves/**` | `/api/v1/leaves/**` | Leave Service | 8002 |
| `/api/v1/leave-types/**` | `/api/v1/leave-types/**` | Leave Service | 8002 |
| `/api/v1/leave-balances/**` | `/api/v1/leave-balances/**` | Leave Service | 8002 |
| `/api/v1/timesheets/**` | `/api/v1/timesheets/**` | Timesheet Service | 8003 |
| `/api/v1/projects/**` | `/api/v1/projects/**` | Timesheet Service | 8003 |
| `/api/v1/attendance/**` | `/api/v1/attendance/**` | Attendance Service | 8004 |
| `/api/v1/qr/**` | `/api/v1/qr/**` | Attendance Service | 8004 |
| `/api/v1/notifications/**` | `/api/v1/notifications/**` | Notification Service | 8005 |
| `/hubs/notifications` | `/hubs/notifications` | Notification Service | 8005 |

### 4.6 Error Handling Strategy

| Scenario | HTTP Status | Response Body |
|----------|-------------|---------------|
| Invalid/missing JWT | 401 Unauthorized | RFC 7807 Problem Details |
| Insufficient permissions | 403 Forbidden | RFC 7807 Problem Details |
| Rate limit exceeded | 429 Too Many Requests | `Retry-After` header included |
| Downstream service unavailable | 503 Service Unavailable | Circuit breaker message |
| Downstream timeout | 504 Gateway Timeout | Timeout message |
| Route not found | 404 Not Found | RFC 7807 Problem Details |

---

## 5. Authentication & Authorization

### 5.1 JWT Token Structure

**Access Token (8 hours TTL):**

```
Header:
{
  "alg": "RS256",
  "typ": "JWT",
  "kid": "ltma-signing-key-v1"
}

Payload:
{
  "sub": "user-uuid",
  "email": "user@company.com",
  "name": "John Doe",
  "role": "Employee",
  "managerId": "manager-uuid",
  "departmentId": "dept-uuid",
  "iat": 1711430122,
  "exp": 1711458922,   // 8 hours
  "iss": "ltma-identity-service",
  "aud": "ltma-api"
}

Signature: RS256(base64UrlEncode(header) + "." + base64UrlEncode(payload), privateKey)
```

**Refresh Token (7 days TTL):**
- Opaque random token (256-bit CSPRNG)
- Stored hashed in `ltma_identity_db.RefreshTokens` table
- Single-use (rotated on each use)
- Invalidated on password change or logout

### 5.2 Token Refresh Mechanism

```
Client has expired Access Token + valid Refresh Token
                |
                v
        POST /api/v1/auth/refresh
        Body: { refreshToken: "..." }
                |
                v
      Validate Refresh Token in DB
      (exists, not revoked, not expired)
                |
           +----+----+
           |         |
         Invalid   Valid
           |         |
           v         v
       HTTP 401   Revoke old Refresh Token
                  Generate new Access Token (8h)
                  Generate new Refresh Token (7d)
                  Store new Refresh Token in DB
                       |
                       v
                  Return new token pair
                  HTTP 200 with tokens
```

### 5.3 Role-Based Access Control (RBAC)

**Roles:**

| Role | Code | Description |
|------|------|-------------|
| Employee | `EMPLOYEE` | Standard staff member |
| Manager | `MANAGER` | Team lead with approval rights |
| HR Admin | `HR_ADMIN` | Full administrative access |

### 5.4 Permission Matrix by Role

| Feature | Employee | Manager | HR Admin |
|---------|----------|---------|----------|
| View own profile | ✅ | ✅ | ✅ |
| Edit own profile | ✅ | ✅ | ✅ |
| View all users | ❌ | ❌ | ✅ |
| Create users | ❌ | ❌ | ✅ |
| Deactivate users | ❌ | ❌ | ✅ |
| Assign roles | ❌ | ❌ | ✅ |
| Assign managers | ❌ | ❌ | ✅ |
| Submit leave request | ✅ | ✅ | ✅ |
| Cancel own leave | ✅ | ✅ | ✅ |
| Approve/reject leave (team) | ❌ | ✅ | ✅ |
| View team leave requests | ❌ | ✅ | ✅ |
| View all leave requests | ❌ | ❌ | ✅ |
| Configure leave types | ❌ | ❌ | ✅ |
| Submit timesheet | ✅ | ✅ | ✅ |
| Approve/reject timesheet (team) | ❌ | ✅ | ✅ |
| View team timesheets | ❌ | ✅ | ✅ |
| View all timesheets | ❌ | ❌ | ✅ |
| Manage projects | ❌ | ❌ | ✅ |
| Generate own QR code | ✅ | ✅ | ✅ |
| Scan QR codes (attendance) | ❌ | ✅ | ✅ |
| View own attendance | ✅ | ✅ | ✅ |
| View team attendance | ❌ | ✅ | ✅ |
| View all attendance | ❌ | ❌ | ✅ |
| Manage notification templates | ❌ | ❌ | ✅ |
| View own notifications | ✅ | ✅ | ✅ |

### 5.5 Session Management

- Access tokens are short-lived (8 hours) and stateless
- Refresh tokens are stored in the database and can be revoked server-side
- All active refresh tokens are invalidated on:
  - Password change
  - Account deactivation
  - Explicit logout
  - Security breach detection
- Maximum 5 concurrent refresh tokens per user (oldest revoked when limit exceeded)

### 5.6 Account Lockout Mechanism

```
Failed Login Attempt
        |
        v
Increment FailedLoginAttempts counter
        |
        v
Is FailedLoginAttempts >= 5?
        |
   +----+----+
   |         |
  Yes        No
   |         |
   v         v
Lock Account  Continue
(LockoutEnd = (FailedAttempts
Now + 15min)  stored in DB)
   |
   v
Return HTTP 401 with
lockout expiry time
   |
   v
[After 15 minutes]
LockoutEnd expires
Account auto-unlocks
   |
   v
Reset FailedLoginAttempts = 0
on next successful login
```

---

## 6. Notification System

### 6.1 RabbitMQ Event Bus Architecture

```
+----------------------------------------------------------+
|                   RabbitMQ Event Bus                      |
|                                                           |
|  Exchange: ltma.events (Topic Exchange)                   |
|                                                           |
|  Routing Keys:                                            |
|    leave.approved       --> Queue: notification.leave     |
|    leave.rejected       --> Queue: notification.leave     |
|    leave.cancelled      --> Queue: notification.leave     |
|    timesheet.submitted  --> Queue: notification.timesheet |
|    timesheet.approved   --> Queue: notification.timesheet |
|    timesheet.rejected   --> Queue: notification.timesheet |
|    user.created         --> Queue: notification.user      |
|    user.manager-reassigned --> Queue: notification.user   |
|    attendance.clockin   --> Queue: notification.attendance|
|    attendance.clockout  --> Queue: notification.attendance|
|    attendance.qr-scanned--> Queue: notification.attendance|
|                                                           |
|  Dead Letter Exchange: ltma.events.dlx                    |
|  Dead Letter Queue: ltma.events.dead-letter               |
+----------------------------------------------------------+
         ^                              |
         |  Publish                     |  Subscribe
         |                              v
  All Microservices            Notification Service
  (Identity, Leave,            (Single consumer
   Timesheet, Attendance)       per queue)
```

### 6.2 Email Notification Flow via MailKit/SMTP

```
Event received from RabbitMQ
           |
           v
Identify notification type from routing key
           |
           v
Load matching NotificationTemplate from DB
           |
           v
Resolve recipient email from Identity Service
           |
           v
Replace template placeholders with event data
({{EmployeeName}}, {{LeaveType}}, etc.)
           |
           v
Send email via MailKit SMTP client
           |
      +----+----+
      |         |
   Success    Failure
      |         |
      v         v
Log success   Retry up to 3 times
in EmailLogs  (exponential backoff)
                |
           +----+----+
           |         |
        Success   All retries failed
           |         |
           v         v
       Log success  Log failure in
       in EmailLogs EmailLogs
                    (FailureReason set)
```

### 6.3 In-App Notification via SignalR

```
Event received from RabbitMQ
           |
           v
Create Notification record in DB
(IsRead = false)
           |
           v
Identify target UserId(s)
           |
           v
Is user connected to SignalR Hub?
           |
      +----+----+
      |         |
     Yes        No
      |         |
      v         v
Push notification  Notification stored
via SignalR        in DB for retrieval
hub.SendAsync()    on next login
"ReceiveNotification"
```

### 6.4 Notification Templates with Dynamic Placeholders

| Template Name | Notification Type | Placeholders |
|--------------|-------------------|--------------|
| LeaveApproved | Email + In-App | `{{EmployeeName}}`, `{{LeaveType}}`, `{{StartDate}}`, `{{EndDate}}`, `{{Days}}`, `{{ApprovedBy}}` |
| LeaveRejected | Email + In-App | `{{EmployeeName}}`, `{{LeaveType}}`, `{{StartDate}}`, `{{EndDate}}`, `{{RejectionReason}}` |
| LeaveCancelled | Email + In-App | `{{EmployeeName}}`, `{{LeaveType}}`, `{{StartDate}}`, `{{EndDate}}` |
| TimesheetSubmitted | Email + In-App | `{{EmployeeName}}`, `{{WeekStartDate}}`, `{{WeekEndDate}}`, `{{TotalHours}}` |
| TimesheetApproved | Email + In-App | `{{EmployeeName}}`, `{{WeekStartDate}}`, `{{TotalHours}}`, `{{ApprovedBy}}` |
| TimesheetRejected | Email + In-App | `{{EmployeeName}}`, `{{WeekStartDate}}`, `{{RejectionComments}}` |
| UserCreated | Email | `{{EmployeeName}}`, `{{Email}}`, `{{TemporaryPassword}}`, `{{LoginUrl}}` |
| ManagerReassigned | Email + In-App | `{{EmployeeName}}`, `{{OldManagerName}}`, `{{NewManagerName}}`, `{{EffectiveDate}}` |
| AttendanceClockIn | In-App | `{{EmployeeName}}`, `{{ClockInTime}}`, `{{Date}}` |
| AttendanceClockOut | In-App | `{{EmployeeName}}`, `{{ClockOutTime}}`, `{{TotalHours}}`, `{{Date}}` |

### 6.5 Event Publishing Patterns

Publishers wrap event data in a standardized envelope before publishing:

```
Event Envelope:
{
  "eventId": "uuid",
  "eventType": "leave.approved",
  "timestamp": "2026-03-26T10:00:00Z",
  "version": "1.0",
  "source": "leave-service",
  "correlationId": "request-uuid",
  "payload": { ... event-specific data ... }
}
```

### 6.6 Subscriber Configuration

| Queue | Consumer Service | Concurrency | Retry Policy |
|-------|-----------------|-------------|--------------|
| `notification.leave` | Notification Service | 2 concurrent | 3 retries, 5s/10s/30s backoff |
| `notification.timesheet` | Notification Service | 2 concurrent | 3 retries, 5s/10s/30s backoff |
| `notification.user` | Notification Service | 1 concurrent | 3 retries, 5s/10s/30s backoff |
| `notification.attendance` | Notification Service | 2 concurrent | 3 retries, 5s/10s/30s backoff |

---

## 7. QR Code System

### 7.1 QR Generation Process

The Attendance Service generates unique QR codes daily for each employee. QR codes expire at end of business day.

```
+--------------------------------------------------+
|            Daily QR Code Generation               |
+--------------------------------------------------+

Scheduled Job (runs at 7:00 AM daily)
           |
           v
Fetch all active employees from Identity Service
           |
           v
For each employee:
    |
    v
    Build QR Payload:
    {
      "empId": "uuid",
      "date": "2026-03-26",
      "timestamp": 1711430122,
      "nonce": "random-uuid",
      "type": "CLOCKIN" | "CLOCKOUT"
    }
    |
    v
    Sign payload with RSA Private Key (2048-bit)
    |
    v
    Encode: base64url(payload) + "." + base64url(signature)
    |
    v
    Generate QR Code image from encoded string
    (using QRCoder library, 300x300px)
    |
    v
    Store QR reference in AttendanceService
    |
    v
    QR code available via /api/v1/qr/employee/{id}/today
```

### 7.2 QR Payload Structure

```
QR Payload (JSON, before signing):
{
  "empId":     "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "date":      "2026-03-26",
  "timestamp": 1711430122,
  "nonce":     "f8b3e2a1-9c4d-4f5e-8b3a-1d2e3f4a5b6c",
  "type":      "CLOCKIN"
}

Encoded QR Content:
eyJlbXBJZCI6Ii4uLiIsImRhdGUiOiIuLi4ifQ==.
[RSA-SHA256-SIGNATURE-BASE64URL]
```

### 7.3 Manager Scanning Workflow

```
Manager opens LTMA mobile/web app
           |
           v
Navigate to "Scan Attendance" feature
           |
           v
Activate device camera / QR scanner
           |
           v
Employee presents QR code on device
           |
           v
Manager scans QR code
           |
           v
           POST /api/v1/qr/scan
           Body: { qrContent: "...", managerId: "uuid" }
           |
           v
Attendance Service validates QR:
  1. Split payload and signature
  2. Verify RSA signature with Public Key
  3. Check QR date matches today's date
  4. Check QR not previously scanned (nonce check)
  5. Check employee is active
           |
      +----+----+
      |         |
   Invalid    Valid
      |         |
      v         v
  Return error  Record scan in QRCodeLogs
  to manager   Determine type (CLOCKIN/CLOCKOUT)
                    |
                    v
               Update AttendanceRecord:
               - CLOCKIN: Set ClockInTime, ManagerId
               - CLOCKOUT: Set ClockOutTime, Calculate TotalHours
                    |
                    v
               Publish attendance.clockin or attendance.clockout event
                    |
                    v
               Return success to manager
```

### 7.4 Attendance Tracking Logic

```
Employee Attendance States:

NOT_PRESENT:   No attendance record for the day
CLOCKED_IN:    ClockInTime set, ClockOutTime null
CLOCKED_OUT:   Both ClockInTime and ClockOutTime set

TotalHours Calculation:
  TotalHours = (ClockOutTime - ClockInTime).TotalHours

Rules:
  - Cannot clock out before clocking in
  - Cannot clock in twice on the same day
  - Cannot clock out twice on the same day
  - Manager's ID recorded for both clock-in and clock-out
  - Minimum working hours validation (configurable, default 0 - informational)
```

### 7.5 QR Signature Validation Using RSA

```
Key Management:
  - RSA 2048-bit key pair generated at deployment
  - Private key: stored in secure vault / environment variable (Attendance Service only)
  - Public key: distributed to all services that need to verify
  
Signing Process (QR Generation):
  payload_bytes = UTF8.encode(JSON.stringify(payload))
  signature = RSA.sign(payload_bytes, privateKey, SHA256)
  encoded = base64url(payload_bytes) + "." + base64url(signature)

Verification Process (QR Scanning):
  parts = encoded.split(".")
  payload_bytes = base64url.decode(parts[0])
  signature_bytes = base64url.decode(parts[1])
  isValid = RSA.verify(payload_bytes, signature_bytes, publicKey, SHA256)
```

### 7.6 Clock-In and Clock-Out QR Generation

- **Clock-In QR Code:** Generated each morning (or on-demand), payload `type: "CLOCKIN"`
- **Clock-Out QR Code:** Generated separately or via same endpoint with `type: "CLOCKOUT"`
- Both QR codes expire at midnight (end of business day)
- Each QR code is single-use (nonce tracked to prevent replay attacks)
- QR codes displayed in employee's personal dashboard

---

## 8. User Onboarding

### 8.1 Account Creation Workflow

```
HR Admin logs in to LTMA
           |
           v
Navigate to "User Management" > "Add New User"
           |
           v
Fill in User Details:
  - Full Name, Email, Department
  - Designation, Manager, Role
           |
           v
System auto-generates temporary password
(12 chars: uppercase + lowercase + digits + symbols)
           |
           v
Create user record in Identity DB:
  - IsActive = true
  - IsFirstLogin = true
  - PasswordHash = BCrypt(temporaryPassword)
  - ManagerId = assigned manager UUID
           |
           v
Assign initial leave balances
           |
           v
Publish user.created event to RabbitMQ
           |
           v
Notification Service receives event
           |
           v
Send Welcome Email with:
  - Employee name
  - Login credentials (email + temp password)
  - Login URL
  - First login instructions
```

### 8.2 First Login Password Reset (Forced)

```
Employee logs in with temporary password
           |
           v
Authentication succeeds
           |
           v
Check IsFirstLogin flag
           |
      +----+----+
      |         |
   IsFirstLogin  Not first login
    = true        |
      |           v
      v       Normal access granted
  Return HTTP 200 with special flag
  { "requiresPasswordReset": true,
    "redirectUrl": "/change-password" }
      |
      v
  Redirect to Change Password screen
      |
      v
  Employee enters new password
  (Must meet complexity rules)
      |
      v
  Validate new password != temporary password
      |
      v
  Hash new password with BCrypt
  Set IsFirstLogin = false
  Revoke all existing refresh tokens
      |
      v
  Full access granted
  Welcome screen shown
```

### 8.3 Profile Completion Flow

After first login password reset:
1. Employee prompted to review profile details
2. Optional: Upload profile photo
3. Set timezone preference (if multi-timezone support enabled)
4. Review and accept terms of use
5. Profile completion percentage tracked

### 8.4 Account Activation/Deactivation

| Action | Who Can Perform | Effect |
|--------|----------------|--------|
| Activate | HR Admin | IsActive = true, user can log in |
| Deactivate | HR Admin | IsActive = false, all sessions revoked |
| Self-service Reactivation | Not supported | Must contact HR Admin |

---

## 9. Leave Management Workflow

### 9.1 Leave Request Status Flow

```
                    +--------+
                    | DRAFT  |
                    +--------+
                         |
                    Employee submits
                         |
                         v
                   +----------+
                   | PENDING  |
                   +----------+
                         |
              Is leave > 5 days?
           +-------+----------+
           |                  |
          No                 Yes
           |                  |
           v                  v
    Manager reviews    Manager reviews
           |                  |
     +-----+-----+      +-----+-----+
     |           |      |           |
  Approve     Reject  Approve    Reject
     |           |      |           |
     v           v      v           v
+----------+ +------+ +----------+ +------+
|MANAGER   | |      | |HR_PENDING| |      |
|APPROVED  | |REJEC-| +----------+ |REJEC-|
|(<=5 days)| |TED   |       |      |TED   |
+----------+ +------+  HR reviews  +------+
     |                      |
  System               +----+----+
  adjusts              |         |
  leave               Approve   Reject
  balance              |         |
                       v         v
                  +--------+ +------+
                  |APPROVED| |REJEC-|
                  +--------+ |TED   |
                       |     +------+
                       v
              Leave balance updated
                       |
                       v
              Notification sent to employee
```

### 9.2 Multi-Level Approval Chain

| Leave Duration | First Approver | Second Approver |
|---------------|----------------|-----------------|
| 1–5 days | Direct Manager | N/A |
| > 5 days | Direct Manager | HR Admin |
| Any duration | Manager on leave → HR Admin escalation | N/A |

### 9.3 Leave Balance Calculations

```
Entitled = Annual leave entitlement for the year
Accrued  = Entitled * (months_worked / 12)  [for new joiners]
Used     = Days of approved leave taken
Pending  = Days of pending leave requests
Carried  = Days carried forward from previous year (max = CarryForwardMax)
Available = Accrued - Used - Pending + Carried
```

### 9.4 Carry-Forward Logic

- Triggered by a scheduled year-end job (runs December 31)
- Calculates unused balance for each employee per leave type
- Applies carry-forward cap (defined in LeaveTypes.CarryForwardMax)
- Creates new LeaveBalances record for new year with Carried = min(unused, CarryForwardMax)

### 9.5 Half-Day Leave Support

- `IsHalfDay = true` in LeaveRequest
- `Days = 0.5`
- Requires `HalfDayType` field (MORNING or AFTERNOON)
- Counted as 0.5 days against leave balance

### 9.6 Holiday and Weekend Exclusion

```
Leave Duration Calculation:
  businessDays = 0
  currentDate = StartDate
  while currentDate <= EndDate:
    if currentDate is NOT Saturday/Sunday
       AND currentDate is NOT in Holidays table:
       businessDays += 1
    currentDate += 1 day
  
  if IsHalfDay: businessDays = 0.5
```

---

## 10. Timesheet Workflow

### 10.1 Timesheet Entry and Submission Flow

```
Employee logs in daily
           |
           v
Navigate to "Timesheet" > "Add Entry"
           |
           v
Fill timesheet entry:
  - Date (auto-filled with today)
  - Project (from assigned projects)
  - Hours worked
  - Task category
  - Description
           |
           v
Save entry (Status = DRAFT)
           |
      [End of week]
           |
           v
Employee reviews weekly entries
           |
           v
Submit weekly timesheet
(All DRAFT entries for the week → SUBMITTED)
           |
           v
Manager receives notification (via SignalR + Email)
```

### 10.2 Weekly Aggregation and Submission

```
Week Definition: Monday (00:00) to Sunday (23:59)

Weekly Aggregation:
  totalHours = sum of all DRAFT entry hours for the week
  
Validation before submission:
  - At least one entry exists for the week
  - No entry exceeds max hours/day (default: 12h)
  - Total hours do not seem unreasonable (soft warning if > 60h/week)
  
On submission:
  - All DRAFT entries for the week → Status = SUBMITTED
  - Create TimesheetApproval record (Status = PENDING)
  - Publish timesheet.submitted event
```

### 10.3 Manager Approval Process

```
Manager receives notification
           |
           v
Navigate to "Team Timesheets" > "Pending Approval"
           |
           v
Review weekly entries for employee
           |
      +----+----+
      |         |
   Approve    Reject
      |         |
      v         v
 All entries   Entries status
 → Status=     → Status = REJECTED
 APPROVED      Manager must provide
               rejection comments
      |         |
      v         v
 Lock entries  Employee notified
 (cannot edit) Can resubmit after
               corrections
      |
      v
 Notify employee
 (timesheet.approved event)
```

### 10.4 Auto-Approval After 48 Hours

```
Scheduled Job (runs hourly):
  Find TimesheetApprovals where:
    Status = PENDING
    AND CreatedAt < Now() - 48 hours

  For each found approval:
    Mark as AUTO_APPROVED
    Set ApprovedBy = "System"
    Lock all associated entries
    Publish timesheet.approved event
    Notify employee of auto-approval
```

### 10.5 Validation Rules

| Rule | Constraint | Action on Violation |
|------|-----------|---------------------|
| Minimum hours/day | >= 1 hour per entry | Warn (soft validation) |
| Maximum hours/day | <= 12 hours total across entries for one day | Block submission |
| Future date entries | Date cannot be > today | Block save |
| Duplicate entries | Cannot have two entries for same project on same day | Block save |
| Locked entries | Entries in APPROVED status cannot be edited | Block edit |
| Week lock | Approved weekly timesheet cannot be resubmitted | Block submission |

### 10.6 Lock Mechanism Post-Approval

- Individual entries locked immediately upon TimesheetApproval approval
- Entry status: `DRAFT → SUBMITTED → APPROVED` (immutable after APPROVED)
- Locked entries display as read-only in the UI
- HR Admin can unlock entries in exceptional circumstances (with audit log)

---

## 11. Manager Assignment & Reassignment

### 11.1 Manager Assignment During User Creation

```
HR Admin creates new user
           |
           v
Selects Manager from dropdown
(only users with MANAGER role shown)
           |
           v
User.ManagerId = selectedManager.Id
           |
           v
User created in Identity DB
```

### 11.2 Manager Reassignment Workflow

```
HR Admin navigates to User Profile
           |
           v
Clicks "Change Manager"
           |
           v
Selects new Manager
           |
           v
Confirm dialog shown with impact:
"This will change reporting for X pending leave requests
and Y pending timesheets"
           |
           v
HR Admin confirms
           |
           v
Update User.ManagerId in Identity DB
Record old and new manager IDs in AuditLog
           |
           v
Publish user.manager-reassigned event:
{
  "userId": "uuid",
  "oldManagerId": "uuid",
  "newManagerId": "uuid",
  "effectiveDate": "2026-03-26"
}
           |
           v
Notification Service notifies:
  - Employee: "Your manager has been changed"
  - Old Manager: "Employee X reassigned"
  - New Manager: "Employee X is now your direct report"
           |
           v
[Leave Service listens to event]
Update pending leave requests to route to new manager
           |
           v
[Timesheet Service listens to event]
Update pending timesheet approvals to route to new manager
```

### 11.3 Manager Unassignment Process

```
HR Admin removes manager assignment
           |
           v
User.ManagerId = null
           |
           v
Publish user.manager-reassigned event
(newManagerId = null)
           |
           v
Pending approvals escalated to HR Admin
until new manager is assigned
```

### 11.4 Reporting Hierarchy Management

```
Hierarchy Depth:
  Level 1: HR Admin (top)
  Level 2: Managers (report to HR Admin or other managers)
  Level 3: Employees (report to managers)

Circular Reference Prevention:
  Cannot assign a user as their own manager
  Cannot create circular reporting (A → B → A)
  Validation enforced at API level before save
```

### 11.5 Event Cascading

The `user.manager-reassigned` event triggers updates across:
- **Leave Service:** Pending approvals reassigned to new manager
- **Timesheet Service:** Pending approvals reassigned to new manager
- **Notification Service:** Sends notifications to all affected parties

---

## 12. Data Storage Strategy

### 12.1 Database Per Service Pattern

Each microservice maintains its own SQL Server database with complete schema ownership:

| Service | Database Name | Schema Owner |
|---------|--------------|--------------|
| Identity Service | `ltma_identity_db` | Identity Service |
| Leave Service | `ltma_leave_db` | Leave Service |
| Timesheet Service | `ltma_timesheet_db` | Timesheet Service |
| Attendance Service | `ltma_attendance_db` | Attendance Service |
| Notification Service | `ltma_notification_db` | Notification Service |

### 12.2 Core Entities Per Service

**Identity Service:**
- Users, Roles, Departments, Designations
- RefreshTokens, PasswordResetTokens, AuditLogs

**Leave Service:**
- LeaveTypes, LeaveRequests, LeaveBalances, Holidays

**Timesheet Service:**
- Projects, TimesheetEntries, TimesheetApprovals

**Attendance Service:**
- AttendanceRecords, QRCodeLogs

**Notification Service:**
- NotificationTemplates, Notifications, EmailLogs

### 12.3 Data Integrity Rules

- All primary keys are UUIDs (not sequential integers) for distributed ID generation
- Soft deletes preferred (IsActive/IsDeleted flag) over hard deletes for audit purposes
- All timestamps stored in UTC
- All monetary/hour values use `decimal(18,2)` for precision
- String fields have maximum length constraints enforced at both DB and API level

### 12.4 Cross-Service Data References

Since services do not share databases, cross-service references are maintained as:
- Foreign key columns store the UUID of the related entity in another service
- No database-level foreign key constraints cross service boundaries
- Referential integrity enforced through application logic and event-driven updates

---

## 13. Non-Functional Requirements

### 13.1 Performance Targets

| Metric | Target |
|--------|--------|
| API response time (95th percentile) | ≤ 500ms |
| Dashboard load time | ≤ 3 seconds |
| QR code generation time | ≤ 200ms |
| Email delivery latency | ≤ 30 seconds |
| In-app notification latency | ≤ 2 seconds (SignalR) |
| Database query time | ≤ 100ms for indexed queries |
| Concurrent users supported | 500+ simultaneous users |

### 13.2 Security Measures

| Security Control | Implementation |
|----------------|----------------|
| Transport security | HTTPS/TLS 1.2+ enforced for all endpoints |
| Authentication | JWT RS256 tokens with 8-hour expiry |
| Password security | BCrypt with minimum 10 salt rounds |
| Encryption at rest | SQL Server TDE (Transparent Data Encryption) |
| Secret management | Environment variables / Azure Key Vault |
| QR integrity | RSA 2048-bit signature per QR payload |
| Input validation | FluentValidation on all DTOs |
| SQL injection | EF Core parameterized queries only |
| XSS prevention | Content Security Policy headers |
| CSRF protection | SameSite cookie attribute + CSRF tokens |
| Rate limiting | 100 req/min per user at API Gateway |
| Account lockout | 5 failed attempts → 15-minute lockout |
| Audit logging | All state changes logged with user, timestamp, before/after |

### 13.3 Scalability Approach

| Approach | Detail |
|----------|--------|
| Containerization | All services run as Docker containers |
| Horizontal scaling | Multiple container replicas via Docker Swarm/Kubernetes |
| Database scaling | Read replicas for reporting queries |
| Stateless services | JWT-based auth allows any instance to serve requests |
| Event-driven | RabbitMQ decouples producers from consumers |
| Caching | Redis cache for frequently accessed data (user profiles, leave types) |

### 13.4 Availability & Reliability

| Metric | Target |
|--------|--------|
| System availability | 99.5% uptime (approx. 3.65 hours downtime/year) |
| RTO (Recovery Time Objective) | ≤ 1 hour |
| RPO (Recovery Point Objective) | ≤ 15 minutes |
| Database backups | Daily full + hourly differential |
| Circuit breaker | Polly circuit breaker for service-to-service calls |
| Retry policies | Exponential backoff for transient failures |
| Health checks | All services expose `/health` endpoints |

### 13.5 Audit Logging and Compliance

All significant actions are logged in the Identity Service's AuditLogs table:

| Logged Event | Fields Captured |
|-------------|----------------|
| Login attempt (success/fail) | UserId, IP, Timestamp, Success |
| Password change | UserId, Timestamp |
| User created/modified | UserId, Action, OldValue, NewValue |
| Role assignment | UserId, TargetUserId, RoleId, Action |
| Manager assignment | UserId, TargetUserId, OldManagerId, NewManagerId |
| Leave request change | UserId, LeaveRequestId, OldStatus, NewStatus |
| Timesheet approval | UserId, TimesheetId, OldStatus, NewStatus |
| Account lock/unlock | UserId, Timestamp, Reason |

---

*End of HLD Document*

**Cross-references:**
- For detailed database schemas and API specifications, see [LLD.md](./LLD.md)
- This document serves as the architectural foundation; implementation details are in LLD
