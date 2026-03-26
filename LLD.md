# Low Level Design (LLD) Document
## LTMA – Leave & Timesheet Management Application

---

## Table of Contents

1. [AuthDB – Identity Service](#1-authdb--identity-service)
2. [EmployeeDB – Employee Service](#2-employeedb--employee-service)
3. [LeaveDB – Leave Service](#3-leavedb--leave-service)
4. [HolidayDB – Holiday Service](#4-holidaydb--holiday-service)
5. [TimesheetDB – Timesheet Service](#5-timesheetdb--timesheet-service)
6. [AttendanceDB – Attendance Service](#6-attendancedb--attendance-service)
7. [NotificationDB – Notification Service](#7-notificationdb--notification-service)
8. [AuditDB – Centralized Audit Logging](#8-auditdb--centralized-audit-logging)
9. [RabbitMQ Event Bus Configuration](#9-rabbitmq-event-bus-configuration)
10. [Clean Architecture Patterns](#10-clean-architecture-patterns)
11. [Security Implementation Details](#11-security-implementation-details)
12. [Error Handling & Validation](#12-error-handling--validation)
13. [Workflow Flowcharts](#13-workflow-flowcharts)
14. [Integration Points](#14-integration-points)

---

## 1. AuthDB – Identity Service

### 1.1 Solution: LTMA.Identity.Service.sln

### 1.2 Database Schema (AuthDB)

#### Table: Users

```sql
CREATE TABLE Users (
    UserId          UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWID() PRIMARY KEY,
    Email           NVARCHAR(256)       NOT NULL UNIQUE,
    NormalizedEmail NVARCHAR(256)       NOT NULL,
    PasswordHash    NVARCHAR(500)       NOT NULL,
    FirstName       NVARCHAR(100)       NOT NULL,
    LastName        NVARCHAR(100)       NOT NULL,
    PhoneNumber     NVARCHAR(20)        NULL,
    IsActive        BIT                 NOT NULL DEFAULT 1,
    IsEmailConfirmed BIT               NOT NULL DEFAULT 0,
    IsPasswordChangeRequired BIT       NOT NULL DEFAULT 1,
    FailedLoginAttempts INT            NOT NULL DEFAULT 0,
    LockoutEnd      DATETIME2          NULL,
    LastLoginAt     DATETIME2          NULL,
    CreatedAt       DATETIME2          NOT NULL DEFAULT GETUTCDATE(),
    UpdatedAt       DATETIME2          NOT NULL DEFAULT GETUTCDATE(),
    CreatedBy       UNIQUEIDENTIFIER   NULL
);
```

#### Table: Roles

```sql
CREATE TABLE Roles (
    RoleId          UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWID() PRIMARY KEY,
    Name            NVARCHAR(100)       NOT NULL UNIQUE,
    NormalizedName  NVARCHAR(100)       NOT NULL,
    Description     NVARCHAR(500)       NULL,
    CreatedAt       DATETIME2          NOT NULL DEFAULT GETUTCDATE()
);

-- Seed data
INSERT INTO Roles (RoleId, Name, NormalizedName, Description)
VALUES
    (NEWID(), 'SuperAdmin', 'SUPERADMIN', 'Full system access'),
    (NEWID(), 'Admin',      'ADMIN',      'HR administrative access'),
    (NEWID(), 'Manager',    'MANAGER',    'Team management access'),
    (NEWID(), 'Employee',   'EMPLOYEE',   'Self-service access');
```

#### Table: UserRoles

```sql
CREATE TABLE UserRoles (
    UserId          UNIQUEIDENTIFIER    NOT NULL REFERENCES Users(UserId),
    RoleId          UNIQUEIDENTIFIER    NOT NULL REFERENCES Roles(RoleId),
    AssignedAt      DATETIME2          NOT NULL DEFAULT GETUTCDATE(),
    AssignedBy      UNIQUEIDENTIFIER   NULL,
    PRIMARY KEY (UserId, RoleId)
);
```

#### Table: RefreshTokens

```sql
CREATE TABLE RefreshTokens (
    TokenId         UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWID() PRIMARY KEY,
    UserId          UNIQUEIDENTIFIER    NOT NULL REFERENCES Users(UserId),
    Token           NVARCHAR(500)       NOT NULL UNIQUE,
    ExpiresAt       DATETIME2          NOT NULL,
    IsRevoked       BIT                NOT NULL DEFAULT 0,
    RevokedAt       DATETIME2          NULL,
    CreatedAt       DATETIME2          NOT NULL DEFAULT GETUTCDATE(),
    DeviceInfo      NVARCHAR(256)      NULL,
    IPAddress       NVARCHAR(50)       NULL
);
```

#### Table: PasswordResetTokens

```sql
CREATE TABLE PasswordResetTokens (
    TokenId         UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWID() PRIMARY KEY,
    UserId          UNIQUEIDENTIFIER    NOT NULL REFERENCES Users(UserId),
    Token           NVARCHAR(200)       NOT NULL UNIQUE,
    ExpiresAt       DATETIME2          NOT NULL,
    IsUsed          BIT                NOT NULL DEFAULT 0,
    UsedAt          DATETIME2          NULL,
    CreatedAt       DATETIME2          NOT NULL DEFAULT GETUTCDATE()
);
```

### 1.3 Entity Models

```csharp
// Models/ApplicationUser.cs
public class ApplicationUser
{
    public Guid UserId { get; set; }
    public string Email { get; set; } = string.Empty;
    public string NormalizedEmail { get; set; } = string.Empty;
    public string PasswordHash { get; set; } = string.Empty;
    public string FirstName { get; set; } = string.Empty;
    public string LastName { get; set; } = string.Empty;
    public string? PhoneNumber { get; set; }
    public bool IsActive { get; set; } = true;
    public bool IsEmailConfirmed { get; set; } = false;
    public bool IsPasswordChangeRequired { get; set; } = true;
    public int FailedLoginAttempts { get; set; } = 0;
    public DateTime? LockoutEnd { get; set; }
    public DateTime? LastLoginAt { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime UpdatedAt { get; set; }

    // Navigation
    public ICollection<UserRole> UserRoles { get; set; } = new List<UserRole>();
    public ICollection<RefreshToken> RefreshTokens { get; set; } = new List<RefreshToken>();
}

// Models/RefreshToken.cs
public class RefreshToken
{
    public Guid TokenId { get; set; }
    public Guid UserId { get; set; }
    public string Token { get; set; } = string.Empty;
    public DateTime ExpiresAt { get; set; }
    public bool IsRevoked { get; set; } = false;
    public DateTime? RevokedAt { get; set; }
    public DateTime CreatedAt { get; set; }
    public string? DeviceInfo { get; set; }
    public string? IPAddress { get; set; }

    // Navigation
    public ApplicationUser User { get; set; } = null!;
}
```

### 1.4 DTOs

```csharp
// DTOs/LoginRequestDto.cs
public class LoginRequestDto
{
    [Required, EmailAddress]
    public string Email { get; set; } = string.Empty;

    [Required, MinLength(6)]
    public string Password { get; set; } = string.Empty;

    public string? DeviceInfo { get; set; }
}

// DTOs/LoginResponseDto.cs
public class LoginResponseDto
{
    public string AccessToken { get; set; } = string.Empty;
    public string RefreshToken { get; set; } = string.Empty;
    public DateTime AccessTokenExpiry { get; set; }
    public string Role { get; set; } = string.Empty;
    public bool IsPasswordChangeRequired { get; set; }
}

// DTOs/RegisterUserRequestDto.cs
public class RegisterUserRequestDto
{
    [Required, EmailAddress]
    public string Email { get; set; } = string.Empty;

    [Required]
    public string FirstName { get; set; } = string.Empty;

    [Required]
    public string LastName { get; set; } = string.Empty;

    public string? PhoneNumber { get; set; }

    [Required]
    public string RoleName { get; set; } = "Employee";
}

// DTOs/ChangePasswordRequestDto.cs
public class ChangePasswordRequestDto
{
    [Required]
    public string CurrentPassword { get; set; } = string.Empty;

    [Required, MinLength(8)]
    public string NewPassword { get; set; } = string.Empty;

    [Compare(nameof(NewPassword))]
    public string ConfirmPassword { get; set; } = string.Empty;
}
```

### 1.5 DbContext

```csharp
// Data/AuthDbContext.cs
public class AuthDbContext : DbContext
{
    public AuthDbContext(DbContextOptions<AuthDbContext> options) : base(options) { }

    public DbSet<ApplicationUser> Users => Set<ApplicationUser>();
    public DbSet<ApplicationRole> Roles => Set<ApplicationRole>();
    public DbSet<UserRole> UserRoles => Set<UserRole>();
    public DbSet<RefreshToken> RefreshTokens => Set<RefreshToken>();
    public DbSet<PasswordResetToken> PasswordResetTokens => Set<PasswordResetToken>();

    protected override void OnModelCreating(ModelBuilder builder)
    {
        builder.Entity<ApplicationUser>(e => {
            e.HasKey(u => u.UserId);
            e.HasIndex(u => u.Email).IsUnique();
            e.Property(u => u.Email).HasMaxLength(256).IsRequired();
        });

        builder.Entity<UserRole>(e => {
            e.HasKey(ur => new { ur.UserId, ur.RoleId });
            e.HasOne(ur => ur.User).WithMany(u => u.UserRoles).HasForeignKey(ur => ur.UserId);
            e.HasOne(ur => ur.Role).WithMany(r => r.UserRoles).HasForeignKey(ur => ur.RoleId);
        });

        // Seed roles
        builder.Entity<ApplicationRole>().HasData(
            new ApplicationRole { RoleId = Guid.Parse("..."), Name = "SuperAdmin", NormalizedName = "SUPERADMIN" },
            new ApplicationRole { RoleId = Guid.Parse("..."), Name = "Admin",      NormalizedName = "ADMIN" },
            new ApplicationRole { RoleId = Guid.Parse("..."), Name = "Manager",    NormalizedName = "MANAGER" },
            new ApplicationRole { RoleId = Guid.Parse("..."), Name = "Employee",   NormalizedName = "EMPLOYEE" }
        );
    }
}
```

### 1.6 Service Interface & Implementation

```csharp
// Services/Interfaces/IAuthService.cs
public interface IAuthService
{
    Task<LoginResponseDto> LoginAsync(LoginRequestDto request, string ipAddress);
    Task<LoginResponseDto> RefreshTokenAsync(string refreshToken, string ipAddress);
    Task<bool> RevokeTokenAsync(string refreshToken);
    Task<ApplicationUser> RegisterUserAsync(RegisterUserRequestDto request);
    Task<bool> ChangePasswordAsync(Guid userId, ChangePasswordRequestDto request);
    Task<bool> ForgotPasswordAsync(string email);
    Task<bool> ResetPasswordAsync(string token, string newPassword);
}

// Services/AuthService.cs
public class AuthService : IAuthService
{
    private readonly IUserRepository _userRepo;
    private readonly IJwtService _jwtService;
    private readonly IEmailPublisher _emailPublisher;

    public async Task<LoginResponseDto> LoginAsync(LoginRequestDto request, string ipAddress)
    {
        var user = await _userRepo.GetByEmailAsync(request.Email)
            ?? throw new UnauthorizedException("Invalid credentials");

        if (!user.IsActive) throw new UnauthorizedException("Account is disabled");
        if (user.LockoutEnd.HasValue && user.LockoutEnd > DateTime.UtcNow)
            throw new UnauthorizedException("Account is locked");

        if (!BCrypt.Net.BCrypt.Verify(request.Password, user.PasswordHash))
        {
            await _userRepo.IncrementFailedLoginAsync(user.UserId);
            throw new UnauthorizedException("Invalid credentials");
        }

        await _userRepo.ResetFailedLoginAsync(user.UserId);

        var accessToken = _jwtService.GenerateAccessToken(user);
        var refreshToken = _jwtService.GenerateRefreshToken();

        await _userRepo.SaveRefreshTokenAsync(new RefreshToken {
            UserId = user.UserId,
            Token = refreshToken,
            ExpiresAt = DateTime.UtcNow.AddDays(7),
            IPAddress = ipAddress
        });

        return new LoginResponseDto {
            AccessToken = accessToken,
            RefreshToken = refreshToken,
            AccessTokenExpiry = DateTime.UtcNow.AddMinutes(15),
            Role = user.UserRoles.First().Role.Name,
            IsPasswordChangeRequired = user.IsPasswordChangeRequired
        };
    }
}
```

### 1.7 API Endpoints

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | /api/auth/login | None | User login |
| POST | /api/auth/register | Admin | Register new user |
| POST | /api/auth/refresh-token | None | Refresh JWT token |
| POST | /api/auth/revoke-token | Auth | Revoke refresh token |
| POST | /api/auth/change-password | Auth | Change password |
| POST | /api/auth/forgot-password | None | Send reset email |
| POST | /api/auth/reset-password | None | Reset password with token |
| GET  | /api/auth/me | Auth | Get current user info |
| GET  | /api/roles | Admin | List all roles |
| POST | /api/roles/assign | Admin | Assign role to user |

---

## 2. EmployeeDB – Employee Service

### 2.1 Solution: LTMA.Employee.Service.sln

### 2.2 Database Schema (EmployeeDB)

#### Table: Departments

```sql
CREATE TABLE Departments (
    DepartmentId    UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWID() PRIMARY KEY,
    Name            NVARCHAR(200)       NOT NULL UNIQUE,
    Description     NVARCHAR(500)       NULL,
    HeadEmployeeId  UNIQUEIDENTIFIER    NULL,  -- FK set after employees exist
    IsActive        BIT                NOT NULL DEFAULT 1,
    CreatedAt       DATETIME2          NOT NULL DEFAULT GETUTCDATE(),
    UpdatedAt       DATETIME2          NOT NULL DEFAULT GETUTCDATE()
);
```

#### Table: Designations

```sql
CREATE TABLE Designations (
    DesignationId   UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWID() PRIMARY KEY,
    Title           NVARCHAR(200)       NOT NULL,
    Level           INT                NOT NULL DEFAULT 1,  -- 1=Junior, 5=Senior
    DepartmentId    UNIQUEIDENTIFIER   NOT NULL REFERENCES Departments(DepartmentId),
    IsActive        BIT                NOT NULL DEFAULT 1,
    CreatedAt       DATETIME2          NOT NULL DEFAULT GETUTCDATE()
);
```

#### Table: Employees

```sql
CREATE TABLE Employees (
    EmployeeId      UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWID() PRIMARY KEY,
    UserId          UNIQUEIDENTIFIER    NOT NULL UNIQUE,    -- FK to AuthDB.Users (logical)
    EmployeeCode    NVARCHAR(20)        NOT NULL UNIQUE,    -- e.g., EMP-0001
    FirstName       NVARCHAR(100)       NOT NULL,
    LastName        NVARCHAR(100)       NOT NULL,
    Email           NVARCHAR(256)       NOT NULL UNIQUE,
    Phone           NVARCHAR(20)        NULL,
    DateOfBirth     DATE               NULL,
    DateOfJoining   DATE               NOT NULL,
    DateOfLeaving   DATE               NULL,
    DepartmentId    UNIQUEIDENTIFIER   NOT NULL REFERENCES Departments(DepartmentId),
    DesignationId   UNIQUEIDENTIFIER   NOT NULL REFERENCES Designations(DesignationId),
    ManagerId       UNIQUEIDENTIFIER   NULL REFERENCES Employees(EmployeeId),
    ProfileImageUrl NVARCHAR(500)      NULL,
    Address         NVARCHAR(500)      NULL,
    EmergencyContact NVARCHAR(200)     NULL,
    IsActive        BIT                NOT NULL DEFAULT 1,
    CreatedAt       DATETIME2          NOT NULL DEFAULT GETUTCDATE(),
    UpdatedAt       DATETIME2          NOT NULL DEFAULT GETUTCDATE(),
    CreatedBy       UNIQUEIDENTIFIER   NULL
);
```

#### Table: ManagerAssignments

```sql
CREATE TABLE ManagerAssignments (
    AssignmentId    UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWID() PRIMARY KEY,
    EmployeeId      UNIQUEIDENTIFIER   NOT NULL REFERENCES Employees(EmployeeId),
    ManagerId       UNIQUEIDENTIFIER   NOT NULL REFERENCES Employees(EmployeeId),
    AssignedDate    DATE               NOT NULL DEFAULT CAST(GETUTCDATE() AS DATE),
    UnassignedDate  DATE               NULL,
    IsActive        BIT                NOT NULL DEFAULT 1,
    AssignedBy      UNIQUEIDENTIFIER   NULL,
    Notes           NVARCHAR(500)      NULL,
    CreatedAt       DATETIME2          NOT NULL DEFAULT GETUTCDATE()
);
```

### 2.3 Entity Models

```csharp
// Models/Employee.cs
public class Employee
{
    public Guid EmployeeId { get; set; }
    public Guid UserId { get; set; }            // Logical FK to AuthDB
    public string EmployeeCode { get; set; } = string.Empty;
    public string FirstName { get; set; } = string.Empty;
    public string LastName { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public string? Phone { get; set; }
    public DateOnly? DateOfBirth { get; set; }
    public DateOnly DateOfJoining { get; set; }
    public DateOnly? DateOfLeaving { get; set; }
    public Guid DepartmentId { get; set; }
    public Guid DesignationId { get; set; }
    public Guid? ManagerId { get; set; }
    public string? ProfileImageUrl { get; set; }
    public bool IsActive { get; set; } = true;
    public DateTime CreatedAt { get; set; }
    public DateTime UpdatedAt { get; set; }

    // Navigation
    public Department Department { get; set; } = null!;
    public Designation Designation { get; set; } = null!;
    public Employee? Manager { get; set; }
    public ICollection<Employee> DirectReports { get; set; } = new List<Employee>();
    public ICollection<ManagerAssignment> ManagerAssignments { get; set; } = new List<ManagerAssignment>();
}

// Models/ManagerAssignment.cs
public class ManagerAssignment
{
    public Guid AssignmentId { get; set; }
    public Guid EmployeeId { get; set; }
    public Guid ManagerId { get; set; }
    public DateOnly AssignedDate { get; set; }
    public DateOnly? UnassignedDate { get; set; }
    public bool IsActive { get; set; } = true;
    public Guid? AssignedBy { get; set; }
    public string? Notes { get; set; }
    public DateTime CreatedAt { get; set; }

    // Navigation
    public Employee Employee { get; set; } = null!;
    public Employee Manager { get; set; } = null!;
}
```

### 2.4 DTOs

```csharp
// DTOs/CreateEmployeeRequestDto.cs
public class CreateEmployeeRequestDto
{
    [Required] public string FirstName { get; set; } = string.Empty;
    [Required] public string LastName { get; set; } = string.Empty;
    [Required, EmailAddress] public string Email { get; set; } = string.Empty;
    public string? Phone { get; set; }
    public DateOnly? DateOfBirth { get; set; }
    [Required] public DateOnly DateOfJoining { get; set; }
    [Required] public Guid DepartmentId { get; set; }
    [Required] public Guid DesignationId { get; set; }
    public Guid? ManagerId { get; set; }
}

// DTOs/EmployeeResponseDto.cs
public class EmployeeResponseDto
{
    public Guid EmployeeId { get; set; }
    public string EmployeeCode { get; set; } = string.Empty;
    public string FullName { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public string DepartmentName { get; set; } = string.Empty;
    public string DesignationTitle { get; set; } = string.Empty;
    public string? ManagerName { get; set; }
    public DateOnly DateOfJoining { get; set; }
    public bool IsActive { get; set; }
}

// DTOs/AssignManagerRequestDto.cs
public class AssignManagerRequestDto
{
    [Required] public Guid EmployeeId { get; set; }
    [Required] public Guid ManagerId { get; set; }
    public string? Notes { get; set; }
}
```

### 2.5 API Endpoints

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | /api/employees | Admin, Manager | List all employees (paginated) |
| GET | /api/employees/{id} | Auth | Get employee by ID |
| GET | /api/employees/by-manager/{managerId} | Manager, Admin | Get team members |
| POST | /api/employees | Admin | Create new employee |
| PUT | /api/employees/{id} | Admin | Update employee |
| DELETE | /api/employees/{id} | Admin | Deactivate employee |
| GET | /api/departments | Auth | List departments |
| POST | /api/departments | Admin | Create department |
| PUT | /api/departments/{id} | Admin | Update department |
| GET | /api/designations | Auth | List designations |
| POST | /api/designations | Admin | Create designation |
| POST | /api/managers/assign | Admin | Assign manager |
| POST | /api/managers/reassign | Admin | Reassign manager |
| GET | /api/managers/{managerId}/team | Manager, Admin | Get manager's team |

---

## 3. LeaveDB – Leave Service

### 3.1 Solution: LTMA.Leave.Service.sln

### 3.2 Database Schema (LeaveDB)

#### Table: LeaveTypes

```sql
CREATE TABLE LeaveTypes (
    LeaveTypeId     UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWID() PRIMARY KEY,
    Name            NVARCHAR(100)       NOT NULL UNIQUE,
    Description     NVARCHAR(500)       NULL,
    DefaultDays     INT                NOT NULL DEFAULT 0,
    IsCarryForward  BIT                NOT NULL DEFAULT 0,
    MaxCarryForward INT                NOT NULL DEFAULT 0,
    IsPaidLeave     BIT                NOT NULL DEFAULT 1,
    RequiresDocument BIT               NOT NULL DEFAULT 0,
    MinAdvanceDays  INT                NOT NULL DEFAULT 0,
    IsActive        BIT                NOT NULL DEFAULT 1,
    CreatedAt       DATETIME2          NOT NULL DEFAULT GETUTCDATE()
);
```

#### Table: LeaveBalances

```sql
CREATE TABLE LeaveBalances (
    BalanceId       UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWID() PRIMARY KEY,
    EmployeeId      UNIQUEIDENTIFIER   NOT NULL,    -- Logical FK to EmployeeDB
    LeaveTypeId     UNIQUEIDENTIFIER   NOT NULL REFERENCES LeaveTypes(LeaveTypeId),
    Year            INT                NOT NULL,
    TotalDays       DECIMAL(5,2)       NOT NULL DEFAULT 0,
    UsedDays        DECIMAL(5,2)       NOT NULL DEFAULT 0,
    PendingDays     DECIMAL(5,2)       NOT NULL DEFAULT 0,
    RemainingDays   AS (TotalDays - UsedDays - PendingDays) PERSISTED,
    CarryForwardDays DECIMAL(5,2)      NOT NULL DEFAULT 0,
    UpdatedAt       DATETIME2          NOT NULL DEFAULT GETUTCDATE(),
    UNIQUE (EmployeeId, LeaveTypeId, Year)
);
```

#### Table: LeaveRequests

```sql
CREATE TABLE LeaveRequests (
    LeaveRequestId  UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWID() PRIMARY KEY,
    EmployeeId      UNIQUEIDENTIFIER   NOT NULL,    -- Logical FK to EmployeeDB
    ManagerId       UNIQUEIDENTIFIER   NOT NULL,    -- Logical FK to EmployeeDB
    LeaveTypeId     UNIQUEIDENTIFIER   NOT NULL REFERENCES LeaveTypes(LeaveTypeId),
    StartDate       DATE               NOT NULL,
    EndDate         DATE               NOT NULL,
    TotalDays       DECIMAL(5,2)       NOT NULL,
    Reason          NVARCHAR(1000)     NULL,
    DocumentUrl     NVARCHAR(500)      NULL,
    Status          NVARCHAR(20)       NOT NULL DEFAULT 'Pending',
    -- Status: Pending | Approved | Rejected | Cancelled | Recalled
    AppliedAt       DATETIME2          NOT NULL DEFAULT GETUTCDATE(),
    UpdatedAt       DATETIME2          NOT NULL DEFAULT GETUTCDATE()
);
```

#### Table: LeaveApprovals

```sql
CREATE TABLE LeaveApprovals (
    ApprovalId      UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWID() PRIMARY KEY,
    LeaveRequestId  UNIQUEIDENTIFIER   NOT NULL REFERENCES LeaveRequests(LeaveRequestId),
    ManagerId       UNIQUEIDENTIFIER   NOT NULL,    -- Logical FK to EmployeeDB
    Action          NVARCHAR(20)       NOT NULL,    -- Approved | Rejected | Recalled
    Comments        NVARCHAR(1000)     NULL,
    ActionDate      DATETIME2          NOT NULL DEFAULT GETUTCDATE()
);
```

### 3.3 Entity Models

```csharp
// Models/LeaveRequest.cs
public class LeaveRequest
{
    public Guid LeaveRequestId { get; set; }
    public Guid EmployeeId { get; set; }
    public Guid ManagerId { get; set; }
    public Guid LeaveTypeId { get; set; }
    public DateOnly StartDate { get; set; }
    public DateOnly EndDate { get; set; }
    public decimal TotalDays { get; set; }
    public string? Reason { get; set; }
    public string? DocumentUrl { get; set; }
    public LeaveStatus Status { get; set; } = LeaveStatus.Pending;
    public DateTime AppliedAt { get; set; }
    public DateTime UpdatedAt { get; set; }

    // Navigation
    public LeaveType LeaveType { get; set; } = null!;
    public ICollection<LeaveApproval> Approvals { get; set; } = new List<LeaveApproval>();
}

public enum LeaveStatus
{
    Pending,
    Approved,
    Rejected,
    Cancelled,
    Recalled
}
```

### 3.4 DTOs

```csharp
// DTOs/ApplyLeaveRequestDto.cs
public class ApplyLeaveRequestDto
{
    [Required] public Guid LeaveTypeId { get; set; }
    [Required] public DateOnly StartDate { get; set; }
    [Required] public DateOnly EndDate { get; set; }
    public string? Reason { get; set; }
    public string? DocumentUrl { get; set; }
}

// DTOs/ApproveRejectLeaveDto.cs
public class ApproveRejectLeaveDto
{
    [Required] public Guid LeaveRequestId { get; set; }
    [Required] public string Action { get; set; } = string.Empty; // Approved | Rejected
    public string? Comments { get; set; }
}

// DTOs/LeaveBalanceResponseDto.cs
public class LeaveBalanceResponseDto
{
    public string LeaveTypeName { get; set; } = string.Empty;
    public decimal TotalDays { get; set; }
    public decimal UsedDays { get; set; }
    public decimal PendingDays { get; set; }
    public decimal RemainingDays { get; set; }
    public int Year { get; set; }
}
```

### 3.5 Leave Service Logic

```csharp
// Services/LeaveService.cs (key methods)
public class LeaveService : ILeaveService
{
    public async Task<LeaveRequest> ApplyLeaveAsync(Guid employeeId, ApplyLeaveRequestDto request)
    {
        // 1. Validate dates
        if (request.EndDate < request.StartDate)
            throw new ValidationException("End date must be after start date");

        // 2. Calculate working days (exclude weekends and holidays)
        var workingDays = await CalculateWorkingDaysAsync(request.StartDate, request.EndDate);

        // 3. Check balance
        var balance = await _balanceRepo.GetBalanceAsync(employeeId, request.LeaveTypeId, DateTime.UtcNow.Year);
        if (balance.RemainingDays < workingDays)
            throw new BusinessException("Insufficient leave balance");

        // 4. Get employee's manager (via Employee Service API call)
        var managerId = await _employeeServiceClient.GetManagerIdAsync(employeeId);

        // 5. Create leave request
        var leaveRequest = new LeaveRequest {
            EmployeeId = employeeId,
            ManagerId = managerId,
            LeaveTypeId = request.LeaveTypeId,
            StartDate = request.StartDate,
            EndDate = request.EndDate,
            TotalDays = workingDays,
            Reason = request.Reason,
            Status = LeaveStatus.Pending
        };

        await _leaveRepo.AddAsync(leaveRequest);

        // 6. Reserve balance (PendingDays)
        await _balanceRepo.UpdatePendingDaysAsync(employeeId, request.LeaveTypeId, workingDays);

        // 7. Publish event
        await _eventPublisher.PublishAsync(new LeaveAppliedEvent {
            LeaveRequestId = leaveRequest.LeaveRequestId,
            EmployeeId = employeeId,
            ManagerId = managerId,
            LeaveType = (await _leaveTypeRepo.GetByIdAsync(request.LeaveTypeId)).Name,
            StartDate = request.StartDate,
            EndDate = request.EndDate
        });

        return leaveRequest;
    }

    public async Task ApproveLeaveAsync(Guid managerId, ApproveRejectLeaveDto request)
    {
        var leaveRequest = await _leaveRepo.GetByIdAsync(request.LeaveRequestId)
            ?? throw new NotFoundException("Leave request not found");

        if (leaveRequest.ManagerId != managerId)
            throw new ForbiddenException("Not authorized to approve this request");

        if (leaveRequest.Status != LeaveStatus.Pending)
            throw new BusinessException("Leave request is not in pending state");

        leaveRequest.Status = request.Action == "Approved" ? LeaveStatus.Approved : LeaveStatus.Rejected;

        if (leaveRequest.Status == LeaveStatus.Approved)
        {
            // Convert pending to used
            await _balanceRepo.ConvertPendingToUsedAsync(
                leaveRequest.EmployeeId, leaveRequest.LeaveTypeId, leaveRequest.TotalDays);

            await _eventPublisher.PublishAsync(new LeaveApprovedEvent { ... });
        }
        else
        {
            // Release pending days
            await _balanceRepo.ReleasePendingDaysAsync(
                leaveRequest.EmployeeId, leaveRequest.LeaveTypeId, leaveRequest.TotalDays);

            await _eventPublisher.PublishAsync(new LeaveRejectedEvent { ... });
        }

        await _approvalRepo.AddAsync(new LeaveApproval {
            LeaveRequestId = request.LeaveRequestId,
            ManagerId = managerId,
            Action = request.Action,
            Comments = request.Comments
        });
    }
}
```

### 3.6 API Endpoints

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | /api/leaves/types | Auth | List leave types |
| POST | /api/leaves/types | Admin | Create leave type |
| GET | /api/leaves/balance | Employee | Get my leave balances |
| GET | /api/leaves/balance/{employeeId} | Admin, Manager | Get employee leave balance |
| POST | /api/leaves/apply | Employee | Apply for leave |
| GET | /api/leaves/my-requests | Employee | Get my leave requests |
| GET | /api/leaves/pending-approvals | Manager | Get pending leave requests |
| POST | /api/leaves/approve | Manager | Approve / reject leave |
| POST | /api/leaves/{id}/cancel | Employee | Cancel leave request |
| GET | /api/leaves/report | Admin, Manager | Leave report |

---

## 4. HolidayDB – Holiday Service

### 4.1 Solution: LTMA.Holiday.Service.sln

### 4.2 Database Schema (HolidayDB)

#### Table: Holidays

```sql
CREATE TABLE Holidays (
    HolidayId       UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWID() PRIMARY KEY,
    Name            NVARCHAR(200)       NOT NULL,
    HolidayDate     DATE               NOT NULL,
    Type            NVARCHAR(50)       NOT NULL,
    -- Type: National | Regional | Departmental | Optional
    Description     NVARCHAR(500)      NULL,
    IsRecurring     BIT               NOT NULL DEFAULT 0,
    DepartmentId    UNIQUEIDENTIFIER   NULL,   -- NULL means global
    LocationCode    NVARCHAR(50)       NULL,   -- NULL means all locations
    IsActive        BIT               NOT NULL DEFAULT 1,
    Year            INT               NOT NULL,
    CreatedAt       DATETIME2         NOT NULL DEFAULT GETUTCDATE(),
    CreatedBy       UNIQUEIDENTIFIER  NULL
);
```

#### Table: EmployeeOptionalHolidays

```sql
CREATE TABLE EmployeeOptionalHolidays (
    Id              UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWID() PRIMARY KEY,
    EmployeeId      UNIQUEIDENTIFIER   NOT NULL,    -- Logical FK to EmployeeDB
    HolidayId       UNIQUEIDENTIFIER   NOT NULL REFERENCES Holidays(HolidayId),
    TakenOn         DATE               NOT NULL DEFAULT CAST(GETUTCDATE() AS DATE),
    CreatedAt       DATETIME2          NOT NULL DEFAULT GETUTCDATE(),
    UNIQUE (EmployeeId, HolidayId)
);
```

### 4.3 API Endpoints

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | /api/holidays | Auth | List holidays for current year |
| GET | /api/holidays/{year} | Auth | List holidays for given year |
| GET | /api/holidays/check/{date} | Auth | Check if date is a holiday |
| POST | /api/holidays | Admin | Add holiday |
| PUT | /api/holidays/{id} | Admin | Update holiday |
| DELETE | /api/holidays/{id} | Admin | Remove holiday |
| GET | /api/holidays/optional | Employee | List optional holidays |
| POST | /api/holidays/optional/take | Employee | Mark optional holiday as taken |

---

## 5. TimesheetDB – Timesheet Service

### 5.1 Solution: LTMA.Timesheet.Service.sln

### 5.2 Database Schema (TimesheetDB)

#### Table: Projects

```sql
CREATE TABLE Projects (
    ProjectId       UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWID() PRIMARY KEY,
    Name            NVARCHAR(200)       NOT NULL,
    Code            NVARCHAR(50)        NOT NULL UNIQUE,
    Description     NVARCHAR(1000)      NULL,
    ClientName      NVARCHAR(200)       NULL,
    StartDate       DATE               NOT NULL,
    EndDate         DATE               NULL,
    IsActive        BIT               NOT NULL DEFAULT 1,
    CreatedAt       DATETIME2          NOT NULL DEFAULT GETUTCDATE()
);
```

#### Table: ProjectEmployees

```sql
CREATE TABLE ProjectEmployees (
    Id              UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWID() PRIMARY KEY,
    ProjectId       UNIQUEIDENTIFIER   NOT NULL REFERENCES Projects(ProjectId),
    EmployeeId      UNIQUEIDENTIFIER   NOT NULL,    -- Logical FK to EmployeeDB
    JoinedDate      DATE               NOT NULL,
    LeftDate        DATE               NULL,
    IsActive        BIT               NOT NULL DEFAULT 1,
    UNIQUE (ProjectId, EmployeeId)
);
```

#### Table: TimesheetWeeks

```sql
CREATE TABLE TimesheetWeeks (
    WeekId          UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWID() PRIMARY KEY,
    EmployeeId      UNIQUEIDENTIFIER   NOT NULL,    -- Logical FK to EmployeeDB
    ManagerId       UNIQUEIDENTIFIER   NULL,         -- Assigned manager at time of submission
    WeekStartDate   DATE               NOT NULL,
    WeekEndDate     DATE               NOT NULL,
    TotalHours      DECIMAL(5,2)       NOT NULL DEFAULT 0,
    Status          NVARCHAR(20)       NOT NULL DEFAULT 'Draft',
    -- Status: Draft | Submitted | Approved | Rejected
    SubmittedAt     DATETIME2          NULL,
    UpdatedAt       DATETIME2          NOT NULL DEFAULT GETUTCDATE(),
    UNIQUE (EmployeeId, WeekStartDate)
);
```

#### Table: TimesheetEntries

```sql
CREATE TABLE TimesheetEntries (
    EntryId         UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWID() PRIMARY KEY,
    WeekId          UNIQUEIDENTIFIER   NOT NULL REFERENCES TimesheetWeeks(WeekId),
    EmployeeId      UNIQUEIDENTIFIER   NOT NULL,
    ProjectId       UNIQUEIDENTIFIER   NOT NULL REFERENCES Projects(ProjectId),
    EntryDate       DATE               NOT NULL,
    HoursWorked     DECIMAL(4,2)       NOT NULL,
    TaskDescription NVARCHAR(1000)     NULL,
    IsBillable      BIT               NOT NULL DEFAULT 1,
    CreatedAt       DATETIME2          NOT NULL DEFAULT GETUTCDATE(),
    UpdatedAt       DATETIME2          NOT NULL DEFAULT GETUTCDATE()
);
```

#### Table: TimesheetApprovals

```sql
CREATE TABLE TimesheetApprovals (
    ApprovalId      UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWID() PRIMARY KEY,
    WeekId          UNIQUEIDENTIFIER   NOT NULL REFERENCES TimesheetWeeks(WeekId),
    ManagerId       UNIQUEIDENTIFIER   NOT NULL,
    Action          NVARCHAR(20)       NOT NULL,    -- Approved | Rejected
    Comments        NVARCHAR(1000)     NULL,
    ActionDate      DATETIME2          NOT NULL DEFAULT GETUTCDATE()
);
```

### 5.3 Entity Models

```csharp
// Models/TimesheetWeek.cs
public class TimesheetWeek
{
    public Guid WeekId { get; set; }
    public Guid EmployeeId { get; set; }
    public Guid? ManagerId { get; set; }
    public DateOnly WeekStartDate { get; set; }
    public DateOnly WeekEndDate { get; set; }
    public decimal TotalHours { get; set; }
    public TimesheetStatus Status { get; set; } = TimesheetStatus.Draft;
    public DateTime? SubmittedAt { get; set; }
    public DateTime UpdatedAt { get; set; }

    // Navigation
    public ICollection<TimesheetEntry> Entries { get; set; } = new List<TimesheetEntry>();
    public ICollection<TimesheetApproval> Approvals { get; set; } = new List<TimesheetApproval>();
}

public enum TimesheetStatus { Draft, Submitted, Approved, Rejected }
```

### 5.4 API Endpoints

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | /api/timesheets/my-weeks | Employee | Get my timesheet weeks |
| GET | /api/timesheets/{weekId}/entries | Employee | Get entries for a week |
| POST | /api/timesheets/entries | Employee | Add timesheet entry |
| PUT | /api/timesheets/entries/{id} | Employee | Update timesheet entry |
| DELETE | /api/timesheets/entries/{id} | Employee | Delete entry (Draft only) |
| POST | /api/timesheets/{weekId}/submit | Employee | Submit week for approval |
| GET | /api/timesheets/pending-approvals | Manager | Pending timesheets |
| POST | /api/timesheets/approve | Manager | Approve / reject timesheet |
| GET | /api/projects | Auth | List active projects |
| POST | /api/projects | Admin | Create project |
| POST | /api/projects/{id}/assign-employee | Admin | Assign employee to project |

---

## 6. AttendanceDB – Attendance Service

### 6.1 Solution: LTMA.Attendance.Service.sln

### 6.2 Database Schema (AttendanceDB)

#### Table: Locations

```sql
CREATE TABLE Locations (
    LocationId      UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWID() PRIMARY KEY,
    Name            NVARCHAR(200)       NOT NULL,
    Address         NVARCHAR(500)       NULL,
    GPSLatitude     DECIMAL(10,8)      NULL,
    GPSLongitude    DECIMAL(11,8)      NULL,
    AllowedRadiusMeters INT            NOT NULL DEFAULT 200,
    IsActive        BIT               NOT NULL DEFAULT 1,
    CreatedAt       DATETIME2          NOT NULL DEFAULT GETUTCDATE()
);
```

#### Table: QRCodes

```sql
CREATE TABLE QRCodes (
    QRCodeId            UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWID() PRIMARY KEY,
    LocationId          UNIQUEIDENTIFIER   NOT NULL REFERENCES Locations(LocationId),
    GeneratedDate       DATE               NOT NULL DEFAULT CAST(GETUTCDATE() AS DATE),
    ExpiryTime          DATETIME2          NOT NULL,
    QRPayload           NVARCHAR(2000)     NOT NULL,  -- JSON payload in QR
    DigitalSignature    NVARCHAR(500)      NOT NULL,
    GeneratedByManagerId UNIQUEIDENTIFIER  NOT NULL,  -- Logical FK to EmployeeDB
    ScanCount           INT               NOT NULL DEFAULT 0,
    IsActive            BIT               NOT NULL DEFAULT 1,
    CreatedAt           DATETIME2          NOT NULL DEFAULT GETUTCDATE()
);
```

#### Table: AttendanceRecords

```sql
CREATE TABLE AttendanceRecords (
    RecordId        UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWID() PRIMARY KEY,
    EmployeeId      UNIQUEIDENTIFIER   NOT NULL,    -- Logical FK to EmployeeDB
    ManagerId       UNIQUEIDENTIFIER   NULL,         -- Manager who generated QR
    QRCodeId        UNIQUEIDENTIFIER   NULL REFERENCES QRCodes(QRCodeId),
    AttendanceDate  DATE               NOT NULL,
    ClockInTime     DATETIME2          NULL,
    ClockOutTime    DATETIME2          NULL,
    TotalHours      AS (
        CASE WHEN ClockOutTime IS NOT NULL AND ClockInTime IS NOT NULL
             THEN DATEDIFF(MINUTE, ClockInTime, ClockOutTime) / 60.0
             ELSE NULL
        END
    ) PERSISTED,
    ClockInLat      DECIMAL(10,8)      NULL,
    ClockInLong     DECIMAL(11,8)      NULL,
    ClockOutLat     DECIMAL(10,8)      NULL,
    ClockOutLong    DECIMAL(11,8)      NULL,
    Status          NVARCHAR(20)       NOT NULL DEFAULT 'Present',
    -- Status: Present | Absent | HalfDay | OnLeave | Holiday | WeekOff
    Notes           NVARCHAR(500)      NULL,
    CreatedAt       DATETIME2          NOT NULL DEFAULT GETUTCDATE(),
    UpdatedAt       DATETIME2          NOT NULL DEFAULT GETUTCDATE(),
    UNIQUE (EmployeeId, AttendanceDate)
);
```

#### Table: AttendanceSummaries

```sql
CREATE TABLE AttendanceSummaries (
    SummaryId       UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWID() PRIMARY KEY,
    EmployeeId      UNIQUEIDENTIFIER   NOT NULL,
    Month           INT               NOT NULL,
    Year            INT               NOT NULL,
    PresentDays     INT               NOT NULL DEFAULT 0,
    AbsentDays      INT               NOT NULL DEFAULT 0,
    LeaveDays       INT               NOT NULL DEFAULT 0,
    HalfDays        INT               NOT NULL DEFAULT 0,
    OvertimeHours   DECIMAL(6,2)      NOT NULL DEFAULT 0,
    WorkingDays     INT               NOT NULL DEFAULT 0,
    UpdatedAt       DATETIME2          NOT NULL DEFAULT GETUTCDATE(),
    UNIQUE (EmployeeId, Month, Year)
);
```

### 6.3 QR Code Service

```csharp
// Services/QRCodeService.cs
public class QRCodeService : IQRCodeService
{
    private readonly IConfiguration _config;
    private readonly IQRCodeRepository _qrRepo;

    public async Task<QRCodeGenerationResult> GenerateQRCodeAsync(
        Guid locationId, Guid managerId, DateTime expiryTime)
    {
        var location = await _locationRepo.GetByIdAsync(locationId);

        // Build QR payload
        var payload = new QRPayload {
            QRCodeId = Guid.NewGuid(),
            LocationId = locationId,
            LocationName = location.Name,
            GeneratedAt = DateTime.UtcNow,
            ExpiresAt = expiryTime,
            ManagerId = managerId
        };

        // Sign the payload
        var payloadJson = JsonSerializer.Serialize(payload);
        var signature = GenerateHMAC(payloadJson, _config["QR:SecretKey"]!);
        payload.Signature = signature;

        // Generate QR image using QRCoder
        var signedPayload = JsonSerializer.Serialize(payload);
        var qrGenerator = new QRCodeGenerator();
        var qrData = qrGenerator.CreateQrCode(signedPayload, QRCodeGenerator.ECCLevel.Q);
        var qrCode = new PngByteQRCode(qrData);
        var qrBytes = qrCode.GetGraphic(20);
        var qrBase64 = Convert.ToBase64String(qrBytes);

        // Store in DB
        var qrRecord = new QRCode {
            QRCodeId = payload.QRCodeId,
            LocationId = locationId,
            GeneratedDate = DateOnly.FromDateTime(DateTime.UtcNow),
            ExpiryTime = expiryTime,
            QRPayload = signedPayload,
            DigitalSignature = signature,
            GeneratedByManagerId = managerId,
            IsActive = true
        };
        await _qrRepo.AddAsync(qrRecord);

        return new QRCodeGenerationResult {
            QRCodeId = payload.QRCodeId,
            QRImageBase64 = qrBase64,
            ExpiresAt = expiryTime
        };
    }

    public async Task<ClockInResult> ProcessClockInAsync(Guid employeeId, ClockInRequestDto request)
    {
        // 1. Parse and validate QR payload
        var payload = JsonSerializer.Deserialize<QRPayload>(request.QRData)
            ?? throw new ValidationException("Invalid QR code");

        // 2. Verify signature
        var payloadWithoutSig = JsonSerializer.Serialize(new { ... }); // omit signature
        var expectedSig = GenerateHMAC(payloadWithoutSig, _config["QR:SecretKey"]!);
        if (payload.Signature != expectedSig)
            throw new SecurityException("QR code signature invalid");

        // 3. Check expiry
        if (DateTime.UtcNow > payload.ExpiresAt)
            throw new BusinessException("QR code has expired");

        // 4. Check not already clocked in today
        var existing = await _attendanceRepo.GetTodayRecordAsync(employeeId);
        if (existing?.ClockInTime != null)
            throw new BusinessException("Already clocked in today");

        // 5. Validate GPS (optional)
        if (request.GPSLatitude.HasValue && request.GPSLongitude.HasValue)
        {
            var location = await _locationRepo.GetByIdAsync(payload.LocationId);
            var distance = CalculateDistance(
                request.GPSLatitude.Value, request.GPSLongitude.Value,
                location.GPSLatitude, location.GPSLongitude);
            if (distance > location.AllowedRadiusMeters)
                throw new BusinessException("You are not within the allowed location radius");
        }

        // 6. Create attendance record
        var record = new AttendanceRecord {
            EmployeeId = employeeId,
            ManagerId = payload.ManagerId,
            QRCodeId = payload.QRCodeId,
            AttendanceDate = DateOnly.FromDateTime(DateTime.UtcNow),
            ClockInTime = DateTime.UtcNow,
            ClockInLat = request.GPSLatitude,
            ClockInLong = request.GPSLongitude,
            Status = AttendanceStatus.Present
        };

        await _attendanceRepo.AddAsync(record);
        await _qrRepo.IncrementScanCountAsync(payload.QRCodeId);

        // 7. Publish event
        await _eventPublisher.PublishAsync(new AttendanceRecordedEvent { ... });

        return new ClockInResult { RecordId = record.RecordId, ClockInTime = record.ClockInTime };
    }
}
```

### 6.4 API Endpoints

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | /api/attendance/qr/generate | Manager, Admin | Generate QR code |
| POST | /api/attendance/clock-in | Employee | Clock in via QR scan |
| POST | /api/attendance/clock-out | Employee | Clock out |
| GET | /api/attendance/my-records | Employee | Get my attendance |
| GET | /api/attendance/team/{managerId} | Manager | Get team attendance |
| GET | /api/attendance/summary/{employeeId} | Admin, Manager | Monthly summary |
| POST | /api/attendance/manual | Admin | Manual attendance entry |
| GET | /api/locations | Auth | List locations |
| POST | /api/locations | Admin | Add location |

---

## 7. NotificationDB – Notification Service

### 7.1 Solution: LTMA.Notification.Service.sln

### 7.2 Database Schema (NotificationDB)

#### Table: NotificationTemplates

```sql
CREATE TABLE NotificationTemplates (
    TemplateId      UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWID() PRIMARY KEY,
    Name            NVARCHAR(100)       NOT NULL UNIQUE,
    -- e.g., WELCOME_EMAIL, LEAVE_APPROVED, TIMESHEET_REMINDER
    Subject         NVARCHAR(300)       NOT NULL,
    BodyHtml        NVARCHAR(MAX)       NOT NULL,
    BodyText        NVARCHAR(MAX)       NOT NULL,
    Channel         NVARCHAR(20)        NOT NULL DEFAULT 'Both',
    -- Channel: Email | InApp | Both
    IsActive        BIT                NOT NULL DEFAULT 1,
    CreatedAt       DATETIME2          NOT NULL DEFAULT GETUTCDATE(),
    UpdatedAt       DATETIME2          NOT NULL DEFAULT GETUTCDATE()
);
```

#### Table: Notifications

```sql
CREATE TABLE Notifications (
    NotificationId  UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWID() PRIMARY KEY,
    RecipientId     UNIQUEIDENTIFIER   NOT NULL,    -- Logical FK to AuthDB.Users
    SenderId        UNIQUEIDENTIFIER   NULL,
    TemplateId      UNIQUEIDENTIFIER   NULL REFERENCES NotificationTemplates(TemplateId),
    Title           NVARCHAR(300)      NOT NULL,
    Message         NVARCHAR(MAX)      NOT NULL,
    Type            NVARCHAR(50)       NOT NULL,
    -- Type: leave.applied | leave.approved | timesheet.submitted | etc.
    ReferenceId     UNIQUEIDENTIFIER   NULL,    -- ID of related entity
    IsRead          BIT               NOT NULL DEFAULT 0,
    ReadAt          DATETIME2          NULL,
    CreatedAt       DATETIME2          NOT NULL DEFAULT GETUTCDATE()
);
```

#### Table: EmailLogs

```sql
CREATE TABLE EmailLogs (
    EmailLogId      UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWID() PRIMARY KEY,
    To              NVARCHAR(256)       NOT NULL,
    Subject         NVARCHAR(300)       NOT NULL,
    BodyHtml        NVARCHAR(MAX)       NOT NULL,
    Status          NVARCHAR(20)        NOT NULL DEFAULT 'Pending',
    -- Status: Pending | Sent | Failed
    SentAt          DATETIME2          NULL,
    ErrorMessage    NVARCHAR(500)       NULL,
    RetryCount      INT               NOT NULL DEFAULT 0,
    RelatedEntityId UNIQUEIDENTIFIER   NULL,
    CreatedAt       DATETIME2          NOT NULL DEFAULT GETUTCDATE()
);
```

### 7.3 SignalR Hub

```csharp
// Hubs/NotificationHub.cs
[Authorize]
public class NotificationHub : Hub
{
    private readonly INotificationRepository _notifRepo;

    public override async Task OnConnectedAsync()
    {
        var userId = Context.User?.FindFirst(ClaimTypes.NameIdentifier)?.Value;
        if (userId != null)
        {
            await Groups.AddToGroupAsync(Context.ConnectionId, $"user-{userId}");
        }
        await base.OnConnectedAsync();
    }

    public override async Task OnDisconnectedAsync(Exception? exception)
    {
        var userId = Context.User?.FindFirst(ClaimTypes.NameIdentifier)?.Value;
        if (userId != null)
        {
            await Groups.RemoveFromGroupAsync(Context.ConnectionId, $"user-{userId}");
        }
        await base.OnDisconnectedAsync(exception);
    }

    public async Task MarkAsRead(Guid notificationId)
    {
        await _notifRepo.MarkAsReadAsync(notificationId);
    }
}
```

### 7.4 RabbitMQ Consumers

```csharp
// Events/Consumers/LeaveApprovedConsumer.cs
public class LeaveApprovedConsumer : IConsumer<LeaveApprovedEvent>
{
    private readonly INotificationService _notifService;
    private readonly IEmailService _emailService;

    public async Task Consume(ConsumeContext<LeaveApprovedEvent> context)
    {
        var evt = context.Message;

        // 1. Create in-app notification
        var notification = new Notification {
            RecipientId = evt.EmployeeId,
            Title = "Leave Approved",
            Message = $"Your {evt.LeaveType} leave from {evt.StartDate:dd MMM} to {evt.EndDate:dd MMM} has been approved.",
            Type = "leave.approved",
            ReferenceId = evt.LeaveRequestId
        };
        await _notifService.CreateAndSendAsync(notification);

        // 2. Send email
        var template = await _templateRepo.GetByNameAsync("LEAVE_APPROVED");
        var body = template.BodyHtml
            .Replace("{{EmployeeName}}", evt.EmployeeName)
            .Replace("{{LeaveType}}", evt.LeaveType)
            .Replace("{{StartDate}}", evt.StartDate.ToString("dd MMM yyyy"))
            .Replace("{{EndDate}}", evt.EndDate.ToString("dd MMM yyyy"));

        await _emailService.SendAsync(evt.EmployeeEmail, template.Subject, body);
    }
}
```

### 7.5 API Endpoints

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | /api/notifications | Auth | Get my notifications (paginated) |
| GET | /api/notifications/unread-count | Auth | Get unread notification count |
| PUT | /api/notifications/{id}/read | Auth | Mark notification as read |
| PUT | /api/notifications/read-all | Auth | Mark all as read |
| DELETE | /api/notifications/{id} | Auth | Delete notification |
| GET | /api/notifications/templates | Admin | List notification templates |
| POST | /api/notifications/templates | Admin | Create template |
| PUT | /api/notifications/templates/{id} | Admin | Update template |
| POST | /api/notifications/send | Admin | Send manual notification |
| GET | /api/notifications/email-logs | Admin | View email send logs |

---

## 8. AuditDB – Centralized Audit Logging

### 8.1 Database Schema (AuditDB)

#### Table: AuditLogs

```sql
CREATE TABLE AuditLogs (
    AuditId         UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWID() PRIMARY KEY,
    Service         NVARCHAR(100)       NOT NULL,
    -- e.g., IdentityService, LeaveService, EmployeeService
    Action          NVARCHAR(50)        NOT NULL,
    -- e.g., CREATE, UPDATE, DELETE, LOGIN, LOGOUT, APPROVE, REJECT
    EntityType      NVARCHAR(100)       NOT NULL,
    -- e.g., User, Employee, LeaveRequest, TimesheetWeek
    EntityId        UNIQUEIDENTIFIER   NULL,
    UserId          UNIQUEIDENTIFIER   NOT NULL,
    UserEmail       NVARCHAR(256)       NOT NULL,
    UserRole        NVARCHAR(50)        NOT NULL,
    OldValues       NVARCHAR(MAX)       NULL,    -- JSON snapshot
    NewValues       NVARCHAR(MAX)       NULL,    -- JSON snapshot
    IPAddress       NVARCHAR(50)        NULL,
    UserAgent       NVARCHAR(500)       NULL,
    CorrelationId   NVARCHAR(100)       NULL,    -- Request trace ID
    Timestamp       DATETIME2           NOT NULL DEFAULT GETUTCDATE(),
    IsSuccessful    BIT                NOT NULL DEFAULT 1,
    ErrorMessage    NVARCHAR(500)       NULL
);

-- Index for common queries
CREATE INDEX IX_AuditLogs_UserId ON AuditLogs (UserId, Timestamp DESC);
CREATE INDEX IX_AuditLogs_EntityType ON AuditLogs (EntityType, EntityId, Timestamp DESC);
CREATE INDEX IX_AuditLogs_Service ON AuditLogs (Service, Timestamp DESC);
```

### 8.2 Audit Event Structure

```csharp
// Events/AuditLogEvent.cs (shared contract)
public class AuditLogEvent
{
    public Guid AuditId { get; set; } = Guid.NewGuid();
    public string Service { get; set; } = string.Empty;
    public string Action { get; set; } = string.Empty;
    public string EntityType { get; set; } = string.Empty;
    public Guid? EntityId { get; set; }
    public Guid UserId { get; set; }
    public string UserEmail { get; set; } = string.Empty;
    public string UserRole { get; set; } = string.Empty;
    public string? OldValues { get; set; }
    public string? NewValues { get; set; }
    public string? IPAddress { get; set; }
    public string? UserAgent { get; set; }
    public string? CorrelationId { get; set; }
    public DateTime Timestamp { get; set; } = DateTime.UtcNow;
    public bool IsSuccessful { get; set; } = true;
    public string? ErrorMessage { get; set; }
}
```

### 8.3 Audit Middleware (Used in Every Service)

```csharp
// Middleware/AuditMiddleware.cs
public class AuditMiddleware
{
    private readonly RequestDelegate _next;
    private readonly IEventPublisher _eventPublisher;

    public async Task InvokeAsync(HttpContext context)
    {
        var userId = context.User?.FindFirst(ClaimTypes.NameIdentifier)?.Value;
        var correlationId = context.Request.Headers["X-Correlation-Id"].FirstOrDefault()
            ?? Guid.NewGuid().ToString();

        // Add correlation ID to response
        context.Response.Headers["X-Correlation-Id"] = correlationId;

        await _next(context);

        // Publish audit event for write operations
        if (HttpMethods.IsPost(context.Request.Method) ||
            HttpMethods.IsPut(context.Request.Method) ||
            HttpMethods.IsDelete(context.Request.Method))
        {
            if (userId != null)
            {
                await _eventPublisher.PublishAsync(new AuditLogEvent {
                    Service = "CurrentServiceName",
                    Action = context.Request.Method,
                    IPAddress = context.Connection.RemoteIpAddress?.ToString(),
                    UserAgent = context.Request.Headers["User-Agent"].ToString(),
                    UserId = Guid.Parse(userId),
                    CorrelationId = correlationId,
                    IsSuccessful = context.Response.StatusCode < 400
                });
            }
        }
    }
}
```

### 8.4 API Endpoints

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | /api/audit/logs | SuperAdmin | Query audit logs (filtered, paginated) |
| GET | /api/audit/logs/user/{userId} | Admin, SuperAdmin | Audit logs for a user |
| GET | /api/audit/logs/entity/{entityType}/{entityId} | Admin | Audit trail for entity |
| GET | /api/audit/logs/export | SuperAdmin | Export audit logs (CSV) |

---

## 9. RabbitMQ Event Bus Configuration

### 9.1 MassTransit Configuration (Program.cs)

```csharp
// Program.cs (in each service)
builder.Services.AddMassTransit(x =>
{
    // Register consumers
    x.AddConsumer<LeaveApprovedConsumer>();
    x.AddConsumer<EmployeeCreatedConsumer>();

    x.UsingRabbitMq((ctx, cfg) =>
    {
        cfg.Host(builder.Configuration["RabbitMQ:Host"], "/", h =>
        {
            h.Username(builder.Configuration["RabbitMQ:Username"]);
            h.Password(builder.Configuration["RabbitMQ:Password"]);
        });

        // Configure endpoints
        cfg.ReceiveEndpoint("notification-service-leave-approved", e =>
        {
            e.ConfigureConsumer<LeaveApprovedConsumer>(ctx);
            e.UseMessageRetry(r => r.Interval(3, TimeSpan.FromSeconds(5)));
        });

        cfg.ReceiveEndpoint("notification-service-employee-created", e =>
        {
            e.ConfigureConsumer<EmployeeCreatedConsumer>(ctx);
        });
    });
});
```

### 9.2 Exchange & Queue Architecture

```
Exchange: ltma.employee  (topic)
├── employee.created  →  Queue: identity-svc.employee-created
│                         Queue: notification-svc.employee-created
├── employee.updated  →  Queue: notification-svc.employee-updated
├── manager.assigned  →  Queue: notification-svc.manager-assigned
│                         Queue: leave-svc.manager-assigned
│                         Queue: timesheet-svc.manager-assigned
└── manager.reassigned→  Queue: notification-svc.manager-reassigned
                          Queue: leave-svc.manager-reassigned

Exchange: ltma.leave  (topic)
├── leave.applied     →  Queue: notification-svc.leave-applied
├── leave.approved    →  Queue: notification-svc.leave-approved
│                         Queue: attendance-svc.leave-approved
├── leave.rejected    →  Queue: notification-svc.leave-rejected
└── leave.cancelled   →  Queue: notification-svc.leave-cancelled

Exchange: ltma.timesheet  (topic)
├── timesheet.submitted → Queue: notification-svc.timesheet-submitted
├── timesheet.approved  → Queue: notification-svc.timesheet-approved
└── timesheet.rejected  → Queue: notification-svc.timesheet-rejected

Exchange: ltma.attendance  (topic)
└── attendance.recorded → Queue: notification-svc.attendance-recorded

Exchange: ltma.audit  (fanout)
└── audit.log           → Queue: audit-writer.logs  (persisted to AuditDB)
```

---

## 10. Clean Architecture Patterns

### 10.1 Dependency Injection Setup (Program.cs Pattern)

```csharp
// Program.cs (template for all services)
var builder = WebApplication.CreateBuilder(args);

// Database
builder.Services.AddDbContext<ServiceDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));

// Repositories
builder.Services.AddScoped<IEntityRepository, EntityRepository>();

// Services
builder.Services.AddScoped<IEntityService, EntityService>();

// HTTP Clients (for cross-service calls)
builder.Services.AddHttpClient<IEmployeeServiceClient, EmployeeServiceClient>(client =>
    client.BaseAddress = new Uri(builder.Configuration["Services:EmployeeService"]!));

// JWT Authentication
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuerSigningKey = true,
            IssuerSigningKey = new RsaSecurityKey(RsaKeyHelper.GetPublicKey()),
            ValidateIssuer = true,
            ValidIssuer = builder.Configuration["Jwt:Issuer"],
            ValidateAudience = true,
            ValidAudience = builder.Configuration["Jwt:Audience"],
            ClockSkew = TimeSpan.Zero
        };
    });

// AutoMapper
builder.Services.AddAutoMapper(typeof(Program));

// FluentValidation
builder.Services.AddValidatorsFromAssemblyContaining<Program>();

// Swagger
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen(c => {
    c.SwaggerDoc("v1", new OpenApiInfo { Title = "LTMA Service", Version = "v1" });
    c.AddSecurityDefinition("Bearer", new OpenApiSecurityScheme { ... });
});

// CORS
builder.Services.AddCors(options =>
    options.AddPolicy("AllowedOrigins", policy =>
        policy.WithOrigins(builder.Configuration.GetSection("Cors:AllowedOrigins").Get<string[]>()!)
              .AllowAnyHeader().AllowAnyMethod().AllowCredentials()));

// MassTransit (RabbitMQ)
// ... see Section 9.1

var app = builder.Build();

app.UseMiddleware<ExceptionHandlingMiddleware>();
app.UseMiddleware<AuditMiddleware>();
app.UseCors("AllowedOrigins");
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();

// Auto-migrate on startup (development only)
if (app.Environment.IsDevelopment())
{
    using var scope = app.Services.CreateScope();
    var db = scope.ServiceProvider.GetRequiredService<ServiceDbContext>();
    await db.Database.MigrateAsync();
}

app.Run();
```

### 10.2 Generic Repository Pattern

```csharp
// Repositories/Interfaces/IGenericRepository.cs
public interface IGenericRepository<T> where T : class
{
    Task<T?> GetByIdAsync(Guid id);
    Task<IEnumerable<T>> GetAllAsync();
    Task<T> AddAsync(T entity);
    Task<T> UpdateAsync(T entity);
    Task<bool> DeleteAsync(Guid id);
    Task<bool> ExistsAsync(Guid id);
}

// Repositories/GenericRepository.cs
public class GenericRepository<T> : IGenericRepository<T> where T : class
{
    protected readonly DbContext _context;
    protected readonly DbSet<T> _dbSet;

    public GenericRepository(DbContext context)
    {
        _context = context;
        _dbSet = context.Set<T>();
    }

    public virtual async Task<T?> GetByIdAsync(Guid id) =>
        await _dbSet.FindAsync(id);

    public virtual async Task<IEnumerable<T>> GetAllAsync() =>
        await _dbSet.ToListAsync();

    public virtual async Task<T> AddAsync(T entity)
    {
        await _dbSet.AddAsync(entity);
        await _context.SaveChangesAsync();
        return entity;
    }

    public virtual async Task<T> UpdateAsync(T entity)
    {
        _dbSet.Update(entity);
        await _context.SaveChangesAsync();
        return entity;
    }

    public virtual async Task<bool> DeleteAsync(Guid id)
    {
        var entity = await GetByIdAsync(id);
        if (entity == null) return false;
        _dbSet.Remove(entity);
        await _context.SaveChangesAsync();
        return true;
    }
}
```

---

## 11. Security Implementation Details

### 11.1 JWT Service

```csharp
// Services/JwtService.cs (Identity Service)
public class JwtService : IJwtService
{
    private readonly IConfiguration _config;
    private readonly RSA _rsa;

    public JwtService(IConfiguration config)
    {
        _config = config;
        _rsa = RSA.Create();
        _rsa.ImportRSAPrivateKey(
            Convert.FromBase64String(config["Jwt:PrivateKey"]!), out _);
    }

    public string GenerateAccessToken(ApplicationUser user)
    {
        var claims = new List<Claim>
        {
            new(ClaimTypes.NameIdentifier, user.UserId.ToString()),
            new(ClaimTypes.Email, user.Email),
            new(ClaimTypes.GivenName, user.FirstName),
            new(ClaimTypes.Role, user.UserRoles.First().Role.Name),
            new("employee_id", user.EmployeeId?.ToString() ?? ""),
        };

        var credentials = new SigningCredentials(
            new RsaSecurityKey(_rsa),
            SecurityAlgorithms.RsaSha256);

        var token = new JwtSecurityToken(
            issuer: _config["Jwt:Issuer"],
            audience: _config["Jwt:Audience"],
            claims: claims,
            notBefore: DateTime.UtcNow,
            expires: DateTime.UtcNow.AddMinutes(15),
            signingCredentials: credentials);

        return new JwtSecurityTokenHandler().WriteToken(token);
    }

    public string GenerateRefreshToken()
    {
        var randomBytes = new byte[64];
        using var rng = RandomNumberGenerator.Create();
        rng.GetBytes(randomBytes);
        return Convert.ToBase64String(randomBytes);
    }
}
```

### 11.2 Exception Handling Middleware

```csharp
// Middleware/ExceptionHandlingMiddleware.cs
public class ExceptionHandlingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<ExceptionHandlingMiddleware> _logger;

    public async Task InvokeAsync(HttpContext context)
    {
        try
        {
            await _next(context);
        }
        catch (NotFoundException ex)
        {
            await WriteErrorResponseAsync(context, 404, ex.Message);
        }
        catch (ValidationException ex)
        {
            await WriteErrorResponseAsync(context, 400, ex.Message);
        }
        catch (UnauthorizedException ex)
        {
            await WriteErrorResponseAsync(context, 401, ex.Message);
        }
        catch (ForbiddenException ex)
        {
            await WriteErrorResponseAsync(context, 403, ex.Message);
        }
        catch (BusinessException ex)
        {
            await WriteErrorResponseAsync(context, 422, ex.Message);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Unhandled exception");
            await WriteErrorResponseAsync(context, 500, "An unexpected error occurred");
        }
    }

    private static async Task WriteErrorResponseAsync(HttpContext ctx, int statusCode, string message)
    {
        ctx.Response.StatusCode = statusCode;
        ctx.Response.ContentType = "application/json";
        var response = new { error = message, statusCode, timestamp = DateTime.UtcNow };
        await ctx.Response.WriteAsJsonAsync(response);
    }
}
```

---

## 12. Error Handling & Validation

### 12.1 Standard API Response Format

```csharp
// Common/ApiResponse.cs
public class ApiResponse<T>
{
    public bool Success { get; set; }
    public string? Message { get; set; }
    public T? Data { get; set; }
    public IEnumerable<string>? Errors { get; set; }
    public DateTime Timestamp { get; set; } = DateTime.UtcNow;

    public static ApiResponse<T> Ok(T data, string? message = null) =>
        new() { Success = true, Data = data, Message = message };

    public static ApiResponse<T> Fail(string message, IEnumerable<string>? errors = null) =>
        new() { Success = false, Message = message, Errors = errors };
}
```

### 12.2 FluentValidation Example

```csharp
// Validators/ApplyLeaveRequestValidator.cs
public class ApplyLeaveRequestValidator : AbstractValidator<ApplyLeaveRequestDto>
{
    public ApplyLeaveRequestValidator()
    {
        RuleFor(x => x.LeaveTypeId)
            .NotEmpty().WithMessage("Leave type is required");

        RuleFor(x => x.StartDate)
            .NotEmpty().WithMessage("Start date is required")
            .GreaterThanOrEqualTo(DateOnly.FromDateTime(DateTime.Today))
            .WithMessage("Start date cannot be in the past");

        RuleFor(x => x.EndDate)
            .NotEmpty().WithMessage("End date is required")
            .GreaterThanOrEqualTo(x => x.StartDate)
            .WithMessage("End date must be on or after start date");

        RuleFor(x => x.Reason)
            .MaximumLength(1000)
            .WithMessage("Reason cannot exceed 1000 characters");
    }
}
```

---

## 13. Workflow Flowcharts

### 13.1 User Login Flow

```
START
  │
  ▼
POST /api/auth/login
  │
  ▼
Validate email format
  │ Invalid ──► 400 Bad Request
  │ Valid
  ▼
Find user by email in AuthDB
  │ Not found ──► 401 Unauthorized ("Invalid credentials")
  │ Found
  ▼
Check account is active
  │ Inactive ──► 401 Unauthorized ("Account disabled")
  │ Active
  ▼
Check lockout
  │ Locked ──► 401 Unauthorized ("Account locked until...")
  │ Not locked
  ▼
BCrypt.Verify(password, hash)
  │ Invalid ──► Increment FailedLoginAttempts
  │             If attempts >= 5: Set LockoutEnd = now + 15min
  │             ──► 401 Unauthorized
  │ Valid
  ▼
Reset FailedLoginAttempts = 0
  │
  ▼
Generate JWT Access Token (RS256, 15 min)
  │
  ▼
Generate Refresh Token (random 64 bytes, 7 days)
  │
  ▼
Store Refresh Token in AuthDB
  │
  ▼
Return { accessToken, refreshToken, isPasswordChangeRequired }
  │
  ▼
END
```

### 13.2 Leave Approval Workflow

```
Employee submits leave request
          │
          ▼
Validate: dates, balance, advance days
          │ Fails ──► 422 Business Error
          │ Passes
          ▼
Calculate working days (subtract weekends + holidays)
          │
          ▼
Reserve leave days (PendingDays += workingDays)
          │
          ▼
LeaveRequest created (Status = Pending)
          │
          ▼
Publish: leave.applied event ──► RabbitMQ
          │
          ▼
Notification Service:
├── In-App alert to Manager
└── Email to Manager
          │
          ▼
Manager reviews pending requests
          │
  ┌───────┴────────┐
  │                │
Approve          Reject
  │                │
  ▼                ▼
Convert Pending  Release Pending
to Used days     days (freed up)
  │                │
  ▼                ▼
Status = Approved  Status = Rejected
  │                │
  ▼                ▼
Publish:         Publish:
leave.approved   leave.rejected
  │
  ▼
Attendance Service marks dates as Leave
  │
  ▼
Notify Employee (in-app + email)
```

### 13.3 QR Attendance Flow

```
MANAGER SIDE:
Manager requests QR generation
          │
          ▼
System creates QR payload:
{ qrId, locationId, expiresAt, managerId, signature }
          │
          ▼
QRCoder generates PNG image
          │
          ▼
QR record saved to AttendanceDB
          │
          ▼
QR displayed on Manager's screen / printed

EMPLOYEE SIDE:
Employee opens mobile app → Scan QR
          │
          ▼
App sends: { qrPayload, employeeId, gpsLat, gpsLong }
          │
          ▼
Validate HMAC signature
          │ Invalid ──► 400 "Invalid QR code"
          │ Valid
          ▼
Check QR expiry
          │ Expired ──► 400 "QR code expired"
          │ Not expired
          ▼
Check employee not already clocked in
          │ Already in ──► 400 "Already clocked in"
          │ Not in
          ▼
Validate GPS within allowed radius (optional)
          │ Outside ──► 400 "Not within location"
          │ Inside
          ▼
Create AttendanceRecord
(ClockInTime, ManagerId from QR, Status = Present)
          │
          ▼
Publish: attendance.recorded event
          │
          ▼
Notification: "Clock-in recorded at 09:01 AM"
```

---

## 14. Integration Points

### 14.1 Cross-Service HTTP Calls

Some services need data from other services in real time. These are done via internal HTTP calls (not through the API Gateway):

| From Service | To Service | Purpose | Method |
|-------------|-----------|---------|--------|
| Leave Service | Employee Service | Get employee's manager ID | GET /internal/employees/{id}/manager |
| Leave Service | Holiday Service | Check if date is holiday | GET /internal/holidays/check/{date} |
| Timesheet Service | Employee Service | Verify employee-manager relationship | GET /internal/employees/{id}/manager |
| Attendance Service | Employee Service | Validate employee exists | GET /internal/employees/{id}/exists |
| Notification Service | Employee Service | Get employee email for notifications | GET /internal/employees/{id}/contact |

### 14.2 Internal API Conventions

```csharp
// All services expose /internal/* endpoints for service-to-service calls
// These are NOT routed through the API Gateway
// They require a shared service-to-service API key in the header

[ApiController]
[Route("internal/[controller]")]
[ServiceToServiceAuth]  // Custom attribute: validates X-Service-Api-Key header
public class InternalEmployeeController : ControllerBase
{
    [HttpGet("{id}/manager")]
    public async Task<IActionResult> GetManagerId(Guid id)
    {
        var managerId = await _employeeService.GetManagerIdAsync(id);
        return managerId != null ? Ok(new { managerId }) : NotFound();
    }
}
```

### 14.3 Configuration Summary

```json
// appsettings.json (template)
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=...;Database=<ServiceDB>;..."
  },
  "Jwt": {
    "Issuer": "https://auth.ltma.com",
    "Audience": "https://api.ltma.com",
    "PublicKey": "<RSA public key base64>"
  },
  "RabbitMQ": {
    "Host": "rabbitmq",
    "Username": "ltma",
    "Password": "<secret>"
  },
  "Services": {
    "EmployeeService": "https://employee-service:5002",
    "HolidayService": "https://holiday-service:5004"
  },
  "ServiceApiKey": "<service-to-service key>",
  "QR": {
    "SecretKey": "<hmac secret>"
  },
  "Cors": {
    "AllowedOrigins": ["https://app.ltma.com"]
  }
}
```

---

*Document Version: 2.0*
*Last Updated: March 2024*
*Prepared by: LTMA Architecture Team*
