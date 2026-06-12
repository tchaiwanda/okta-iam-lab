# Application Integration

## Overview

This lab demonstrates application integration and access control using Okta.

---

## Scenario

Acme Corporation uses Okta as its Identity Provider (IdP) to manage employee access to business applications.

An OIDC web application (Acme HR Portal) was integrated with Okta and assigned to groups based on job function.

Employees, Managers, and IAM Administrators receive access automatically through group membership, while Contractors are excluded from the application.

## Application

Acme HR Portal

---

## Configuration

- OIDC Web Application
- Authorization Code Flow
- Client Secret Authentication
- Redirect URI Configuration
- Group-Based Assignment

---

## Authentication Flow

1. User accesses Acme HR Portal
2. User is redirected to Okta
3. User authenticates with password and MFA
4. Okta validates identity
5. OIDC token is issued
6. User gains access based on assigned group membership

## Role-Based Access Model

Employees  -> Standard Access

Managers   -> Elevated Business Access

IAM_Admins -> Administrative Access

Excluded:
Contractors


---

## IAM Concepts Demonstrated

- OpenID Connect (OIDC)
- Single Sign-On (SSO)
- Authentication
- Authorization
- Federation
- Group-Based Access Control (RBAC)
- Application Assignment
- Multi-Factor Authentication (MFA)

### Screenshot

### Application Configuration

![OIDC App](../screenshots/oidc-integration.png)

### Group Assignments

![Assignments](../screenshots/app-assignments.png)