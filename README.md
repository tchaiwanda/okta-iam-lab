# Okta IAM Lab
## Project Objective

Build a hands-on Okta IAM lab that demonstrates:

- Identity lifecycle management
- Role-based access control (RBAC)
- OpenID Connect (OIDC) integration
- Multi-factor authentication (MFA)
- Group-based application assignment
- Enterprise identity governance concepts

## Overview

Hands on Identity and Access Management lab built using the Okta Integrator Free Plan to demonstrate enterprise IAM administration, access control, authentication, and identity lifecycle management.

## Environment

- Okta Integrator Free Plan
- OIDC Web Application (Acme HR Portal)
- Test Users
- Security Groups
- MFA Policies

## Implemented Features

### User Lifecycle Management

- Simulated joiner, mover, and leaver (JML) processes for employee identity management
- Demonstrated automated access changes through group membership and application assignments

### Role-Based Access Control (RBAC)

Groups:
- Employees
- Managers
- IAM_Admins
- Contractors

Access to applications is controlled through group membership.

### Application Integration

Created OIDC application:
- Acme HR Portal

Configured:
- Authorization Code Flow
- Client Secret Authentication
- Redirect URI Configuration
- Group-Based Application Assignment

### Authentication Flow

1. User accesses Acme HR Portal
2. User is redirected to Okta for authentication
3. User authenticates using password and MFA
4. Okta validates identity and group membership
5. OIDC token is issued
6. User receives access based on assigned role

### Security Controls

- MFA Enforcement
- Least Privilege Access
- Group-Based Authorization

## Architecture

```text
Users
   |
   v
Okta Identity Provider
   |
   +--> MFA Policy
   |
   +--> Groups
          |
          +--> Employees
          +--> Managers
          +--> IAM_Admins
          +--> Contractors
   |
   v
Acme HR Portal (OIDC Application)
```

## Screenshots

### User Management
![Users](screenshots/users.png)

### Group Management
![Groups](screenshots/groups.png)

### Application Assignment
![Assignments](screenshots/app-assignments.png)

### MFA Configuration
![MFA](screenshots/mfa-rule.png)

## IAM Concepts Demonstrated

- Authentication
- Authorization
- Federation
- Least Privilege
- RBAC
- Identity Lifecycle Management
- Single Sign-On (SSO)