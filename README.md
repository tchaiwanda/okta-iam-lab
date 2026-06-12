# Okta IAM Lab

## Overview

Hands-on Identity and Access Management lab built using the Okta Integrator Free Plan to demonstrate enterprise IAM administration, access control, authentication, and identity lifecycle management.

## Environment

- Okta Integrator Free Plan
- OIDC Web Application (Acme HR Portal)
- Test Users
- Security Groups
- MFA Policies

## Implemented Features

### User Lifecycle Management

- Created employee, manager, contractor, and administrator accounts
- Demonstrated onboarding, role changes, and offboarding workflows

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
- Client ID
- Client Secret
- Redirect URIs
- Group Assignments

### Security Controls

- MFA Enforcement
- Least Privilege Access
- Group-Based Authorization

## Architecture

(insert diagram here)

## Screenshots

- User Management ![]
- Group Management
- Application Assignment
- MFA Configuration

## IAM Concepts Demonstrated

- Authentication
- Authorization
- Federation
- Least Privilege
- RBAC
- Identity Lifecycle Management
- Single Sign-On (SSO)